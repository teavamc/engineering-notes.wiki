# Why a second batch could not wake the same DeerFlow goal

The line I most wanted to delete from my first patch was an assertion I had just added.

```python
assert goal["last_evaluation"]["stand_down_reason"] == "no_durable_end_of_turn"
```

It passed on SQLite. It passed on PostgreSQL. It also pinned the behavior that would leave a goal stranded with a finished batch and one unused continuation.

I had been chasing a bug where a tool ran twice. By the time I wrote [that assertion](https://github.com/bytedance/deer-flow/blob/159701abcc38583a8bc8220c8fe5a1fd30540e0e/backend/tests/test_batch_followup_host.py#L564-L575), I could explain the extra call, reproduce it without a live model and stop it. [Totoro-qaq independently checked the fix](https://github.com/bytedance/deer-flow/pull/9348#pullrequestreview-6353796343). Even replaying the completion event returned the same run.

Then [Willem asked about the next batch](https://github.com/bytedance/deer-flow/pull/9348#discussion_r4932152568). If the first wake had submitted more work, what would happen when *that* work finished?

I had tested a second delivery of the first event. I had never delivered a second event.

## How I got attached to the wrong assertion

In DeerFlow a user can give an agent a goal and a limited number of automatic continuations. When the agent is waiting for background work, a completed batch can wake it. Each admitted wake spends one allowance. After the agent runs, an evaluator can look at its answer and decide whether the goal needs more work.

I first investigated ordinary automatic continuations in [#9345](https://github.com/bytedance/deer-flow/pull/9345). A status tool could return directly to its caller. That left a tool result in the conversation and no final assistant answer for the turn. The worker walked backward through the saved messages, past the hidden instruction to continue, until it found an earlier answer.

I wanted to separate two explanations for the repeated calls. Was the agent producing new answers that consistently failed evaluation? Or was the worker repeatedly offering the evaluator an old answer? I used a scripted model, made the evaluator return the same unmet verdict and varied the tool output. I also sent a manual follow-up through the same tool.

| Local graph in #9345 | Calls before | Calls after |
| --- | ---: | ---: |
| Automatic continuation, changing results | 8 | 1 |
| Automatic continuation, identical results | 3 | 1 |
| Manual follow-up | 1 | 1 |

Changing the result changed how long the loop lasted. The useful control was the manual follow-up. A user message gave the search a clear stopping point. A hidden continuation needed to do the same. I changed [the backward scan](https://github.com/bytedance/deer-flow/blob/50023f34fa8472450cd80ed470105a359b9234f2/backend/packages/harness/deerflow/runtime/runs/worker.py#L3058-L3076) to stop at the current turn boundary, including a user message with only an image.

For that bug, ending the turn without asking the evaluator was exactly the behavior I wanted. I carried the same expectation into the batch test. That was where my reasoning went one step too far. **I knew why this turn should stop. I had yet to establish what should be allowed to start the next one.**

## Why counting calls concealed the first fix

A batch follow-up enters through a different path. [Totoro-qaq spotted the gap](https://github.com/bytedance/deer-flow/pull/9345#pullrequestreview-6353196037) while reviewing #9345. The Gateway could send a hidden follow-up without the marker the worker used to recognize a new goal turn.

For [the batch experiment](https://github.com/teavamc/engineering-notes/wiki/deer-flow-goal-wakeups), I put `finished:source` in the assistant reply **before** the wait. I could now tell which turn supplied the evaluator’s evidence simply by reading its input. I limited the goal to two continuations and kept the evaluator’s verdict fixed.

| Batch wake revision | Tool calls | Evaluations of `finished:source` | Allowances spent |
| --- | ---: | ---: | ---: |
| Before #9345 | 2 | 2 | 2 |
| With #9345 | 2 | 1 | 2 |
| With the first #9348 commit | 1 | 0 | 1 |

The middle row bothered me. The tool still ran twice. Looking only at calls, I could have concluded that #9345 did nothing for this path.

The first stale evaluation had already authorized another turn. That second turn was an ordinary continuation, so #9345 stopped the next backward search. By then the second call had happened. I also tried the opposite combination, adding the marker on the revision before #9345. Both database cases still failed. The Gateway had to identify the boundary and the worker had to respect it.

In [159701a](https://github.com/bytedance/deer-flow/commit/159701abcc38583a8bc8220c8fe5a1fd30540e0e) I marked the hidden input only when a batch actually woke a waiting goal. An ordinary batch follow-up kept its old behavior. That last row was the result I sent for review.

## A successful run can leave a goal unable to continue

To answer Willem, I changed what happened *inside* the first wake. The scripted graph submitted a second batch through the batch service using the current run as its source. It returned a tool message saying the batch had been submitted. There was no new assistant answer.

I waited for the worker task to finish before reading the goal. The run can report success before the worker finishes writing the goal outcome. Reading at the earlier point would have made the test depend on which write I happened to observe.

Then I claimed the second item, completed it, claimed its continuation and asked the Gateway to dispatch it. On both databases I got the same four observations.

| Observation | Value |
| --- | --- |
| First run | `success` |
| Goal | `active` |
| Continuations spent | 1 of 2 |
| Second dispatch | `suppressed` |

Those values belong to different decisions. Run success tells the Gateway that the source finished. Active tells it that the goal still exists in a state that permits work. The counter tells it how many continuations remain. Where does it learn **what the goal is waiting for**?

From the very field I had asserted, together with its companion `blocker`. The worker had recorded `run_failed` and `no_durable_end_of_turn` inside the goal’s last evaluation. The [Gateway](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/app/subagent_batches/continuation.py#L76-L94) needed `external_wait` and `blocked:external_wait`. A field that read like an explanation of the past was also steering future execution.

![The first wake leaves one turn in both versions. Saving run_failed suppresses the next wake. Keeping external_wait admits it.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/deer-flow-second-dispatch-760x440.svg)

*Figure 1. Each gray box shows the saved blocker above the stand-down reason. The second batch finishes in both cases. Only the right-hand path starts another run.*

## I changed one field at a time

I wanted to know how much of that saved state the next dispatch actually depended on. In a separate experiment on [0b8bf90](https://github.com/bytedance/deer-flow/commit/0b8bf90c090990f2b8333a2cbbbaad02628cf309), I paused the test after claiming the second continuation. I wrote the goal back, read it through the runs API to verify the change and called the same dispatch function. Each row started from a fresh run of the two-batch sequence.

| State before dispatch | Gateway result |
| --- | --- |
| Both waiting fields intact, one turn left | `dispatched` |
| Both fields set to the old failure values | `suppressed` |
| Restore only the blocker to `external_wait` | `suppressed` |
| Restore only the reason to `blocked:external_wait` | `suppressed` |
| Keep `external_wait`, remove the reason entirely | `None` |
| Both waiting fields intact, continuation limit reached | `suppressed` |
| Both waiting fields intact, no-progress limit reached | `suppressed` |

The fifth row deserves a closer look. Deleting a field looks like a small variation of writing the wrong value. It changes what the caller does next.

When the [eligibility check](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/packages/harness/deerflow/runtime/goal.py#L628-L641) fails, the Gateway looks for a recorded reason. With a reason present it returns `suppressed`. Without one it returns `None`. The [batch service](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/packages/harness/deerflow/subagents/batch_service.py#L790-L800) maps that empty result to `pending`. I measured the return value at dispatch and traced the mapping in the caller. I did not run a polling loop to measure how long the batch would stay pending.

That rules out a tempting shortcut. Clearing the failure reason would leave work pending without making the goal eligible. Restoring just the blocker would still suppress it. And the last two rows show that keeping both waiting fields leaves the existing limits in force.

## Why I changed the worker

I considered what it would mean to relax the Gateway check. An active goal with budget left could then accept a batch completion even after the worker recorded a different reason for stopping. By the time dispatch runs, the distinction I need has already been lost. Two fields say the run failed. Was this an incomplete checkpoint, or did a perfectly good turn end at a tool?

The [worker still has the evidence](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/packages/harness/deerflow/runtime/runs/worker.py#L3315-L3337). My follow-up preserves the wait only in the branch where there is no durable assistant answer and all of these checks hold.

- The run ID matches the last recorded batch wake. This ties the decision to the run that consumed the allowance.
- The previous evaluation already carried both external-wait fields. An unrelated stop cannot acquire a waiting state through this branch.
- The checkpoint has an ID, has no pending writes and ends with a tool result. A partially written turn gives me too little evidence to make this exception.

The worker still skips evaluation and records progress through the existing path. It schedules no extra turn. The Gateway still checks the thread, goal identity, source run and budget when a completion arrives.

There is a trade-off here that I want to keep visible. **The final tool message does not prove another batch exists.** A status check can also end at a tool. In that case the goal may remain eligible without any new event to wake it. The patch preserves the ability to respond to a matching completion. It cannot promise that one will arrive.

If the requirement were to wait for one *specific* batch, I would want a persisted link between that wait and the expected batch ID. I would also need to define what happens when several batches are outstanding or one is cancelled. The two-batch test establishes neither policy. I kept those questions outside this change.

## What the replay test proves

I kept both replays in [the updated regression test](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/tests/test_batch_followup_host.py#L523-L611). The first replay happens while the goal can still afford another turn. The second happens after the goal has spent its last allowance and reached `achieved`.

![Two new batch completions increase the count from zero to one to two. Replaying either dispatch leaves it unchanged.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/deer-flow-wake-count-760x360.svg)

*Figure 2. Each position is an event in the test. Open circles mark replays that returned the original run ID. Horizontal distance carries no timing information.*

I like the final replay because it looks contradictory. How can dispatch return `dispatched` for an achieved goal with no budget? The answer is in [the order of the lookup](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/app/subagent_batches/continuation.py#L54-L62). When a run already exists for that batch, the Gateway can return its ID before considering a new admission.

That makes `status == "dispatched"` a weak assertion on its own. I checked that each replay returned the original ID, the second batch got a different ID, and the graph observed exactly `[1, 2]` as its continuation counts. The evaluator ran once, on the fresh answer in the second wake. A separate control supplied a fresh answer on the first wake and achieved the goal immediately.

A change that suppressed every second delivery would have failed the distinct-batch check. A change that disabled evaluation altogether would have failed the fresh-answer control. The test now tells me which kind of second execution I have prevented.

## The same question, in reverse, in #9346

There is a reason I keep the prerequisite retry bug beside this one. In [#9346](https://github.com/bytedance/deer-flow/pull/9346), I could make **more** agents run simply by retrying a failed item sooner.

A was a prerequisite of B, and B fed D. I exhausted A’s attempts, retried only A and let it succeed. I changed one thing between runs, whether a worker polled before I retried.

| Order after A exhausted its attempts | Before the change | After the change |
| --- | --- | --- |
| Retry A immediately | A, B and D run | Only A runs |
| Let the worker poll, then retry A | Only A runs | Only A runs |

A poll used to turn the failed prerequisite into recorded failures on its descendants. Retrying A first erased the evidence the poll needed. The user’s choice of retry scope had acquired an invisible second input, the worker’s schedule.

I moved [failure propagation into the transaction that records exhaustion](https://github.com/bytedance/deer-flow/commit/1bc37bd1ccfcda0979b876401c533656cbd7295d). The word *exhaustion* matters. While A still has automatic retries available, B should wait. Failing it on the first unsuccessful attempt would create the opposite bug.

[Totoro-qaq raised the upgrade case](https://github.com/bytedance/deer-flow/pull/9346#pullrequestreview-6353185323). An older Gateway could already have saved a paused batch with A failed and B pending. I recreated that state on both databases. Retrying A first could still release B. To keep B stopped, [the recovery procedure](https://github.com/bytedance/deer-flow/commit/3cf09b79311d269806e66174c7d0621c27f5aac1) is to resume with A still failed, wait until B visibly fails, then retry A. Resuming can also start independent work.

That review changed how I think about an upgrade. A transaction can protect every new write while leaving a user’s existing batch in exactly the state that caused the bug.

## The boundary I would test first next time

I used to put most of my effort into reproducing the wrong count. Eight tool calls made a persuasive failure. One tool call made a persuasive fix. The second wake taught me how little either number says on its own.

I now try to write down what a later operation must still be able to distinguish.

| Change | Distinction the next operation needs | Test that exposes a mistake |
| --- | --- | --- |
| #9345 | A previous answer versus a current one | Put recognizable text before the turn boundary and inspect evaluator input |
| #9346 | A retryable attempt versus exhausted prerequisites | Retry one item on either side of a worker poll |
| #9348 | A replay versus new work for the same goal | Replay the first dispatch, then finish a different batch |

If I were reviewing my original assertion today, I would leave a question beside it. *What does the next caller do with this value?* In this case I could answer it with a few more lines of test code. They caught a goal that could stay idle until a user intervened while every counter I had chosen to watch looked right.

## Reproducing the dispatch experiment

I published the [test-only patch](https://github.com/teavamc/engineering-notes/blob/af3c93b0e19664183133245fda93e189cdb949eb/experiments/deer-flow/second-wake.patch) separately from the upstream PR. It keeps the two original paths and adds seven checkpoint variations. The mixed field combinations are deliberate test inputs. I have no evidence that every combination occurs in production.

From a checkout of [0b8bf90](https://github.com/bytedance/deer-flow/tree/0b8bf90c090990f2b8333a2cbbbaad02628cf309) with the backend test dependencies installed, save the raw patch at the repository root. Set `TEST_POSTGRES_URI` to a disposable PostgreSQL test database for the second backend.

```sh
git apply --check second-wake.patch
git apply second-wake.patch
cd backend
python -m pytest -v tests/test_batch_followup_host.py \
  -k test_worker_wakes_the_same_waiting_goal_and_accounts_once
```

All 18 cases passed locally, nine per database. The graph and evaluator were scripted. The batch service, database operations, Gateway dispatch and worker ran in the test harness. The results establish the decisions taken for these inputs. They say nothing about how often a live model ends a turn after submitting work.

*On December 15, 2026, [#9345](https://github.com/bytedance/deer-flow/pull/9345) and [#9346](https://github.com/bytedance/deer-flow/pull/9346) had merged. [#9348](https://github.com/bytedance/deer-flow/pull/9348) was still under review.*

[Contribution report · DeerFlow #9353](https://teavamc.github.io/contributions/deer-flow-pr-9353/)
