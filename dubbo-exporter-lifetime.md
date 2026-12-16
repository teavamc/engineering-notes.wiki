# Why two Dubbo registrations held three exporter references

I could make Dubbo export a service exactly once, register it with two registries, destroy the registry protocol and fail on the last line of this test.

```java
verify(protocol).export(any());
registry.destroy();
verify(local).unexport();
```

Mockito had recorded **zero** calls to the local exporter’s `unexport()`. The first verification had passed. I had one local resource to clean up, and I knew exactly which object to ask.

The surprising part was how little I had to change to make the failure disappear. I could leave the Dubbo revision, the test bytecode and both worker threads alone and switch from JDK 8 to JDK 17.

I came to this through [Dubbo #16713](https://github.com/apache/dubbo/issues/16713), a registration rollback problem. By the time [Raman asked me to rerun his change on JDK 8](https://github.com/apache/dubbo/pull/16714#issuecomment-7743107838), we had two different ways to break the lifetime of the same object. In one, an exporter never got its last release. In the other, it got its last release and Dubbo handed it to the next caller anyway.

## The first useful witness was a listener

I started with one provider URL and two registry URLs. I called the registries A and B. A registered successfully. I made B throw from `register()`. Catching that exception established very little about what had happened to A.

There were three different scopes to keep straight.

| State | What identifies it | What should survive B’s failure |
| --- | --- | --- |
| Shared local exporter | Provider URL key | A’s live exporter |
| Registration wrapper in `bounds` | Provider and registry URL keys | A’s wrapper |
| Service listener state | Service key | The state A’s callback still uses |

Checking whether B had disappeared from the registry map would have let an overly aggressive rollback pass. I needed to use something A had obtained **before** B ever ran.

I captured the actual `NotifyListener` passed to A’s `subscribe()`, sent it an override rule with `timeout=3210` and counted calls to `reExport()`. Then I failed B and delivered the same rule to the same listener. The first delivery was my control. Without it, a silent callback after rollback could just mean I had built a bad rule or wired up the fixture incorrectly.

On [the earlier implementation](https://github.com/apache/dubbo/blob/8e04375cb4631c4d18e6995943dc7bbef658ff46/dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/RegistryProtocol.java), the second delivery reached `doOverrideIfNecessary()` and hit a null pointer. B’s rollback had removed service-level state that A still needed. [I reported the callback failure](https://github.com/apache/dubbo/pull/16714#issuecomment-7719829059), and [Raman revised the listener cleanup](https://github.com/apache/dubbo/pull/16714#issuecomment-7724836835). At `84bbf632` the callback count went from one to two. The local exporter stayed alive until A released it.

That gave me a useful pair of assertions. While A was live I wanted zero calls to `local.unexport()`. Once the last owner was gone I wanted exactly one. The first assertion detects taking too much away. The second detects leaving too much behind.

## Two callers can lose different things

For the next test I kept A and removed the exception entirely. Both workers tried to export to **the same B**. This detail matters. Giving the workers different registry URLs would entitle each to a separate wrapper and a separate reference.

I replaced the inner map in `bounds` with a small subclass of `ConcurrentHashMap`. Its overridden `get()` saves the result of the real lookup. If that result is null, the worker waits at a two-party barrier before returning the saved value.

The position of the barrier does most of the work. A barrier before `registry.export(b)` would let the first thread finish before the second looked up B. A barrier after insertion would come too late. Here both workers have already read an empty slot. Even if one finishes the rest of the operation immediately, the other still returns the miss it saw.

On JDK 8, [Dubbo’s map helper](https://github.com/apache/dubbo/blob/84bbf6326909e79ee7b757500612301b48325397/dubbo-common/src/main/java/org/apache/dubbo/common/utils/ConcurrentHashMapUtils.java#L32-L59) follows a read, construct and `putIfAbsent` sequence. Each worker can construct a candidate. In [this version of RegistryProtocol](https://github.com/apache/dubbo/blob/84bbf6326909e79ee7b757500612301b48325397/dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/RegistryProtocol.java), constructing a wrapper already increments the shared exporter’s count.

The map picks one winner. What happens to the increment made by the loser?

![The count starts at one for A and rises to three for two candidates for B. Releasing the losing candidate lets the final two releases reach zero.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-discarded-reference-760x450.svg)

*Figure 1. I inferred these counts from the JDK 8 code path. The test observes the effect at the protocol boundary. The dashed path finishes with no call to the delegate’s unexport method.*

Clearing `acquired` on the losing thread made sense for rollback. It prevented that thread from later tearing down the winning registration. But clearing a pointer could never undo the increment that had already happened. The map retained A and one B. Destroying both paid back two of the three references. No future map traversal could find the discarded candidate to pay back the third.

There is a subtle trap in turning that explanation into an assertion. A count of three is perfectly legitimate while both candidates are in flight. I would expect the number of references to equal the number of installed wrappers only **after** temporary acquisitions and pending releases have settled. Waiting for both futures and then destroying the registry gave me an observable consequence of that rule without reading a private counter.

[When I posted both schedules](https://github.com/apache/dubbo/pull/16714#issuecomment-7725169903), I had to account for the same problem in my own earlier patch. Preserving A’s listener had given me no evidence about duplicate attempts at B.

## Why nine green tests on JDK 17 left a question open

On JDK 17 the helper delegates to the map’s native `computeIfAbsent()`. The overridden `get()` in my fixture no longer forces two mapping functions to run. A green result there still tells me that the observed registrations eventually release their exporter. It tells me very little about how the code handles a discarded candidate.

Raman [changed the losing path](https://github.com/apache/dubbo/commit/bf3ab0ac7305b685faddf0cee41194957efcf4f0) to release the discarded wrapper before clearing the acquisition. His nine tests passed on JDK 17. He explicitly asked for the JDK 8 run because that was where we could make the losing path execute. [My rerun confirmed the repair](https://github.com/apache/dubbo/pull/16714#issuecomment-7743765026).

That changed how I read a JDK matrix. Here the runtime version selects an algorithm inside Dubbo. If I had treated 17 as a more recent substitute for 8, I could have supplied the same green result before and after the fix.

## The last release has two moments

I then took the duplicate registration out of the experiment. A was the sole owner. I let its last release reach the underlying protocol’s `unexport()` and stopped it there with a latch. Only after the delegate signalled that cleanup had begun did I let B register.

At [bf3ab0ac](https://github.com/apache/dubbo/blob/bf3ab0ac7305b685faddf0cee41194957efcf4f0/dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/ReferenceCountExporter.java), the count had reached zero, but removal from the factory happened in a `finally` block after delegate cleanup. From the delegate’s point of view the exporter was shutting down. From the factory’s point of view it was still available.

![With eviction after cleanup B finds the old exporter. With eviction before cleanup B creates a replacement while the old delegate is paused.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-retiring-exporter-760x452.svg)

*Figure 2. The highlighted row is the same request in both runs. The totals include A’s original export. I counted calls to the mocked protocol while the first delegate was still blocked.*

I configured the protocol mock to return two distinct exporters in sequence. I expected the second call to `protocol.export()` before releasing the latch. Mockito saw one call in total. That single observation explains why balancing every increment in the first experiment still left a problem.

I also wanted to know whether B could **finish** while A was paused. I released B and verified cleanup on the replacement, then opened A’s latch in a `finally` block and joined the worker. Holding a shared lock across the old delegate’s cleanup would make that ordering impossible. The timeouts keep a broken test from waiting forever. The latch establishes the order.

### Moving eviction earlier still leaves a stale reader

Consider the interval between looking up an exporter and incrementing its count. A reader may already have the old Java object in a local variable when the releasing thread evicts it. Removing the map entry cannot revoke that local variable. Checking that the key exists again is equally dangerous once a replacement occupies it.

In [my proposed acquisition loop](https://github.com/apache/dubbo/blob/88fcdab7f7cec2b8ccc6789c9852b0ec544e4a35/dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/ExporterFactory.java), the part I care about most is the identity comparison.

```java
synchronized (exporter) {
    Holder<ReferenceCountExporter<?>> current = exporters.get(providerKey);
    if (current != null && current.get() == exporter) {
        exporter.increaseCount();
        return exporter;
    }
}
```

A failed comparison sends the caller around the loop again. [The last release](https://github.com/apache/dubbo/blob/88fcdab7f7cec2b8ccc6789c9852b0ec544e4a35/dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/ReferenceCountExporter.java) uses the same monitor to decrement and conditionally remove that exact instance. It leaves the monitor before invoking the protocol delegate.

That gives the two operations a defensible order. If the reader increments first, the concurrent release cannot be final. If retirement wins, the reader cannot acquire the old object even when another exporter has already taken its key.

There is a separate decision in [RegistryProtocol](https://github.com/apache/dubbo/blob/88fcdab7f7cec2b8ccc6789c9852b0ec544e4a35/dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/RegistryProtocol.java). I reserve a reference before updating the registry map so that a protocol export can run outside the map update. Only a newly installed wrapper keeps that reservation. If an existing wrapper wins, the caller gives its temporary reference back in `finally`. I can review that decision independently of the factory’s decision about which instance is safe to acquire.

## Replaying the same three tests six ways

For this note I went back and compiled [one three-test fixture](https://github.com/teavamc/engineering-notes/blob/5c81da4176787c4bfa0a7a8172da7c391ecbbed9/experiments/dubbo/RegistryExportRollbackTest.java) once with Zulu 8u514. I put those classes first on each revision’s test classpath and used JUnit Platform Console 1.14.4 in a separate JVM for each row. The second runtime was Zulu 17.0.21.1. Each cell counts passes across three repetitions, for 54 invocations in all.

| Revision | JDK | A’s callback | Two B calls | Retiring A |
| --- | --- | --- | --- | --- |
| [84bbf632](https://github.com/apache/dubbo/pull/16714) | 8 | 3/3 | 0/3 | 0/3 |
| 84bbf632 | 17 | 3/3 | 3/3 | 0/3 |
| [bf3ab0ac](https://github.com/apache/dubbo/pull/16714#issuecomment-7743107838) | 8 | 3/3 | 3/3 | 0/3 |
| bf3ab0ac | 17 | 3/3 | 3/3 | 0/3 |
| [88fcdab7](https://github.com/apache/dubbo/pull/16716) | 8 | 3/3 | 3/3 | 3/3 |
| 88fcdab7 | 17 | 3/3 | 3/3 | 3/3 |

Read down the JDK 8 rows first. The middle revision changes exactly one outcome. Then read across the two runtimes at that revision. The retirement failure survives both. That is why I agreed with Raman about keeping the retirement change in [#16716](https://github.com/apache/dubbo/pull/16716) as a separate follow-up to [#16714](https://github.com/apache/dubbo/pull/16714). These are snapshots of two proposals under review. The last pair of rows tests my branch independently.

To reproduce the schedules with Maven, use a disposable checkout of each revision. Copy the linked file into `dubbo-registry/dubbo-registry-api/src/test/java/org/apache/dubbo/registry/integration/`, replacing the longer test class on my branch in that checkout only. Set `JAVA_HOME` and `PATH` for each JDK and run from the repository root.

```sh
./mvnw -pl dubbo-registry/dubbo-registry-api -am \
  -Dtest=RegistryExportRollbackTest \
  -Dsurefire.failIfNoSpecifiedTests=false -Pskip-spotless test
```

Maven recompiles the fixture. For the table I reused the same compiled class to hold one more variable constant. If adapting the test to a newer implementation, check the map helper first. The barrier is deliberately coupled to the lookup it intercepts.

## What I learned from the remaining red check

[The longer test class](https://github.com/apache/dubbo/blob/88fcdab7f7cec2b8ccc6789c9852b0ec544e4a35/dubbo-registry/dubbo-registry-api/src/test/java/org/apache/dubbo/registry/integration/RegistryExportRollbackTest.java#L139-L357) also covers a waiting caller after a producer fails, a lookup racing with eviction and a listener installed during another registration’s rollback. All eleven cases passed on both JDKs locally. The mocked delegates establish which object Dubbo selects and releases. They cannot establish whether a real transport can bind the same port while a previous socket is closing.

A [red JDK 17 CI job](https://github.com/apache/dubbo/actions/runs/49603578210/job/152800393438) raised a different question. The registry cases passed, but `XdsDualProtocolTest` failed at line 141. After waiting for the directory to become empty, the test expected a null error and saw an `IllegalStateException`. I wanted to know whether that observation required my patch.

I ran the same XDS test on the upstream parent and the CI merge with JDK 17 and JaCoCo 0.8.15. In eight invocations sharing a JVM per revision, the assertion failed once on the parent and twice on the merge. With a fresh process each time, it failed zero times in three on the parent and once in three on the merge. I excluded concurrent full-class runs that timed out earlier during initialization.

[The result I could defend](https://github.com/apache/dubbo/pull/16716#issuecomment-7756513314) was narrow. The upstream parent could already reach the same assertion failure. Those small samples cannot tell me whether my change affects its frequency or what causes it.

That distinction is what I want to keep from this review. For XDS I could show that a failure was possible without my change. For the exporter I could stop execution at a particular point, change one ownership decision and predict which call Mockito would see next. The next time I review a shared resource cache, I’ll start with the two questions that made that prediction possible.

**Who gives back the reference acquired by a candidate that never enters the map? And at what exact point does a resource become impossible to acquire again?**
