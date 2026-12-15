# Why a second batch could not wake the same DeerFlow goal

One turn left. One batch finished. The Gateway returned `suppressed`.

I had just fixed a case where DeerFlow ran a tool twice. My regression test stopped after the first wake-up, exactly where the numbers looked right. The tool had run once, the evaluator had stayed quiet, and the goal had spent one of its two continuations.

Then [Willem asked what would happen next](https://github.com/bytedance/deer-flow/pull/9348#discussion_r4932152568). What if the tool had just submitted another batch?

I extended the test until that batch finished. On both SQLite and PostgreSQL, the goal was still active. It had enough budget to continue. It would take a new user message to get it moving again.

## The two fields I had stopped reading

In [the first experiment](https://github.com/teavamc/engineering-notes/wiki/deer-flow-goal-wakeups), I traced a stale assistant reply through the worker. [#9345](https://github.com/bytedance/deer-flow/pull/9345) taught the worker where to stop searching for a reply. The [first commit of #9348](https://github.com/bytedance/deer-flow/commit/159701abcc38583a8bc8220c8fe5a1fd30540e0e) marked a batch wake-up as the start of a new turn. Together those changes kept a reply from before the wait out of the evaluator.

That left the worker with a tool result and no assistant answer. It saved `run_failed` in `last_evaluation.blocker` and `no_durable_end_of_turn` in `last_evaluation.stand_down_reason`. My original test even asserted that second value.

The [next dispatch](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/app/subagent_batches/continuation.py#L83-L97) reads those fields. For an active goal with a matching objective and creation time, [the eligibility check](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/packages/harness/deerflow/runtime/goal.py#L637-L641) still requires both waiting markers and enough budget. The worker had erased the evidence that the goal was waiting.

![The first wake leaves one turn in both versions. Saving run_failed suppresses the next wake. Keeping external_wait admits it.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/deer-flow-second-dispatch-760x440.svg)

*Figure 1. Each gray box shows the blocker above the stand-down reason. The first visible difference in execution comes when the second batch completes.*

## What a tool result can tell me

I could have let the Gateway wake any active goal with budget left. That would also let a batch restart a goal that had stopped for another reason.

Instead I changed [what the worker saves](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/packages/harness/deerflow/runtime/runs/worker.py#L3315-L3337). The run ID has to match the recorded batch wake. The previous evaluation must carry both external-wait markers. The checkpoint must have an ID and no pending writes, and the last message must be a tool result. In that case the worker keeps the goal waiting and skips evaluation.

There is a limit to what I can infer here. A final tool message alone cannot tell me whether a second batch exists. The worker preserves eligibility. A matching batch still has to finish and pass the Gateway checks before another run can start. The patch schedules no automatic retry.

## Four deliveries, two runs

I gave the goal two continuations. During the first wake the scripted graph submitted a second batch through the batch service and returned a tool result. I replayed the first dispatch before finishing the second batch. On the second wake I supplied a fresh assistant answer and let the evaluator accept it. Then I replayed that dispatch too.

![The continuation count rises from zero to one on the first wake and to two on the second. Replaying either dispatch leaves it unchanged.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/deer-flow-wake-count-760x360.svg)

*Figure 2. Each position is an event in the test, with no elapsed time implied. Open circles mark replays that returned the original run ID.*

The flat steps matter as much as the rises. If every delivery spent a turn, replaying the first event would exhaust the budget. If the Gateway treated every batch for the same goal as a duplicate, the second rise would disappear.

I checked three outcomes in [the regression test](https://github.com/bytedance/deer-flow/blob/0b8bf90c090990f2b8333a2cbbbaad02628cf309/backend/tests/test_batch_followup_host.py#L523-L611).

| Case | Continuations spent | Evaluator calls | Outcome |
| --- | ---: | ---: | --- |
| Fresh answer on wake 1 | 1 | 1 | Goal achieved |
| Tool result on wake 1 | 1 | 0 | Waiting for the next result |
| Fresh answer on wake 2, including both replays | 2 | 1 | Goal achieved |

The first row is a separate control. The last two are cumulative observations from the same sequence. I ran both paths against SQLite and PostgreSQL using a scripted graph and evaluator. The database writes, dispatches and worker runs were real. These tests cannot tell me how often a live model will end a turn after submitting a batch.

## Where I end a regression test now

I saw the same testing mistake from the other direction in [#9346](https://github.com/bytedance/deer-flow/pull/9346). When prerequisite A exhausted its retries, a worker poll used to record the failure of dependent B later. Retrying A before that poll could let B run too. The [merged change](https://github.com/bytedance/deer-flow/commit/1bc37bd1ccfcda0979b876401c533656cbd7295d) records both failures in one transaction. I could test that decision by retrying A immediately, before a poll could hide the difference.

In one case a dependent could run when it should have stayed stopped. In the other a waiting goal stayed stopped when it could have run. Both looked plausible if I ended the test at the first successful operation.

I now ask which operation will read the state I just asserted. For this patch, the most useful line in the test was the one that finished the second batch.

*As of December 15, 2026, #9345 and #9346 had merged. The two-wake result is from [0b8bf90](https://github.com/bytedance/deer-flow/commit/0b8bf90c090990f2b8333a2cbbbaad02628cf309) on [#9348](https://github.com/bytedance/deer-flow/pull/9348), still under review.*
