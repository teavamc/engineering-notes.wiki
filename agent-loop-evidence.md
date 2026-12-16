# What earns an agent another turn?

I started with a practical question. Which open source agent projects would take a patch from me and give me useful feedback?

A few minutes later I was trying to explain why I wanted that feedback in the first place. Agent loops are becoming a significant part of the engineering work I want to do. I want to learn how other people build them, carry the useful ideas into the systems I work on, and come back with better questions. I also want a record of what I thought before I knew how those experiments would turn out.

The phrase I used was **以战养战**. The way I mean it here, each piece of real work should give me something I can use in the next one. A failing test. A distinction I had missed. A reviewer willing to ask what happens one event later.

I have a particular reviewer in mind.

## The difference between “again” and “next”

In DeerFlow I had a passing test for a goal that could wake up when a background batch finished. Deliver the completion again and the system returned the original run. Good. I could cross duplicate delivery off my list.

Then [Willem asked what would happen if the awakened agent submitted another batch](https://github.com/bytedance/deer-flow/pull/9348#discussion_r4932152568).

I had sent the same event twice. I had never sent two different events.

That small change exposed a goal with one automatic turn left and no way to spend it on the next completion. A tool had returned directly, leaving no fresh assistant answer to evaluate. My earlier change correctly kept an old answer away from the evaluator. It also left a recorded failure where the next dispatch needed to find a wait.

![A DeerFlow review cycle moves from an active goal, through an unused turn and a lost-wait hypothesis, to a test with a different batch.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/agent-loops-evidence-760x532.svg)

*Figure 1. The experiment changed when I changed the identity of the second event. Repeating the original test more often would have taught me very little.*

In the [revised test](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/tests/test_batch_followup_host.py#L523-L611), I replayed each completion, including the last one after the goal had been achieved. Each replay returned its original run ID. The two distinct batches got different IDs. The graph saw continuation counts of exactly `[1, 2]`. The evaluator ran once, on the fresh answer.

Even a replay after the budget was exhausted could return `dispatched`. The [lookup for an existing run](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/app/subagent_batches/continuation.py#L54-L62) happened before the decision to admit new work. The status I might have put on a dashboard could describe either a lookup or a new execution.

I wrote up [the experiment and its limits](https://github.com/teavamc/engineering-notes/wiki/deer-flow-second-wake) separately. The part I want to remember here is how quickly my idea of a good test changed in review. I had evidence for a safety property. Replaying a completion spent no extra turn. Willem’s question added a liveness property. A different eligible completion still had to be able to move the goal forward.

## Why I keep thinking about what comes after the harness

When I built [LocalMCP with Spring AI](https://github.com/teavamc/engineering-notes/wiki/agent-infra-localmcp), I was comfortable throwing away an agent instance after a request. The Spring application stayed alive. I could select methods from existing beans, expose those methods to the model and resolve identity when a tool ran.

Now I want to ask what happens when the work outlives that instance. If a fresh instance inherits a conversation, what else must it inherit to make a defensible next decision?

In conversation I called the agent loop “the next generation of the harness.” I want to keep that phrasing here as a prediction about where my engineering attention is moving. Plenty of harnesses already contain a loop. What changes for me is the unit I need to reason about, from a single invocation to a goal that survives many invocations.

I find four questions useful even when one library implements all four pieces.

- **Model.** Given the evidence in this request, which action can it propose?
- **Harness.** Which tools, context and permissions can this invocation use?
- **Loop.** What did the last action establish, and does it justify continuing, waiting, changing course or finishing?
- **Runtime.** Which facts will the next worker recover if this one disappears?

![A proposed agent loop reads durable state, chooses an action and records the outcome. A wait resumes on a matching event. Verification permits completion.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/agent-loops-action-760x494.svg)

*Figure 2. A policy I want to test. The path through a wait returns to a fresh read of the run. The event may have spent its turn already.*

The easiest detail to overlook in that drawing is the gap between acting and recording. An external operation can succeed before the worker saves its result. On recovery, an empty result field tells me what the worker managed to record. It says very little about what the remote system did.

My first question for a business integration is whether I can recover an operation ID or look up an outcome independently. If neither is possible and repeating the action has consequences, I want the loop to be able to say *outcome unknown* and ask for help. A retry budget tells me how many more attempts I can afford. It cannot tell me whether attempt two is legitimate.

That is the engineering content I want behind a claim that an agent can work independently. Give me a trace where the first plan failed, show me what the agent learned, and let me explain why it was allowed to act again.

## Three places where the next decision gets difficult

I picked the following cases because each changes what I would put in a test. The DeerFlow results above are from my own work. For the projects below I read the upstream patches, reports and tests. I have not replayed these cases locally.

### OpenCode saves the decision made before a tool ran

I used to think about retrying an idempotent tool in terms of its external effect. [OpenCode #68173](https://github.com/anomalyco/opencode/pull/68173/files) adds a useful complication. A plugin can rewrite the input before the tool sees it. In the reported Code Mode path, resuming a suspended script could run the before hook twice and give the retried call the program’s original input.

Which input belongs to that logical call? I would have been tempted to reconstruct it from the program. That throws away a decision the plugin already made.

The patch keeps the nested call ID and the tool and input produced by the hook for eligible calls. Suspension keeps the record. Settlement removes it. There are real limits here. The path is for idempotent calls without redirection, and a value that changes on a JSON round trip cannot safely be restored this way. The hook can run again in that case.

The test I would borrow has a before hook that visibly changes an argument. Run once without suspension, then suspend and resume the same program. Compare the input the tool actually received and the call IDs seen by both hooks. Counting successful tool returns would miss the bug. I would also include a value that fails the serialization check so the test documents the boundary of the guarantee.

### AgentScope separates the lifetime of a stream from the lifetime of work

In [AgentScope #4568](https://github.com/agentscope-ai/agentscope/pull/4568/files), a client could close its reply stream after receiving a progress message. The remote executor kept working. The adapter had discarded the task ID from submitted and working updates, so the next attempt had no ID to look up. The contributor reported two executor starts on a local A2A server before the change and one afterward.

Keeping the ID makes a better decision possible. A running task can block a duplicate request. A task waiting for input can continue. A completed task can give way to a new one. The same local observation, a closed stream, is compatible with all three.

[Another AgentScope patch](https://github.com/agentscope-ai/agentscope/pull/4307/files) follows the consequences of interruption in the other direction. A polite interruption message could be saved to long-term memory as the answer to the original question. The Mem0 middleware now checks the finish reason on that path. The patch deliberately preserves the previous treatment of replies that reached the iteration limit.

Reading those changes together gave me a question I want to take into a design review. **When I say “finished,” whose work do I mean?** The client may be done listening. The remote executor may still be running. The memory writer may have no answer worth keeping.

### Hermes Agent makes me define progress twice

[Hermes Agent #170555](https://github.com/NousResearch/hermes-agent/issues/170555) describes a long conversation with repeated tool calls after the last user message. In the quoted logs the transcript grows from 291 to 309 messages. The window exposed for summarization stays at `(5..7)`. The compressor estimates that its summary would be larger than the window and leaves the transcript alone.

I like that local decision. Paying for a summary that grows the prompt would be a poor trade. What interests me is the next decision. When a new tool result arrives, has anything changed that makes the same compression attempt worth reconsidering?

![Of 1,376 reported starts, 832 skipped and 101 completed with less than a fifth fewer messages. Eight starts are unaccounted for by the two reported outcome totals.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/agent-loops-counts-760x466.svg)

*Figure 3. My arithmetic on the reporter’s aggregate counts. The eight starts are the difference between 1,376 and the reported 832 skips plus 536 completions. I do not know their outcomes.*

The headline number is tempting. Of the 1,376 starts, 933 either skipped or reduced the message count by less than 20%. That gives 67.8%. A single large tool result could dominate a prompt, though. Removing it could save most of the tokens while barely changing the message count. The quoted skip path also explicitly says it made no summarizer call. Multiplying 832 by a model-call price would produce an imaginary bill.

I need two measures of progress. Did the **compressor** recover enough room for the next request? Did the **agent** get closer to its goal? An agent can finish useful work while a compression policy wastes effort. A compressor can shrink a transcript beautifully and remove the one fact the agent needed.

There are reasons to be cautious about the proposed cause. The reporter used a checkout with local changes and also reported a database error in a separate tool-result pruning path. The aggregate counts do not tie every skip to the same window. Even a perfect reproduction of one log sequence would leave its prevalence open.

## The experiment I want to run next

I would start with [the Hermes compressor](https://github.com/NousResearch/hermes-agent/blob/main/agent/context_compressor.py) and [the conversation code that decides when to call it](https://github.com/NousResearch/hermes-agent/blob/main/agent/conversation_compression.py). I would pin the upstream revision, give the test a deterministic token estimator and record the eligible message IDs, estimated token cost, skip reason and actual summarizer invocations. I want to see where the caller and the compressor disagree about the value of another attempt.

I would run four variations on the same transcript.

1. Append tool results that stay inside the protected tail. Check whether the candidate content and estimated benefit actually stay fixed.
2. Move the last user boundary. Check whether newly eligible content can make compression worthwhile immediately.
3. Keep the number of messages fixed and change the size of one eligible tool result. This is the control for a policy that accidentally treats message count as cost.
4. Run with pruning available and then with pruning unavailable. Record which path changed the transcript before attributing the outcome to compression.

The most useful result might be a reason to abandon my first idea. A cooldown keyed only by the last user message could suppress useful work in the third case. A test that rewards fewer attempts in the first case would make that regression look like a win.

Before proposing a patch I want evidence for both halves of the behavior. Repeated checks with unchanged inputs should have a bounded cost. A meaningful change must still get through. That is the same pair of questions I learned to ask in DeerFlow.


## Choosing a community that can change my mind

I originally went looking for projects that accepted outside contributions. I still care about that. Preparing a clean reproduction and maintaining a patch through review takes time. I also care about what comes back across the table.

[Totoro’s DeerFlow review](https://github.com/bytedance/deer-flow/pull/8437#issuecomment-7042242744) describes a local check of the Ollama fallback and what happened when both attempts hit the output limit. In [Hermes #165324](https://github.com/NousResearch/hermes-agent/pull/165324#issuecomment-7493640147), a collaborator explained how the original contributor’s commit was retained in another PR and listed additional readers affected by the same assumption. I could learn something from either exchange even if I never touched the implementation.

I looked at a small selection of outside PRs involving retries, resumes, interrupts and compaction. DeerFlow gave me the clearest examples of detailed review in that selection. [AgentScope](https://github.com/agentscope-ai/agentscope/pull/4568) showed that an external contributor could change a core recovery path. OpenCode’s fast-moving Code Mode work was useful to read, though several of the quick merges I checked came from branches in the repository itself. They tell me little about the wait for an outside contributor. Its [contribution guide](https://github.com/anomalyco/opencode/blob/dev/CONTRIBUTING.md) asks for an existing issue on bug fixes.

I would choose Hermes for the next experiment because the report gives me a concrete way to be wrong. For OpenCode I would start by reading and reviewing an existing change. Two proposed fixes already accompanied [the report of a failed draft leaking into piped output](https://github.com/anomalyco/opencode/issues/70764) when I looked. A third implementation would need a genuinely different finding.

## What I want to bring back to work

![Open source failures lead to isolated reproductions, review and writing, then tests of local assumptions that inform the next question.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/agent-loops-practice-760x532.svg)

*Figure 4. How I want to practice 以战养战. The trip back from business engineering to open source carries a question that can be reproduced independently.*

If I take one thing from these projects into my next business design review, it will be a request for two traces. Give me one successful run and one run interrupted at the most inconvenient point. Let me find the first decision where their histories should diverge. Then show me which persisted fact makes that decision possible.

Here is the list I want to reopen in six months.

| Area | Question I want to answer from a trace |
| --- | --- |
| Loop convergence | What changed between the last two attempts that justified another one? |
| Context engineering | Which fact must survive compression for the next decision to remain correct? |
| Execution semantics | What identifies a logical operation across retries and input rewrites? |
| Recovery | How can a fresh worker distinguish a missing result from work that never started? |
| Multi-agent coordination | Which participant is still working after the caller stops listening? |
| Evaluation | Which evidence belongs to this turn, and who can declare the goal complete? |

For each investigation I want to keep four short entries in my notes. **Observation** records the symptom in the reporter’s terms. **Evidence** attaches a revision, a trace and a control. **Hypothesis** names the explanation and the result that would make me give it up. **Transfer** names one assumption I can test in my own system and where the analogy breaks.

The last entry is the easiest one to skip. OpenCode can replay a saved input under specific conditions. A business tool may need a new authorization decision on every attempt. Copying the entire replay policy could preserve the right argument and carry forward a decision that has expired. I want to be precise about which decision I am borrowing.

A useful investigation can end with a regression test, a change to a local design, or a reason to leave upstream code alone. I want to keep those outcomes alongside the merged PRs. Otherwise, when I look back, I will see a history in which every idea worth writing down conveniently turned into a patch.

The question I want to leave myself is the one I wish I had asked before that first DeerFlow review.

*I know what happens when the same thing arrives again. What happens when the next thing arrives?*
