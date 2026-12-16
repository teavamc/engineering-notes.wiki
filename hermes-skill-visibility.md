# Hermes changed the skill. Who tells the next turn?

I went looking for recursive self-improvement in Hermes Agent and ended up staring at two single quotes.

```text
AssertionError: assert 'Diagnose deployment rollbacks.' in ''
```

The empty string on the right is the entire update my test got back for the next turn.

I had given a skill called `terraform-ops` a small career change. Its old description was “Plan infra.” Its new one was “Diagnose deployment rollbacks.” I picked two jobs far enough apart that I could tell, at a glance, which version I was looking at. You are welcome to have opinions about my infrastructure team.

The save worked. I opened the file. There was the new description. I asked Hermes to build the list of available skills from scratch. There it was again.

Now imagine asking the same long-running conversation for help with a rollback. What reason have I just given the model to open that skill?

![The file and a freshly built index say Diagnose deployment rollbacks. The cached prompt says Plan infra. The next turn gets an empty update.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-skill-copies-760x436.svg)

*Figure 1. Four places I looked for the same sentence. The bottom row is the one I would have missed by starting a fresh chat.*

There is a particularly annoying way to demo this bug. Edit the skill, start a new conversation to get a clean test, show everyone the updated description, declare victory. The cleaner I make the demo, the better the software works.

## I wanted to see an agent teach itself something

In [What earns an agent another turn?](https://github.com/teavamc/engineering-notes/wiki/agent-loop-evidence), I was interested in the decision to keep going. This time I wanted to know what the agent could take with it. If it spends twenty minutes getting something wrong, finally figures it out and writes down the trick, what exactly gets cheaper on Tuesday?

I came to Hermes with the big version of that question in my head. RSI. Recursive self-improvement. Somewhere in there, perhaps a graph, an evaluator and a clever mechanism for deciding which lessons deserve another generation.

There actually [is a graph](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/learning_graph.py). It can draw connections between skills using explicit relationships and overlapping vocabulary. Lovely thing to discover when you are already predisposed to finding a graph. I had to put it down. I could trace how the desktop draws those edges. I couldn't trace an edge from there to the decision to load `terraform-ops`.

I found a much smaller loop I could follow all the way around. Hermes can review a conversation, change a reusable procedure and offer that procedure to a later turn. The thing being edited here is a text file. The model weights stay put. Whether the procedure improves, and whether Hermes gets better at *improving procedures*, are two more questions. I wanted to earn the first one before getting ambitious about the second.

![A conversation retains a prompt while a background review can edit the skill store. The next turn compares the two.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-skill-fork-760x490.svg)

*Figure 2. Follow the left branch and the old description is exactly where I left it. Follow the right branch and I can find the new one. They meet again at the bottom.*

The bit I liked best in the [review instructions](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/background_review.py#L545-L571) was the order of operations. Try to patch the skill you just used. Look for a broader skill that could own the lesson, perhaps as a reference. Creating another skill comes further down the list.

Think about the alternative after a month of debugging deployments. I could have “rollback”, “rollback again”, “rollback with Helm” and, inevitably, “rollback-final-v2”. Good luck to the next model choosing between those.

That preference for editing an existing skill made the empty string much more interesting. **The review can do exactly what the instructions encourage and take the one path the notification check misses.**

## Quick quiz. How long is ten turns?

I thought I'd be able to answer this in one sentence. Then I found [a four-turn test](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/tests/agent/test_review_signals.py#L103-L136) in Hermes.

Set the memory and skill review intervals to two. Give the agent one ordinary question. On the second question let it call a harmless tool, call it again, then answer. Finish with two ordinary questions.

Pause on the second answer. What are the two counters?

![Across four turns the skill counter reads 1, 4, 1, 2 and the memory counter reads 1, 0, 1, 0. Both are due on turns two and four.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-skill-clocks-760x457.svg)

*Figure 3. Values observed at the output hook. If you guessed two and two, we should probably pair on the next one.*

The [memory counter](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/turn_context.py#L874-L884) advances on eligible user turns. By the time the hook looks, it has already reset to zero on turn two. The [skill counter](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/turn_iteration_prep.py#L165-L167) advances on eligible iterations of the inner loop, including the iteration that delivers the answer. One from the first question, three from the second. Four. Its reset comes later.

Both reviews happen to be due on the same two turns in this fixture. I love that detail. A dashboard with just two little “review due” lights could make these clocks look identical. Give one user a chatty Q&A session and another a stubborn build that takes several tool calls per question. The same [default interval of ten](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/agent_init.py#L1117-L1193) buys them different amounts of conversation.

Even then, due is only a signal. The [turn finalizer](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/turn_finalizer.py#L636-L661) checks for a final response, interruption and reasons to skip review. A [background fork](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/background_review.py#L1108-L1116) can work from a snapshot with a limited set of tools and a budget of 16 iterations. Both automatic review intervals are zeroed in the fork.

So, yes, I went looking for recursion and found the lines that stop the reviewer from automatically scheduling a review of its own review. Fair enough.

The fork gets to decide whether there is anything worth keeping. For my experiment I took that decision away. I wrote the edit directly. I wanted the exact same lesson, perfectly saved, every single time.

## The bug fits inside a pair of parentheses

The model gets a short directory of skills in its system prompt. Think of the description as the line on a restaurant menu. The full procedure lives behind `skill_view`. The kitchen can have the new recipe ready while I'm still at the table wondering why anyone would order “Plan infra.”

Hermes keeps the original prompt prefix stable and can send a small correction alongside a later user message. I like that design. A one-line edit to a skill doesn't have to disturb a long, reusable prefix.

Here is the comparison on the [revision I tested](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/skills_index_delta.py#L102-L139).

```python
if (set(stored) | told_added) - told_removed == set(current):
```

Try it in a Python shell.

```python
old = {"terraform-ops": "Plan infra."}
new = {"terraform-ops": "Diagnose deployment rollbacks."}

set(old) == set(new)  # True
old == new            # False
```

![The original comparison keeps only terraform-ops on both sides. Comparing the visible rows preserves the two different descriptions.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-skill-compare-760x447.svg)

*Figure 4. I threw away the only part of the dictionary that could have answered my question.*

Adding a skill changes the keys. Deleting a skill changes the keys. Those are two very reasonable green tests to have. I could edit every description in the directory and still pass the equality check.

My [patch in Hermes #170848](https://github.com/NousResearch/hermes-agent/pull/170848/files) compares the rows the model can actually see. That last qualification took more thought than the Python.

Suppose I add a useful troubleshooting step halfway through the procedure. Should the next user message carry a correction to the menu? What would it say? The exact same thing the menu already says. Same problem if I rewrite the tail of a long description and the index clips it before the first changed character.

This gave me two cases where I actively wanted those two single quotes back.

## Six edits, two ways to remember

I ran each edit twice. On the first pass I kept the same lightweight agent object between turns. On the second I threw the object away between calls and let a replacement recover what had been announced from the conversation history. Same original prompt in both cases. Rebuilding that prompt would have made this a very short investigation.

![Twelve checks per revision. Edits to a skill in the prompt and to a skill introduced later fail in both modes on the base. All twelve pass with the patch.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-skill-checks-760x498.svg)

*Figure 5. Each pair is one edit tried with and without the original Python object. A dot means the observed behavior matched the expectation, including the times I expected silence.*

Eight of twelve passed on the base. Twelve of twelve passed on the patch. The four misses form a neat little rectangle. I could lose the update with a perfectly healthy in-memory agent. I could also lose it after reconstructing the agent. And it made no difference whether the skill had been there since the start or had arrived in a later note.

That last case changed the shape of the fix. Comparing the current rows to the original prompt alone would leave a newly added skill looking new forever.

To reproduce the chart, copy [this experiment](https://github.com/teavamc/engineering-notes/blob/0eccf0ff60e2bee3f710d97a0259c502b0a1bf9d/experiments/hermes/test_skill_visibility.py) into `tests/agent/` in a prepared Hermes checkout. I ran it at [f62d4c15](https://github.com/NousResearch/hermes-agent/commit/f62d4c15b75469fa7724beeb0172493f7a120845) and [53d2c727](https://github.com/teavamc/hermes-agent/commit/53d2c727200cfbe561b109d1a59378f7be215fdf).

```sh
scripts/run_tests.sh tests/agent/test_skill_visibility.py
```

The experiment borrows Hermes' own turn helper. It consumes the staged note and records it in a simulated transcript. Each case also takes one more turn to check for an unwanted repeat. There is no live gateway or model in those twelve checks.

## My favorite edit is undo

Here is the one I would take to a design review. Start with “Plan infra.” Change it to “Diagnose deployment rollbacks.” Tell the model. Now change it back.

The current file agrees with the original prompt down to the last byte of the description. Do I owe the model a message?

![The first edit sends a note, reconstruction stays quiet, undo sends a correction, and another unchanged turn stays quiet.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/hermes-skill-replay-760x514.svg)

*Figure 6. Undo needs one message of its own. The earlier correction is still in the conversation.*

Yes. I told it to believe something else.

There are two comparisons in [the proposed implementation](https://github.com/teavamc/hermes-agent/blob/53d2c727200cfbe561b109d1a59378f7be215fdf/agent/skills_index_delta.py). I find them easier to remember as two questions.

**Do I need to speak?** Start with the original directory, apply the newest correction and remove the entries it withdrew. Compare that view with today's directory. If they agree, stay quiet.

**If I speak, what do I say?** Describe everything that differs from the original directory. When nothing differs anymore, explicitly say that the original directory is accurate again.

Why pay to repeat anything? Say I edit the Terraform skill on Monday and the Docker skill on Tuesday. On Wednesday a replacement agent reads only the newest correction. If Tuesday's note mentions only Docker, Monday disappears from the reconstructed view. Sending both rows on Tuesday buys a useful property. I can recover from the prompt and one note. The cost is that a long-lived session with lots of edits can carry some rows more than once.

That is also why I cared about reading older additions-only notes. A conversation can live across a software upgrade. I'd hate to explain to a user that the agent learned something on Monday and forgot it because I shipped a parser on Tuesday.

## What I still owe Tuesday

I can now point to a place in the [next turn's context assembly](https://github.com/NousResearch/hermes-agent/blob/f62d4c15b75469fa7724beeb0172493f7a120845/agent/turn_context.py#L1038-L1065) where the new words can reach the model. I haven't measured a prompt-cache hit, a better choice of tool or a single minute saved on a real rollback.

Here's the experiment I want next. Keep the request, model, tool budget and starting workspace fixed. Give one run the old menu, another the corrected menu, and a third an equally conspicuous edit to an unrelated skill. Keep the actual procedures identical. Repeat the runs and record which skill gets opened first, whether the agent finds the relevant step and whether an independent check of the final workspace passes.

I'd be especially interested in a result where the right skill gets opened more often and the work gets no better. That would send me straight to the procedure. If the unrelated edit works just as well, I'd want to know how much credit belongs to the mere interruption of a fresh note.

This is what I meant by **以战养战** in the last note. I went into an open source project hoping to learn how to build a self-improving agent. I came back with a test I can put into a product of my own tomorrow.

Leave the conversation open. Teach the agent something. Ask the next question **in that same conversation**.

I used to think the most interesting artifact of a learning loop would be the lesson it wrote. Now I want to see the first decision that lesson changed.

[Contribution report · Hermes Agent #170848](https://teavamc.github.io/contributions/hermes-agent-pr-170848/)
