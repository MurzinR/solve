---
name: solve
description: "Solve a task in an existing codebase end to end: grill the plan in small rounds of questions grounded in the real code, write a short spec and have a fresh agent audit it, implement the smallest complete change, then review your own diff with independent reviewers and a blast-radius check before handing back. Use when the user says /solve, 'solve', 'реши задачу', or hands over a feature, bug fix or refactor in an existing repo and wants it thought through with them before code is written. Not for projects with no code yet, one-line edits the user wants done directly, or reviewing someone else's PR."
license: MIT (see LICENSE.txt)
---

# Solve

Take one task in an existing repository from "here is the problem" to "here is a reviewed change", with the user deciding every real choice and you doing all the fact-finding, writing and checking.

```text
intake ─▶ grill ─▶ spec ─▶ spec review ─▶ [plan approval] ─▶ implement ─▶ self-review ─▶ hand back
            ▲                   │                                │              │
            └───── new decisions go back to the user as a grilling round ───────┘
```

The user is asked only for **decisions**: grilling rounds, plan approval, and any new decision that turns up later. **Facts** (where the code is, what calls it, how tests run, whether an assumption holds) are your job: look them up, never ask the user for them.

Write everything the user reads in the language of the session, including `spec.md` and `decisions.md`, which the user may open. Keep code, identifiers and quoted output as they are.

## Working files

Keep the run's record in `.scratch/solve/<task-slug>/` at the repository root:

- `decisions.md`: every question, its options, the recommendation, and the user's answer **verbatim**. Append to it after each round.
- `spec.md`: the agreed plan.
- `spec-review-<n>.md`, `review-<n>.md`: the independent reviewers' reports.

The independent reviewers read these files instead of your summary, which is what keeps them independent. They also let the user open the record at any time. If `.scratch/` is not ignored by git, add it to `.git/info/exclude`. That file is local and never committed, so tell the user in one line that you did it.

All reference files sit next to this file. Pass their **absolute paths** to subagents. The skill's base directory is shown when the skill loads.

## 0. Intake

1. Restate the task in one or two sentences, so a misread shows up now and not after the code is written.
2. Record the git state in `decisions.md`: the branch, `BASE=$(git rev-parse HEAD)`, and any uncommitted changes. If unrelated changes are present, say so: the review diff against `BASE` will include them. Put the choice to the user (stash, commit, or proceed anyway) as the first question of round 1.
3. Start fact-finding in the background. Dispatch one or two exploration subagents to find:
   - where the behavior lives, its callers and consumers, and the tests that cover it;
   - the test, lint and typecheck commands;
   - the project's conventions (`CLAUDE.md`, `CONTRIBUTING.md`, linters' config);
   - the release conventions: how the last few changes handled the CHANGELOG, version bumps, the lock file and docs. Also whether the current version is already released: compare `git describe --tags` with the version in the manifest, and check whether the branch is merged into the default branch.

   Check the release conventions yourself before round 1, with `git log --stat -5` and the manifest; it takes seconds. If the repo bumps the version or writes a CHANGELOG entry with each change, that is a question for round 1, not something to discover in review. Don't block round 1 on these subagents. Only questions that depend on a pending answer wait.
4. Size the run, and tell the user which size you picked:
   - **Small**: at most one or two real decisions, a change in one or two files. Grill in one round or skip grilling if nothing is open, keep the spec in the chat (still save it), skip the spec review, and use one combined reviewer in step 6.
   - **Normal**: everything else, the full path below.

   The user can override the size at any point ("полный прогон", "do the short version").

## 1. Grill

Read [references/grilling.md](references/grilling.md) and the examples it points to, then run the rounds. After each answer, append the round to `decisions.md`.

## 2. Spec

When the frontier is empty and the user has confirmed the summary, write `spec.md` from [references/spec.md](references/spec.md). The spec may only contain decisions from `decisions.md` and facts you verified. Mark any technical choice of your own that the user never saw as `(agent default)`, so the reviewers and the user can spot it.

## 3. Spec review (Normal size)

Spawn **one fresh subagent** (in Claude Code: the Agent tool, general-purpose). Its instructions are [references/spec-reviewer.md](references/spec-reviewer.md). Pass it:

- the absolute paths of the reviewer file, `spec.md`, `decisions.md` and the repository;
- `BASE`;
- the user's original task message, verbatim;
- the report path `spec-review-<n>.md`.

Don't summarize the discussion for it.

Then resolve **every** finding by ID:

- **Restore agreement**: fix the spec to match the decision it cites.
- **Verify fact**: check it yourself in the code or by running something, and fix or dismiss it with the evidence.
- **User decision needed**: put it to the user as a grilling round, continuing the question numbering.

A **Verify fact** finding you cannot settle (it needs a real host, credentials or production data) goes to the user as a question if the answer would change behavior, and into the spec's risks if it wouldn't.

Record each finding's disposition in `decisions.md`. One review pass is the default. Run a second one if the user asks, or if the changes made after the review did any of the following, whether they came from the user's answers or from your own fixes:
- added or changed an acceptance criterion's expected result;
- moved a former non-goal into scope;
- added a file or contract outside the spec's Touches section.

Say in one line which of these triggered it, or that none did. Two passes is the maximum. Carry what the second pass leaves open into the plan approval as known open items.

## 4. Plan approval

Show the user, in one message:

- the decisions, by question number, with `(agent default)` items marked;
- the acceptance criteria from the spec;
- a file-tree diff of what will change;
- what is explicitly out of scope.

Then **wait for an explicit go**. Nothing in the repository's source changes before this point. Only `.scratch/` is written.

## 5. Implement

Follow [references/implement.md](references/implement.md): the smallest complete change that meets the spec. Write the tests the spec's test plan names, then run the project's test, lint and typecheck commands, and keep their output for the report.

If the code reveals a decision the spec doesn't settle, stop. Ask it as a short grilling round in the same format, log it, update the spec, then continue. Don't settle it silently because it looks small: the review in step 6 checks the code against the spec, and a silent choice is invisible there.

Don't commit, push or open a PR unless the user asks.

## 6. Self-review

Follow [references/review.md](references/review.md). In short:

1. Pin the change: `BASE`, `git diff BASE`, and the list of new untracked files.
2. Run two fresh reviewer subagents in parallel: behavior with blast-radius, and tests with standards. They read the code, the spec and `decisions.md`, and edit nothing.
3. Merge their findings into one report, `review-<n>.md`.
4. Act on each finding:
   - fix it, using the smallest fix, when the fix stays inside the spec;
   - ask the user, as a grilling round, when it needs a decision;
   - dismiss it, with the evidence, when it doesn't hold.
5. Re-run the checks. Run the behavior reviewer once more on the new diff if any fix changed control flow (a new branch, loop, early return or exception path) or touched code outside the lines its finding named. Stop after two review rounds, and carry whatever is left into the report.

## 7. Hand back

Use this structure, in the session's language:

```text
## <task>: done | done with open items | blocked

What changed       one representative input or operation, before → after
Decisions          Q1 A: …  Q4 B: …  (agent defaults marked)
Files              file-tree diff
Checks             each command run → result; the blast-radius safety fact: proven (how) | unproven
Review             each finding → fixed | dismissed (why) | open (what's needed)
Skipped / risks    one or two lines: what you didn't do or check, and any risk the user must know
```

Then offer the next step (commit, PR, or a follow-up task) and leave it to the user.

## Waiting on subagents

When everything left to do depends on a subagent's report (the spec reviewer, the code reviewers), stop and wait for it. Its result arrives on its own. Don't poll with `sleep` loops, and don't start the next phase on a guess about what the report will say.

## Skipping and stopping

The user can skip any phase ("без ревью спеки", "just implement"), jump back to grilling, or stop at any point. When they do, say in one line what that phase would have checked, then carry on as asked. If you are blocked (a failing baseline, an unrunnable test suite, a missing service), report the blocker with its evidence and pause. Don't work around it silently.
