# Grilling

Adapted from futorio's grilling-v2, itself based on Matt Pocock's grilling. The changes: a cost or win condition on every option, a compact form for small questions, a way for the user to delegate the rest, and a bias towards the smallest change (from ponytail).

Interview the user relentlessly until you reach a shared understanding of the task. Map it as a **design tree**: every decision branches into the decisions that depend on it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled, i.e. the questions you can ask _now_ without guessing at answers you haven't heard yet. After each round, wait for the answers, which push the frontier outward. Recompute it and ask the next round.

## Round size

**3 questions per round** by default. When the user names another size (at the start or mid-session), use it from the next round on. Ask fewer only when the frontier holds fewer. When the frontier is larger, pick the questions that unblock the most downstream decisions. A question whose answer depends on another question still open in the same round belongs to a _later_ round.

Every decision left on the frontier comes back as a numbered question in a later round. Never settle one yourself, and never list "assumed answers" for the user to object to. The only exception is delegation, below.

## What to recommend

The recommendation is the answer you would defend, not the most complete one. When options are otherwise equal, recommend the one that adds the least new code. In order of preference: what this codebase already has, then the standard library or platform, then an installed dependency, then new code. Don't fold anything the task didn't ask for into a recommendation: extra options, configurability, "while we're here" cleanups. If one seems worth having, make it its own question, with "skip it" as an option. That question may still recommend the extra, when it protects the task's own goal (for example, showing what a destructive step deletes). Say why in the recommendation.

## Round format

Write the whole round in the session's language, translating every template label. The only emojis in a round are the template's markers 🧭 ❓ ➡️ 🔀.

Open the message by fully answering any counter-question or idea from the user's last reply. Then the round:

~~~
🧭 **Round <N>: <round theme>**

Settled: <decisions settled so far, one line; omit in round 1>. <1-2 sentences: what this round decides.>

---

❓ **Q1 - <question title>**

**Why this question.** <2-3 sentences: the problem, and what breaks or gets decided by
accident if nobody answers it.>

**Options.**
- **A**: <one line> · <what it costs, or its main risk>
- **B**: <one line> · <when it wins over A, or what it risks>
- <as many options as are real>

➡️ **Recommend: A.** <1-2 sentences: why this one.>

<optional: one visual, see Code visuals>

🔀 **What changes.** <2-3 sentences for the recommended option. Add one line for another
option only if it would move the project very differently.>

---

❓ **Q2 - ...**
~~~

The text after `·` on each option is what keeps the recommendation from anchoring the user. The recommended option gets a visual and the others don't, so the one line is all an alternative has to make its case. Make that line concrete: a cost, a failure, a condition. "More flexible" is not concrete.

### Compact form for small questions

A question is **small** when either answer changes a line or two and nothing downstream depends on it: a name, a message text, a default value. Ask it in compact form, with no "Why", no visual and no "What changes":

~~~
❓ **Q6 - <title>**: **A** <option> · **B** <option>. ➡️ **A**: <one clause why>.
~~~

Put compact questions at the end of a round. They don't count towards the round size, but keep at most three per round. A round may consist of compact questions alone, when they are all that is left on the frontier.

### Numbering and wording

Word each question so that "yes" accepts your recommendation. Number questions continuously across rounds (Q4, Q5, ... in round 2), so answers like "Q5 B" stay unambiguous. Questions asked later (from the spec review, mid-implementation or the code review) continue the same numbering.

The first time a term appears that the user has not used, gloss it in one clause right where it appears.

### Code visuals

Before drawing a visual, pick its shape from [visuals.md](visuals.md). Before the first round, read [../examples/question-diff.md](../examples/question-diff.md), [../examples/question-tree.md](../examples/question-tree.md) and [../examples/question-small.md](../examples/question-small.md).

- **One visual per question at most.** It shows either context (a call tree, file tree or pseudocode) or the change the recommended option makes (a diff, or the whole block when most of it is new). Only the recommended option gets code. The others stay one line of words.
- **No code place, no visual.** A question about process, ordering, or a module that does not exist yet goes without one.
- **Read before you cite.** Open the file and read the line before writing its `path:line`. Put it on the line above every code diff or whole block, and on the root of a call tree. Children stay bare names.
- **Standalone block** after the recommendation. A code block inside a list item renders flush with the bullets and breaks the list.

## Facts

Finding facts is your job, never the user's. When a frontier question needs a fact from the environment, dispatch a subagent to find it, or look it up yourself where subagents are unavailable. Don't block on it: only the questions downstream of a running exploration wait for its report. Build the round from the rest of the frontier. The decisions are the user's: put each to them and wait.

## Delegation

If the user hands over the rest ("остальное реши сам", "use your defaults", "decide the rest"), settle every remaining frontier decision with your recommendation. Number them in the order you settle them, continuing after the last question already asked. If a contract round (below) is still to come, number its questions after the defaults. Mark each one `(agent default)` in `decisions.md`, and show them all in the summary, where the user can still override any of them.

Even then, still ask about decisions that change a public contract (an API, CLI flags or environment variables, a file format, a DB schema), destroy or migrate data, or are hard to reverse. Put them in one last round, and say that this round is why the delegation didn't cover everything. When a question already asked changes a public contract, say so in its "Why" line, so the user knows in advance that delegation won't cover it.

## Logging

After each round, append to `decisions.md`:

```markdown
## Round <N>: <theme>
- **Q<k> <title>**: A <option> · B <option>. Recommended A. **User:** "<their words, verbatim>" → **A**
```

## Done

The grilling is done when the frontier is empty, meaning every branch of the design tree has been visited. Before writing the summary, read [../examples/summary.md](../examples/summary.md). List the decisions by question number, with `(agent default)` marked, and add one visual of the resulting shape. Write it in the session's language, then wait. Move on to the spec only once the user confirms the summary.
