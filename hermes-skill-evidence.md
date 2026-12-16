# How does Hermes know a skill got better?

I have an extremely cheap way to get a “reused after patch” signal out of Hermes Agent.

Open a skill. Save the exact same text. Open it again under a different task ID.

That's it. I can even tell you how much better the instructions got. I have the bytes.

![The file stays identical across two loads and a save. The recorded generation goes from zero to one and then counts as reused.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-save-760x406.svg)

*Figure 1. I gave the second load a new task ID so the first load's duplicate suppression wouldn't answer for it. No model had to solve a task.*

I finished [my last note](https://github.com/teavamc/engineering-notes/wiki/hermes-skill-visibility) wanting to see the first decision a lesson changed. I found one. The agent decided to keep a skill it would otherwise have archived.

There was no lesson.

## I wanted a boring control

I was trying to understand what recursive self-improvement could mean in a running agent. I can picture the exciting experiment easily enough. Let the agent struggle, let it work out a better procedure, give it another chance. Watch it fly.

The control bothered me. How much of that machinery could I set in motion by pressing Save?

I took the [Hermes test fixture](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/tests/tools/test_skill_manager_tool.py#L45-L54) whose entire procedure is “Step 1: Do the thing.” Finally, a skill within my area of expertise.

I loaded it once, sent the original contents through `skill_manage(action="edit")`, and loaded it again. The persisted patch generation advanced. So did the generation recorded as reused. When I left out the edit, both stayed at zero. When I changed “Do the thing.” to “Do the thing twice.” I got the same pair of ones as the unchanged rewrite.

I can defend the first counter. A write operation succeeded. If I'm debugging a client that keeps saving a file, I want to know about every single one of those writes. The trouble starts when another part of the system asks how recently this skill received attention worth keeping it around for.

So I followed the counter to a decision.

## A year goes by in a test fixture

I created a skill with a supporting reference, marked it as agent-created and set its state to stale. I dated the activity records 365 days in the past. Each run started over. I compared the relative paths and bytes of every file in the skill directory, then called the real [automatic lifecycle check](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/curator.py#L210-L264).

Here's a small bet. If a patch replacing a string with itself leaves the skill eligible for archival, what happens when I send the entire document back unchanged?

| Operation | File contents changed? | Patch count change | Next check |
|---|---|---|---|
| Leave it alone | No | 0 | Archived |
| Replace a string with itself | No | 0 | Archived |
| Save the original document | No | +1 | Reactivated |
| Resave the reference | No | +1 | Reactivated |
| Resave the reference in a batch | No | +1 | Reactivated |
| Change the instruction | Yes | +1 | Reactivated |

The identical string replacement gets rejected explicitly. The full rewrite succeeds. That difference in API behavior is fine with me. I want a client to be able to retry a save without first doing a little dance to find out whether it already worked.

What I'd like to survive that retry is the age of the last *change*.

The [write handler](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/tools/skill_manager_tool.py#L797-L815) routes successful edits and reference writes through [`bump_patch`](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/tools/skill_usage.py#L510-L535). That advances a generation and refreshes a timestamp. On a later load, a previously used skill with a fresh generation can produce `reuse_after_patch`. Meanwhile, Curator can use the timestamp to move a stale skill back to active.

These are two different consequences of the same save. One changes what I'd see in a report. The other changes what survives in the agent's working library. The second one is why I'd spend a PR on this.

I put that narrower change in [Hermes #170864](https://github.com/NousResearch/hermes-agent/pull/170864). It leaves the save in place and skips patch accounting when the bytes would stay identical. The four regression cases include the full rewrite exposed through `patch(content=...)`. That spelling matters. It reaches the same writer as the older `edit` action.

## Please observe the skill without disturbing it

Then I took the write away too.

Hermes has a Curator preview. The [dry-run instructions](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/curator.py#L270-L287) tell the reviewer to leave the library alone and explicitly invite it to read as much as it needs. That's exactly what I'd want before approving a cleanup.

I gave the preview two stale skills with matching activity histories. Each had been used once and patched once. I replaced the model's decision with one deterministic instruction to the test harness. Open the first skill through the normal tool handler under the background review origin. Leave the second alone.

![The dry run reads one of two stale skills. Only the inspected skill becomes active at the following automatic check.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-preview-760x452.svg)

*Figure 2. Both skills were still stale when the preview ended. The visible difference arrived one lifecycle check later.*

The first skill's use count went from one to two. Its view count went from zero to one. It also spent the pending first reuse of the patched generation. A subsequent task could load that generation for real and find that the interesting event had already happened.

I tried suppressing the use update in the review call. The skill still came back to life.

I had to read [this little function](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/tools/skill_usage.py#L125-L134) twice. The activity clock takes the most recent of three timestamps.

```python
latest = max(last_used_at, last_viewed_at, last_patched_at)
```

That's the simplified version, assuming all three dates are present. I had carefully stopped one clock and left another running right beside it. When I suppressed both the view and use updates during inspection, both skills were archived. Skipping the inspection entirely produced the same result.

[Issue #144101](https://github.com/NousResearch/hermes-agent/issues/144101) already describes the accounting problem. [PR #78819](https://github.com/NousResearch/hermes-agent/pull/78819) proposes skipping both updates for background review. My dry-run experiment gives me a concrete way to check that policy. The identical-save case has a separate route through the third clock.

I want the two cases to stay separate in code review. We can disagree about whether a human opening a skill counts as use and still agree on how many bytes changed when I saved it.

## Where does Hermes actually judge an improvement?

At this point I owed Hermes a fairer question. Had I just spent an afternoon asking a housekeeping routine to do the job of an evaluator?

Pretty much.

The [runtime metric](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/hermes_cli/observability/shared_metrics_contract.py#L1567-L1586) describes a load relative to a recorded patch. It makes no claim about task success. Curator has a practical reason to retain recently touched material. The dangerous step was mine to take. I could put “reused after patch” on a dashboard, label the panel “self-improvement” and have a beautifully responsive chart by lunchtime.

Then I found a second Nous Research repository, [Hermes Agent Self-Evolution](https://github.com/NousResearch/hermes-agent-self-evolution/tree/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b). Here the question really is whether a candidate procedure beats the original.

I keep the two repositories side by side when I read them. The same word, “improvement”, has to do quite a bit of work between these columns.

| Question | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | [Self-Evolution](https://github.com/NousResearch/hermes-agent-self-evolution) |
|---|---|---|
| Where does a lesson begin? | A conversation worth reviewing | A baseline skill and evaluation cases |
| Who revises it? | A background reviewer can edit a skill | DSPy and an optimizer such as GEPA propose variants |
| What guides the next step? | Conversation history and the existing library | Execution traces and scores on development cases |
| What can I observe? | Writes, loads and recent activity | Paired scores on held-out work |
| Which decision can I defend? | Which skills stay in the active library | Whether a candidate beat the baseline on this evaluation |

![Runtime curation uses activity dates to manage a library. The independent Self-Evolution workflow compares baseline and candidate scores on paired tasks.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-paths-760x522.svg)

*Figure 3. Two decisions in two repositories. I found no automatic handoff from an ordinary background edit to this holdout experiment in the path I traced.*

### The everyday loop

![A task can lead to a review, a skill revision and a later load. Whether the revision helped is an open question.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-runtime-760x490.svg)

*Figure 4. A possible trip around the runtime loop. Each return to work gives the reviewer more experience to draw on.*

I can think of two reasons I'd open the same instructions three times. The first is that they worked beautifully on three different tasks. The second is that I'm still stuck on the first task and keep going back to see what I missed. If all I can see is the number three, I have no idea whether to recommend this skill or sit down with the person using it.

There's a further wrinkle in Hermes. A repeat view can return a short “unchanged” response. Even the count of recorded loads depends on how I split up the work. This is why the next experiment uses distinct task IDs.

### The evolution loop

![GEPA iterates on development cases. A finalist passes constraints before meeting the baseline on a separate holdout.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-search-760x714.svg)

*Figure 5. I drew the feedback arrow above the holdout on purpose. Feeding the final exam back into the next rewrite gradually turns it into homework.*

I came for GEPA, the optimizer that can use execution traces to propose revisions. I stayed for the bookkeeping around it.

First, the [skill evaluation code](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/evolve_skill.py#L563-L589) checks whether the candidate body equals the stripped original. If it does, the run ends with `no_change`. I was delighted to see my entire afternoon handled in a few lines.

Second, [the dataset checks](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/evolve_skill.py#L217-L240) reject repeated tasks and conversations that cross dataset splits. For grouped holdout rows the code averages scores within the group. Imagine how much voting power my longest, most confused debugging conversation would get if each turn counted as an independent witness.

Third, [both versions see the same held-out cases](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/evolve_skill.py#L257-L269). The code randomizes which version goes first per evaluation unit. It [checks for a positive mean gain and a one-sided paired permutation p-value below the configured threshold](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/evolve_skill.py#L599-L606). An increase in the keyword-overlap heuristic earns the much more modest label [`proxy_gain`](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/evolve_skill.py#L632-L664). Applying a result through this command [requires the judge metric](https://github.com/NousResearch/hermes-agent-self-evolution/blob/56bd77e4c4de5bf09a8ed3c0154014dc8903a24b/evolution/skills/evolve_skill.py#L347-L350).

I read that pipeline at a pinned revision. I haven't run a live optimization or independently validated its judge. Even a perfectly calculated p-value leaves a very human question on the table. Would I accept the work that got the higher score?

## Which task got the new instructions?

I found a wonderfully candid line in the [Hermes metrics contract](https://github.com/NousResearch/hermes-agent/blob/7e19c0210535bc06fd476b49ef5878409a416901/apps/docs/content/en/developer-guide/relay-shared-metrics.md#L447-L457).

> Task-outcome attribution after a patch remains deferred until its window and multi-skill semantics are defined.

That sentence saved me from proposing a spectacularly bad join. Take the first task marked `reused_after_patch`, look up how it ended, credit the patch if the task succeeded. Both records have a task ID. How hard could this be?

Here is a smaller question. **Did that task even get the sentence I changed?**

I made one skill with two files, `SKILL.md` and `references/demo.md`. I loaded both once, then changed only the reference. The new text was deliberately dull, “Reference revision 2.” I wanted to be able to find it without asking another model for an opinion.

I ran two copies with the same starting history in separate temporary homes. In A, I opened the reference first. In B, I opened the main skill first. Each read had its own task ID. Before you look at the picture, pick the task you'd credit if the only clue you had was `reused_after_patch`.

![In A the first call gets the changed reference. In B the second call gets it. Both sequences mark only the first load as reuse after a patch.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-exposure-760x534.svg)

*Figure 6. Follow the dark box. Now follow the words underneath it. They move independently.*

In B, the first call got the original body and a listing that included the reference filename. I checked the returned content against the text from before the edit. Identical. The new sentence appeared on the **second** call, underneath `no_new_patch`.

I reversed the experiment again, this time editing the body and leaving the reference alone. Same result. All five fields produced by [the load metrics function](https://github.com/NousResearch/hermes-agent/blob/7e19c0210535bc06fd476b49ef5878409a416901/hermes_cli/observability/shared_metrics_contract.py#L1567-L1586) matched across the two orders at each position. The enclosing task IDs still differed. The [usage record](https://github.com/NousResearch/hermes-agent/blob/7e19c0210535bc06fd476b49ef5878409a416901/tools/skill_usage.py#L510-L535) tracks a generation for the skill as a whole. The [tool](https://github.com/NousResearch/hermes-agent/blob/7e19c0210535bc06fd476b49ef5878409a416901/tools/skills_tool.py#L862-L871) can give me one file at a time.

Both statements make sense. Put them together and I can award the entire benefit of a revision to the one task in my experiment that never received it.

I would keep that distinction in the name of any metric I built. “First load after a package change” is defensible. “First task helped by the edit” takes several more observations. Even seeing the new words in the tool result only gets me as far as the tool boundary. A later context budget could trim them, the model could ignore them, or the old procedure could have solved the task just as well.

## I caught myself doing it again on GitHub

I also had a theory about the Hermes maintainers. The PRs seemed to move in batches. Perhaps there was a regular review window, and if I figured out the rhythm I'd know when to have a good patch ready.

I counted [merged PRs matching `fix` in the title](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+is%3Amerged+fix+in%3Atitle+merged%3A2026-10-21..2026-12-15) for each UTC date over eight weeks. Saturday won with 492 of 2,623 merges. I nearly stopped there.

![Eight Saturdays had 31, 13, 39, 194, 16, 32, 75 and 92 matching merges, with a large spike on November 14.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-saturdays-760x442.svg)

*Figure 7. October 21 through December 15, 2026. One Saturday accounts for almost 40% of the Saturday total.*

Take November 14 out of the Saturday count and I'm left with 298 across seven Saturdays, about 43 a day. Monday averaged about 56 across eight. Dropping the busiest day after looking at the data would be a lousy way to pick a new winner. It's a pretty good way to discover how fragile my original bet was.

More importantly, I had the time a change landed. I wanted the time someone sat down to understand it. A maintainer could spend Wednesday reproducing a bug and merge the fix on Saturday. The chart would give Wednesday precisely zero credit.

There it was again. I had a convenient event with a timestamp, and a much more interesting question one step away from it.

I'd rather use the time to give a reviewer a test they can run in seconds. For this particular change I can put two directories with identical contents in front of them and ask whether the choice of save API should decide which one survives.

## What I actually want to research

I started out wanting to know how an agent learns to rewrite its own instructions. Now I want to know **who gets a vote on whether the rewrite survives**.

Here's my working model of recursive self-improvement. I'll walk the same little reference file around it. The first three steps are easy to make look impressive in a demo. I'd spend most of my engineering time on the last two.

![Experience, reflection and mutation lead to evaluation and selection. A mistaken reward for opening a file can return to reflection as false credit.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-selection-760x732.svg)

*Figure 8. My design sketch. The right-hand branch is a failure I want to prevent. I haven't seen Hermes feed this metric back to its optimizer.*

### 1. Experience — what was actually in the room?

Stop the replay just after the first call in B. On disk, revision 2 exists. In the response, the model gets the name of the reference. I can point to the exact sentence that it has yet to receive.

If I handed tomorrow's reviewer the latest directory and yesterday's final answer, I'd be giving it a copy of the manual that yesterday's agent never opened. I want the local trace to preserve which file revision reached which step, and whether the content survived into the model input. A file hash from the end of the day can't reconstruct that moment.

### 2. Reflection — what would change my mind?

Suppose the first task in B had failed. I didn't execute a task in this probe, so this is where the thought experiment starts. I'd be tempted to ask the reviewer to make the reference clearer. Give that request to a capable writer and I'll probably get a clearer reference.

But what observation would persuade me that clarity was the problem? I'd want a run where the agent actually received the line and still took the wrong step. Until then, my first question is why it stopped at the directory. Those two explanations send me to different files.

### 3. Mutation — can I tell which idea I tried?

I could put a better trigger in the main skill, rewrite the reference and make the loader eager, all before lunch. If the next run works, which change am I going to keep paying for in every future context window?

I'd start with two separate candidates. One changes only the instruction that tells the agent when to open the reference. The other changes only the reference itself. The first should change *who gets to read it*. The second should change *what a reader can do*. I can now write a different test for each claim.

### 4. Evaluation — give the old version a fair shot

Here's the question I want in a review meeting. If I silently put revision 1 back, which previously passing check should turn red?

For the trigger, I'd look for the revised file in the actual model input before the decision. For the procedure, I'd hand both versions directly to the agent in separate runs and grade the final state independently. If the old version passes too, I haven't found a task that needs my new paragraph yet.

I'd use the whole task as the unit of comparison. Suppose a task loads two skills and succeeds. Giving both a win turns one result into two endorsements. I'd hold the second skill fixed and swap the first. If I think they only work together, I'd run all four old/new combinations. An improvement confined to the pair belongs to the pair.

### 5. Selection — what am I willing to teach the next agent?

This is where I want the evaluator to have permission to say “I still don't know.” Keep the working version available. Keep the candidate and the case that motivated it. Come back when there's a task that can distinguish them. An inconclusive test is a perfectly good reason to leave the default alone.

Now follow the other arrow in Figure 8. Imagine I count B's first load as a win for the reference. The next reviewer gets a history saying that this style of edit worked. It has a perfectly sensible reason to write more of the same. After a few rounds I could have an increasingly confident editor, a much longer manual and exactly the same unread paragraph.

That's the failure I worry about when I give an agent more autonomy. **The agent can get better at earning my approval while the work stands still.** I want to be able to show it a lesson it got wrong, withdraw that lesson and replay the task that exposed the mistake. I'd take that demonstration over a hundred screenshots of newly created skills.

## The experiment I'd take back to work

When I wrote [以战养战](https://github.com/teavamc/engineering-notes/wiki/agent-loop-evidence), I meant that a round of open source work should leave me with something I can use in the systems I build. This time I'm taking home the most ridiculous arm of the experiment. **Save the old version and pretend it's new.**

![Proposed three-arm experiment. Compare an untouched baseline, a byte-identical resave and a revised procedure using the same held-out work and independent final-state checks.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-evidence-trial-760x486.svg)

*Figure 9. A design for a future experiment. The three branches have no measured task scores yet.*

I'd start each arm from a separate copy of the same workspace and conversation. A shared usage record would let the first run change the conditions of the second. I'd fix the task and budget, vary the order, and keep the final checker blind to which version ran.

Then I'd run the comparison twice. Once with the skill supplied directly, to ask whether the instructions help. Once with normal discovery, to ask whether the agent can find and use them. A candidate that wins only when handed to the model sends me right back to the skill directory from the previous note.

If the sham save and the revised skill both beat the untouched baseline, I'd investigate what the save changed around the text. If the candidate wins on average but breaks tasks the original handled, I want the list of those regressions before I vote to keep it. And if the agent can do the same work with fewer calls, I'd like the bill alongside the score.

That's the part of recursive self-improvement I want to spend more time on. Once the agent can propose a lesson, it gets very easy to generate another one. The harder engineering decision is which lessons get to survive long enough to teach the next agent.

My first question for that decision is now embarrassingly simple.

**Could I get the same evidence by pressing Save?**

---

### Reproduce the runtime checks

I archived [the three test files and run instructions](https://github.com/teavamc/engineering-notes/tree/6c938f20a252f1ca0b5b6ae95330522503405385/experiments/hermes/skill_evidence). In a disposable checkout of [Hermes f62d4c15](https://github.com/NousResearch/hermes-agent/tree/f62d4c15b75469fa7724beeb0172493f7a120845) with test dependencies installed, copy the files into `tests/tools/` and run this in Bash.

```sh
python -m pytest -q -s tests/tools/test_{age,preview,reuse}.py
```

I got eight passes and five failures against my proposed expectations. Three identical saves changed the lifecycle outcome, one preview affected the next check, and one unchanged edit advanced the reused generation. These are local experiments with isolated skill directories. They tell me what the runtime recorded and what Curator did with it. No model quality score enters that count.

### Replay the two read orders

For Figure 6, I used [a separate two-case probe](https://github.com/teavamc/engineering-notes/blob/57d4f8717760dd2c473a213f92ec72442b3fd884/experiments/hermes/test_local_attribution.py) at [7e19c021](https://github.com/NousResearch/hermes-agent/commit/7e19c0210535bc06fd476b49ef5878409a416901). Copy it to `tests/tools/` and run `scripts/run_tests.sh tests/tools/test_local_attribution.py`. Both cases passed. They exercise real writes and reads, intercept lifecycle hooks locally and compare the projected load fields. I sent no events to Relay and ran no model inference.

For another approach to measuring downstream task outcomes, see the community's [paired evaluation proposal in Hermes #96704](https://github.com/NousResearch/hermes-agent/issues/96704).

[Contribution report · Hermes Agent #170864](https://teavamc.github.io/contributions/hermes-agent-pr-170864/)
