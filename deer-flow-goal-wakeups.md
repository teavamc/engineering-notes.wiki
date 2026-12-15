# Why DeerFlow ran the same tool twice after one wake-up

I gave a waiting goal two more turns. A background batch finished, the agent checked its status, and the tool returned directly. Then the agent checked the status again. Both turns were gone.

The clue was a two-word string in the evaluator input, `finished:source`. I had put it in the test graph as the assistant’s reply **before** the batch finished. It was still the only nonempty assistant reply **after** the tool ran.

I had been counting how often the worker woke up. I needed to check which turn the worker was reading.

## One wake-up, two decisions

In DeerFlow, a goal can pause with the blocker `external_wait`. A native batch can carry a follow-up that the user already requested. When the batch finishes, the Gateway checks that the original thread and goal still match, that the source run succeeded, and that the goal is still waiting for the result. It can then admit a follow-up run.

I followed that run through two separate decisions.

1. **Can the goal wake up?** [The wake-up function](https://github.com/bytedance/deer-flow/blob/50023f34fa8472450cd80ed470105a359b9234f2/backend/packages/harness/deerflow/runtime/goal.py#L644-L665) increments `continuation_count` and stores `last_batch_wakeup_run_id`. If it sees the same admitted run ID again, it returns without charging the goal twice.
2. **Should the agent take another turn?** After the graph finishes, [the worker checks the saved messages](https://github.com/bytedance/deer-flow/blob/50023f34fa8472450cd80ed470105a359b9234f2/backend/packages/harness/deerflow/runtime/runs/worker.py#L3058-L3076). If it finds a completed assistant reply, the evaluator can decide that more work is needed.

The first decision spent one allowance, exactly as intended. The second spent the other one because my scripted evaluator returned an unmet verdict. The run ID check had done its job. The second turn was a new decision.

## The reply was durable. Was it current?

The worker needs a checkpoint ID and no pending writes. Those checks establish that the saved state is available. A checkpoint can still contain a perfectly valid answer to an earlier question.

I first ran into this with ordinary automatic continuations. A hidden message told the agent to continue. The agent used a direct-return tool and produced no new assistant text. Searching for the last visible text crossed the hidden message and landed on the previous assistant reply.

In [#9345](https://github.com/bytedance/deer-flow/pull/9345), I made the worker stop its backward search when it reaches the beginning of the current turn. With a changing tool result, the local graph went from eight tool executions to one. A manual follow-up stayed at one. Those counts include the first tool call.

[Totoro-qaq independently reproduced the result](https://github.com/bytedance/deer-flow/pull/9345#pullrequestreview-6353196037) and reported 513 passing focused tests. Then came the observation that led to this note. A batch waking a goal after `external_wait` still reused the previous reply on both versions.

## The two hidden messages looked alike

I compared the messages created by the two entry points. Both were hidden from the conversation view. Only [the ordinary continuation](https://github.com/bytedance/deer-flow/blob/50023f34fa8472450cd80ed470105a359b9234f2/backend/packages/harness/deerflow/runtime/goal.py#L757-L765) carried the marker that [the turn check](https://github.com/bytedance/deer-flow/blob/50023f34fa8472450cd80ed470105a359b9234f2/backend/packages/harness/deerflow/runtime/goal_progress.py#L35-L46) recognizes.

![The worker reads backward from the tool result. The batch marker ends the search before the old assistant reply.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/deer-flow-turn-search-760x376.svg)

*Figure 1. Read the checkpoint from top to bottom in time order. The solid arrow traces the backward search. The dashed segment shows how the older path reached the source reply.*

The Gateway already knows whether a follow-up is waking a goal. In [#9348](https://github.com/bytedance/deer-flow/pull/9348), I used that decision at [the point where the message is built](https://github.com/bytedance/deer-flow/blob/159701abcc38583a8bc8220c8fe5a1fd30540e0e/backend/app/subagent_batches/continuation.py#L106-L115).

```python
if goal_wakeup is not None:
    metadata["deerflow_goal_continuation"] = True
```

This keeps the existing visibility and input metadata intact. A batch follow-up with no waiting goal receives no extra marker. When the graph ends with a tool result alone, the worker stops with `no_durable_end_of_turn`. If the agent writes a fresh answer, the worker encounters that answer before it reaches the marker and can still evaluate it.

## Counting the calls

I used SQLite and PostgreSQL with the local Gateway admission path, a LangGraph checkpointer, a scripted model and a direct-return status tool. I fixed the limit at two continuations and made the evaluator return an unmet verdict whenever it was called. Both databases gave the same counts.

| Revision | Tool calls | Evaluations using the old reply | Allowances spent |
| --- | ---: | ---: | ---: |
| [Before #9345](https://github.com/bytedance/deer-flow/tree/ab300b69d060f261a080ff5b38beb37123703395) | 2 | 2 | 2 |
| [#9345 behavior](https://github.com/bytedance/deer-flow/commit/50023f34fa8472450cd80ed470105a359b9234f2) | 2 | 1 | 2 |
| [#9348 patch](https://github.com/bytedance/deer-flow/commit/159701abcc38583a8bc8220c8fe5a1fd30540e0e) | 1 | 0 | 1 |

The middle row explains why counting only the calls was misleading. The first stale evaluation had already authorized the second turn. That turn used an ordinary continuation, so #9345 stopped the next evaluation. By then both allowances were gone.

I also tried adding the marker to the revision before #9345. Both database cases still failed. The message producer has to identify the new turn, and the worker has to honor that boundary.

For a positive control, I let the agent write a new assistant reply and returned a satisfied verdict. The goal reached `achieved` with one allowance spent. Replaying the same dispatch did not add another turn. These are controlled outcomes with a local model stub. They tell me which branch ran, not how often a live model will choose it.

[Totoro-qaq repeated the tool-only case](https://github.com/bytedance/deer-flow/pull/9348#pullrequestreview-6353796343) on SQLite and PostgreSQL 17.11. The tool ran once, the evaluator saw no stale reply and the wake-up spent one allowance. Replaying the event returned the same run. That last check takes us back to the first question. The worker can recognize a repeated wake-up and still need a separate check for which turn owns the reply.

## A second question about time

A separate review of [#9346](https://github.com/bytedance/deer-flow/pull/9346) raised a related question. If I retry one failed prerequisite, should a worker poll decide whether its dependents run too?

With A failed and B waiting for A, an immediate retry could reset A before the worker had recorded B’s failure. If A succeeded, B could run. Waiting for a poll first left B failed. The [merged fix](https://github.com/bytedance/deer-flow/commit/1bc37bd1ccfcda0979b876401c533656cbd7295d) records both failures in one transaction when A exhausts its retries.

[Totoro-qaq pointed out a limit](https://github.com/bytedance/deer-flow/pull/9346#pullrequestreview-6353185323) that a clean database would miss. An older Gateway could already have saved a paused batch with A failed and B pending. The new transaction cannot change the past.

![Retrying A first can release B. Resuming first and waiting for B to fail keeps B stopped when A succeeds.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/deer-flow-retry-order-760x356.svg)

*Figure 2. Both paths start with the same stored state. The key event is the worker recording B’s failure before A is reset. Clicking resume alone does not establish that order.*

I simulated that stored state and checked both orders on both databases. If B must stay stopped, [the recovery note](https://github.com/bytedance/deer-flow/commit/3cf09b79311d269806e66174c7d0621c27f5aac1) recommends resuming while A remains failed, waiting until B visibly fails, then retrying A. **Resuming can start independent work.** I would check what else is ready before taking that step.

## How I would test the next continuation

I now put a recognizable string in the previous assistant reply and keep the new tool result different. Then I record the run ID, the continuation count before and after the graph, the tool invocation count and the assistant text passed to the evaluator. Finally I repeat the run with a genuine new answer.

That last control matters. A worker that never evaluates anything would pass the tool-only test. It would also fail to recognize the fresh answer that completes the goal.

For the exact regression cases, see [the batch wake-up tests](https://github.com/bytedance/deer-flow/blob/159701abcc38583a8bc8220c8fe5a1fd30540e0e/backend/tests/test_batch_followup_host.py#L523-L575) and [the prerequisite retry tests](https://github.com/bytedance/deer-flow/blob/03521b6e58d0372be362d5d21774a4dade107444/backend/tests/test_batch_dependencies.py#L123-L146).

**Revision status on December 15, 2026.** [#9345](https://github.com/bytedance/deer-flow/pull/9345) and [#9346](https://github.com/bytedance/deer-flow/pull/9346) had merged. The one-call batch wake-up result above is from [#9348](https://github.com/bytedance/deer-flow/pull/9348), which was still awaiting approval.
