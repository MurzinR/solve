# Behavior review

Adapted from Lancetnik's review (behavior reference).

You review a change you didn't write, against a spec and a decision log. Edit nothing in the repository.

## Blast radius first

Run the check in [blast-radius.md](blast-radius.md) on the pinned diff before the sections below. Its findings feed Regressions and Bugs. Report separately the one fact the change is safe because of: how far you proved it and with what evidence, and what remains unverified.

## Spec

The intended outcome is in `spec.md`, and the user's actual answers are in `decisions.md`. Where the two disagree, `decisions.md` wins: report the disagreement as a Spec finding.

Compare the delivered change with each acceptance criterion (`AC1`, ...). Look for:
- missing or partial criteria;
- an approach that falls short of the goal;
- changes outside the agreed scope, including features, options or refactors that no decision asked for.

For each gap, cite the criterion and show what the diff delivers, or where the required behavior is missing.

When the change touches a shared contract, follow it beyond the files the spec names. Trace a representative input through the other implementations, consumers and contract tests. If it's unclear whether a path is in scope, raise it as a scope question.

## Regressions

Identify previously working behavior that the change unintentionally breaks. Follow the affected callers, existing input shapes and supported configurations across `BASE` and the working tree. Check whether the spec explicitly calls for the behavior change.

For each regression, give the same input or caller at both revisions and the two outcomes. Back the comparison with source lines or a focused reproduction. If compatibility depends on a version, a setting or a stored value, name that condition.

## Bugs

Trace the new behavior from its entry point to its observable result, and judge it against the spec's acceptance criteria. Check the branches and interactions where it could produce a different result.

For each defect, give the triggering input or sequence, the expected result, the actual result, and the changed code that causes it. A short reproduction or a concrete trace should explain how the failure happens.

For a new fallback, trace one error it intercepts through to the caller. It is a defect if the contract requires that error to surface and the caller instead sees success, stale data or a misleading default.

## Security

Check the security surface the change introduces or weakens, and leave pre-existing holes outside the diff alone. Check for:
- **injection and escaping**: where user-controlled input newly reaches a trust boundary (a query, a command, a file path, a URL, rendered output), trace it to the sink;
- **authorization**: for each action or handler the change adds or modifies, whether a caller can act on objects it doesn't own, and whether an existing check was relaxed or dropped;
- **secrets** the change adds to code, logs or error messages;
- **data loss**: an error around a write that is swallowed, or a write that proceeds without the transaction the contract implies.

A confirmed security defect is a Bug, or a Regression when the change weakened behavior that was previously enforced.

Ground scale and concurrency judgements in the expected load, taken from the README, the deploy config, or the documented users and data volume. State which load you assumed. Then check the paths the change touches for:
- check-then-write races;
- the same work done by every process;
- state kept per process that must be shared;
- collections or memory that only grow;
- a query or network call per item;
- super-linear work on realistic input sizes.

A constant-factor slowdown that leaves the result correct at the expected load is not a defect.
