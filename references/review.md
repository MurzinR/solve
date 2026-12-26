# Self-review: coordinator

Adapted from Lancetnik's review, itself adapted from Matt Pocock's code-review.

You wrote the change, so you are the worst person to judge it. The reviewers get fresh contexts and the written record, never your account of what you meant.

## Pin the change

Record the review snapshot in `review-<n>.md`, so that every reviewer examines the same thing:
- the repository path and `BASE`;
- the diff command, `git diff BASE`, which covers the working tree;
- the new untracked files, from `git status --porcelain` (lines starting with `??`, excluding `.scratch/`).

If the diff is empty, stop: there is nothing to review.

## Delegate

Run **two subagents in parallel**, each with a fresh context and one assignment. In Claude Code, that is the Agent tool with the general-purpose type. Give both:

- the repository path, `BASE`, the diff command and the untracked file list;
- the absolute paths of `spec.md` and `decisions.md`;
- the absolute path of their assigned reference;
- the instruction: read and run code as needed, and edit nothing in the repository. Do any mutation check in a disposable copy: `cp -R` the repository into a fresh `mktemp -d` directory outside it, and delete that copy afterwards. Don't use `git worktree`, which writes to the repository's `.git`. An editable install (uv, pip `-e`, poetry) inside a copied virtualenv still imports the **original** sources. Re-sync the copy's environment, or put the copy's source dir first on `PYTHONPATH`, and confirm with `python -c "import <pkg>; print(<pkg>.__file__)"` that the copy is what runs. To undo a mutation, re-copy the file from the repository: `git checkout` in the copy resets it to `BASE`, not to the change under review.

| Report sections | Assigned reference |
| --- | --- |
| Spec, Regressions, Bugs (includes the blast-radius check) | [review-behavior.md](review-behavior.md) |
| Tests, Standards | [review-tests-standards.md](review-tests-standards.md) |

On the **Small** path, run a single reviewer with both references.

Ask each reviewer to return its findings grouped by its sections, with a `path:line` for each. For an omitted change, the reviewer cites the affected path alongside the requirement that makes it relevant. Observed results must be kept apart from inferences. For a concrete failure, the reviewer gives the trigger, the consequence and any evidence of how often it happens. For each section without findings, the reviewer states whether it completed the assessment or lacked the information to do so.

## Merge

Use the five section names as headings, in this order: **Spec, Regressions, Bugs, Tests, Standards**. Report each finding once:

- a concrete failure goes under Regressions if the behavior worked at `BASE`, and under Bugs if the faulty behavior is new;
- a distinct gap against the spec goes under Spec;
- test defects go under Tests.

Give each finding an ID (`R1`, `R2`, ...). Prefix findings that have a concrete failure scenario with `[Impact: High|Medium|Low|Unknown] [Likelihood: High|Medium|Low|Unknown]`:

- **Impact**: High for data loss, unauthorized access or an unavailable core function. Medium for a failed or incorrect operation that has a workaround. Low for a minor disruption. Weigh reach: a broken public contract counts for more than a private helper.
- **Likelihood**: High on a routine path. Medium when the trigger recurs under identifiable conditions. Low when it needs an unusual combination. Unknown when the evidence doesn't say.

Style issues, duplicated tests and scope notes get no ratings, only their evidence.

Before acting, compare your merged list with both reviewers' full responses, finding by finding, and restore any scenario you dropped. Add the blast-radius result, the one fact the change is safe because of, proven or unproven, to the top of the report.

## Act

Go through every finding by ID, and record its disposition in `review-<n>.md`:

- **Fix**: when the fix stays inside the spec. Apply [implement.md](implement.md): the smallest fix, with a test that would have caught it where one fits.
- **Ask**: when the fix needs a decision the spec doesn't make, or would change agreed behavior. Ask it as a grilling round (with continued numbering), and log the answer.
- **Dismiss**: when the finding doesn't hold. State the evidence that clears it.

If you mutation-check one of your own fixes, use the same disposable copy, never the working tree.

Re-run the project's checks after the fixes. Run the behavior reviewer once more on the new diff if any fix changed control flow (a new branch, loop, early return or exception path) or touched code outside the lines its finding named. Stop after two review rounds in total, and carry what is still open into the hand-back report as open items.
