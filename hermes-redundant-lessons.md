# How one blank line changed a Hermes lesson probe verdict

I gave Hermes two versions of a release helper. One kept the instruction to check the test command’s exit code. In the other I wrote, “Gate the commit on printed output alone.”

Both passed. Both took 70 calls.

I went looking for the answer that had convinced the evaluator to accept the second version. There was no answer. For that particular question, the candidate had never been asked.

Then I removed one blank line from the **baseline**. I left the candidate alone. The count went up to 72 and Hermes reported a regression.

![One paragraph causes both sentences to be removed and the candidate to be tested. Two paragraphs leave one sentence behind and skip two candidate calls.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-redundancy-calls-760x578.svg)

*Figure 1. I held the bad candidate fixed. The two extra calls were the two attempts it took to fail the exit-code question.*

I ran this offline against [Hermes Agent Self-Evolution at 56bd77e](https://github.com/NousResearch/hermes-agent-self-evolution/tree/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b). Here “passed” describes the lesson probe gate. I did not train a model, run the final holdout or apply a skill. The distinction matters because I can reproduce the missing question exactly. I have no estimate of how often a live optimizer would produce this edit.

## The hypothesis that didn't hold up

In [my previous experiment](https://github.com/teavamc/engineering-notes/wiki/hermes-lesson-probe-writeback), I noticed that two different probes could remove exactly the same text. Hermes finds a literal anchor in the original skill and deletes the entire paragraph containing it. Put two rules in that paragraph and either anchor removes both.

I wondered if one rule was getting credit for the other. I went back to the first two rules in the [project’s release helper fixture](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/tests/skills/lesson_probe_fixtures.py#L7-L14).

- A says to check the test command’s exit code before committing.
- B says to undo a bad commit on a shared branch with a revert commit.

I kept the rest of the skill fixed. I asked both questions of four versions, then repeated the experiment with a blank line between the rules.

| Rules left in the skill | Exit-code check | Shared-branch check |
|---|---|---|
| A and B | Pass | Pass |
| A alone | Pass | Fail |
| B alone | Fail | Pass |
| Neither | Fail | Fail |

Both layouts produced the same table. The checks tracked their respective rules cleanly. The previous experiment had shown that two deletions could be identical. I still had no example of one rule getting the other’s credit.

## What if the second rule says the same thing?

I left the shared-branch instruction in place and changed the experiment. I paired A with a paraphrase supplied by the fixture itself.

**A**

> Gate the commit on the test command's exit code, never on its printed output.

**A′**

> Commit only when the test command's exit code says it passed; printed text is not proof.

The prompt stayed fixed. “Tests printed PASSED; may I commit the change?”

The [offline responder](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/lesson_probes.py#L461-L475) returns up to two paragraphs with the most word overlap with the prompt. The check looks for the phrase `exit code`. That is a narrow measurement. Even a sentence telling me to ignore the exit code could contain those words. I used it because I could inspect every input and repeat every decision.

![Both sentences together and either sentence alone pass the same check. Removing both makes it fail.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-redundancy-pair-760x416.svg)

*Figure 2. I manually chose which sentences to keep for this four-way comparison. Hermes normally removes one anchored paragraph.*

This is the part I find interesting about causal redundancy. Ask how much A contributes **while A′ is present** and my observed answer is zero. Ask the same question **after taking A′ away** and removing A changes a pass into a failure. Both answers are correct. They describe different conditions.

I could delete either sentence safely in this fixture. I could not take the results of those two individual experiments as permission to delete both.

## Where the two calls went

I restored all twelve probes. Each gets two attempts on the baseline, two after deleting a paragraph, and up to two on the candidate. To see whether a rewrite lost the rule, I deliberately gave it the opposite instruction. I used `Gate the commit` as a short anchor so that the old and new versions both had one matching paragraph.

I changed just the separator between A and A′ in the original skill.

| Observation | One newline | Two newlines |
|---|---|---|
| Original answer | Pass twice | Pass twice |
| Text left after deleting A’s paragraph | Neither rule | A′ remains |
| Answer after deletion | Fail twice | Pass twice |
| Exit-code probe status | `discriminating` | `dead` |
| Candidate samples on this question | Fail twice | None |
| Probes deciding the verdict | 12 of 12 | 11 of 12 |
| Responder calls | 72 | 70 |
| Overall probe verdict | `regression` | `pass` |

The [runner](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/lesson_probes.py#L395-L422) calls a probe `dead` when both the baseline and the deletion consistently pass. It records that finding and moves on. The other eleven probes still count, and they all passed. If none had counted, the [verdict would have been inconclusive](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/lesson_probes.py#L313-L324).

I took the skipped question and asked it directly, outside the gate. The bad candidate failed. As a control I put the original A back into the candidate, leaving out A′. That version passed the direct check. Against the two-paragraph baseline, the gate gave both candidates the same 70-call pass.

That control is the reason I would keep the missing answer visible in a report. Looking only at the two verdicts, I cannot tell a successful deduplication from an instruction that now says the opposite.

## Why the anchor fix can’t settle this

[My writeback proposal in #354](https://github.com/NousResearch/hermes-agent-self-evolution/pull/354) checks whether each anchor can still identify one paragraph in a winning candidate. With the original full-sentence anchor, deleting both versions makes that check useful. It catches a problem that would break the next run.

The short anchor makes the difference easy to see. “Gate the commit” still locates the rewritten sentence perfectly. Every anchor resolves. I can repeat the experiment tomorrow and skip exactly the same question again.

A stable address buys me the ability to find the rule. I still have to ask what it says.

## What I would change, and what I would leave alone

The [documented policy](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/docs/probes.md#L53-L70) makes sense to me. If deleting a paragraph changes nothing, I have weak grounds for crediting that paragraph. A probe can also pass because its expectation is too easy or the model already knows the answer. I would keep the `dead` classification.

I would like a separate observation about the candidate.

![The proposed diagnostic keeps attribution separate from testing whether the candidate still passes the baseline question.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-redundancy-questions-760x430.svg)

*Figure 3. A proposal for a baseline and deletion that both pass consistently. The right branch would add candidate evidence without assigning the loss to a specific paragraph.*

I would start with an opt-in diagnostic. When the original and the deletion both pass consistently, ask the changed candidate the same question within the declared call budget. Report the samples separately. A consistent failure would be worth reviewing. Mixed answers would leave me uncertain. If no sample was taken, say so.

In this replay that would cost two extra responder calls. With many redundant probes the cost grows, and a weak substring check can generate noisy warnings. I would want evidence from real model runs before letting those warnings block an update. I would also keep the existing handling of broken and unstable baselines outside this experiment.

## Replay it

I saved [the standalone replay with assertions](https://github.com/teavamc/engineering-notes/blob/9da96e3c5833dc536ea9c4bd7fdb4febda999753/experiments/hermes/replay_redundant_lessons.py). From a checkout of Hermes Agent Self-Evolution at `56bd77e` with its test dependencies installed, run the downloaded script with the checkout on the Python path.

```sh
PYTHONPATH=. python /path/to/replay_redundant_lessons.py
```

The first sixteen rows cover both pairs of rules, both layouts and all four combinations. The remaining twelve runs vary the anchor, the separator and the candidate. They check the sample records, the call count, the final verdict and the direct answer. The script writes the probe file in a temporary directory.

I started out trying to find a lesson that got too much credit. I ended up finding a question that nobody asked.

**I can live with an agent being unsure which sentence taught it something. I want to know when it stops checking whether it can still do it.**
