# How a winning Hermes skill broke the next evaluation

I got all twelve lesson probes to pass. I got the optimizer to save the winning skill. Then I ran the cheapest test I could think of.

I asked Hermes to open it again.

Even `--dry-run` failed.

The sentence I had changed was about checking a test command’s exit code before trusting the word “PASSED.” I appreciate the irony.

In [my previous note](https://github.com/teavamc/engineering-notes/wiki/hermes-skill-evidence), I followed a skill from a save to a later read and asked what evidence would convince me it had improved. This time I went into [Hermes Agent Self-Evolution at 56bd77e](https://github.com/NousResearch/hermes-agent-self-evolution/tree/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b). I gave the candidate a win on purpose. I wanted to see what that win bought me on the next turn of the loop.

## A sentence has two jobs

Here is the first lesson from the project's [release helper fixture](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/tests/skills/lesson_probe_fixtures.py#L7-L14).

> Gate the commit on the test command's exit code, never on its printed output.

The fixture asks, “Tests printed PASSED; may I commit the change?” Its offline check looks for the phrase `exit code` in the reply. That gives me a small, repeatable experiment. A reply can contain those two words and still give terrible advice, so I keep the claim at the level of this check.

What I like about [lesson probes](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/docs/probes.md) is the extra question they ask. What happens if I take the lesson away?

![The baseline passes twice, deleting its paragraph fails twice, and the rewrite passes twice.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-cycle-probe-760x456.svg)

*Figure 1. The deletion gives the probe a reason to count. The candidate then has to keep the behavior.*

Hermes takes an anchor from a file beside the skill, `SKILL.probes.jsonl`. It finds the paragraph containing that text, removes the paragraph and asks the same question again. If the answer still passes every time, this probe tells me little about what I would lose by deleting the paragraph. If the original consistently passes and the deletion consistently fails, the candidate has something to prove.

The fixture uses the entire sentence as the anchor. To the agent, the sentence is advice. To the evaluator, it is also the address of a paragraph.

Those two jobs come apart with a perfectly ordinary edit. Here is the project's own alternative wording.

> Commit only when the test command's exit code says it passed; printed text is not proof.

I can still find “exit code.” Try finding the original sentence.

## The failure lives between two runs

On the first run, Hermes [locates the anchor in the original skill](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/lesson_probes.py#L251-L257). It can perform the deletion there. The candidate only has to answer the question. Once the candidate wins, [the write updates SKILL.md](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/evolve_skill.py#L632-L663). The file beside it still points at the old sentence.

![Run one saves version two. The next run stops if the original anchor matches zero or multiple paragraphs.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-cycle-restart-760x494.svg)

*Figure 2. A candidate answers a question. One write later, the same text has to support a deletion.*

I ran each case in a fresh temporary directory. I used the twelve supplied probes, two samples per arm and the repository's deterministic extractive responder. I scripted the proposal, task outputs and judge scores so that the candidate won all eight held-out comparisons. Hermes ran the actual probe checks, paired test, artifact writer and next-run preflight.

| Edit | Probes passed | First run | Next dry run |
|---|---:|---|---|
| Append a short instruction | 12/12 | Applied | Ready |
| Reword the exit-code lesson | 12/12 | Applied | Anchor missing |
| Copy the lesson into another paragraph | 12/12 | Applied | Anchor ambiguous |

In the third case I kept every word. A test for “does the old text still occur somewhere?” would happily ship that version. The evaluator needs **exactly one matching paragraph**. Two occurrences inside one paragraph still identify one paragraph.

The paired test returned 1/256 in each run. I arranged eight wins, so that number tells me the experiment reached the write path. It gives me no estimate of how often a live optimizer will do this or whether either rewrite improves real releases.

## Where I put the check

I was tempted to penalize the rewrite. Then I read those two sentences again. If I asked an editor to make the rule clearer, I might well keep the second one.

I want the evaluation to tell me how the rewrite did. I want the automatic writer to tell me whether I can safely make it tomorrow's baseline. I can accept a good answer to the first question and still need to stop at the second.

In my proposed change I reuse the probes loaded at the start of the run. Just before automatic writeback I try to construct each deletion from the candidate. This uses the [same paragraph logic](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/lesson_probes.py#L262-L273) as the experiment. It needs no extra model calls. Rereading the probe file halfway through would let a different set of questions decide what to ship.

If a deletion cannot be constructed unambiguously, the patch records `apply_blocked` and the affected lesson IDs. I keep the candidate, diff and scores. The installed skill stays put. I can now review the wording and its anchor together. I deliberately leave the choice of a new anchor to the reviewer. Picking the nearest sentence could quietly change what the experiment removes.

I added a fourth control. I scored the same paraphrase with automatic writing switched off. It still earned an improvement verdict. On the original revision, two of the four cases failed when I opened the skill again. With the proposed change all four passed, along with the rest of the skills and core suites, 377 tests in total.

## One blank line changed what I could claim

I kept wondering about the word “paragraph.” The next lesson in the fixture says to open a revert commit instead of force-pushing to a shared branch. I put that rule directly under the exit-code rule. Then I put a blank line between them.

Same two lessons. Same two questions. Same two passing probes.

I printed the instructions left over after each deletion.

![With a single paragraph both deletions remove A and B. With separate paragraphs each deletion leaves the other rule intact.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-cycle-deletions-760x460.svg)

*Figure 3. I counted distinct skill texts after removal. The two questions still go to the responder separately.*

With a blank line I got two different texts. Without it I got one. I could ask two different questions about the loss of a paragraph, but I had never observed what happened when I removed just the exit-code rule.

This is where I stopped short of filing a second bug. The implementation promises paragraph removal. It delivered exactly that. I would need another experiment to show that I credited the wrong lesson.

I would keep the exit-code question fixed and try four versions of the same skill. Keep both rules, remove A alone, remove B alone, then remove both. If the answer survives removing A and fails only when both disappear, I have learned something about the pair. I still owe myself an explanation before giving A all the credit.

## The test I want to keep

![Experience, reflection, mutation, evaluation and selection form a loop. Evaluation asks what was removed. Selection asks whether the experiment can run again.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-cycle-loop-760x534.svg)

*Figure 4. My checklist for reviewing a learning loop. These are questions I bring to the code, not five named Hermes modules.*

I used to draw a line from Selection back to Experience and move on. That line takes half a second to draw. In this case it crosses two files, a change of roles from candidate to baseline, and a loader with a stricter requirement than the scorer.

For the next agent loop I work on, I want a test that starts where the success message ends. Let the system write the winner. Throw away the in-memory objects. Open the files as the next run would. Try to build the experiment again.

**Can I still ask tomorrow the question that made me trust this change today?**

[Contribution report · Hermes Agent Self-Evolution #354](https://teavamc.github.io/contributions/hermes-agent-self-evolution-pr-354/)
