# Implement: the smallest complete change

Adapted from ponytail by DietrichGebert. The scope is the spec: build all of it and nothing beyond it.

## Before you write

Re-read the spec and the code it touches. List every place the change must reach: callers, tests, fixtures, config, exports, docs that describe the behavior. Check what the change could break for users: data it would destroy or expose, callers that stop working. That list is the scope. Extra features are not.

## The smallest complete change

For each piece, take the first option that fully works:

1. Does it need to exist? If the spec doesn't ask for it, don't build it.
2. Is it already in this codebase (a helper, a pattern, a service)? Use it the way the surrounding code does.
3. Is it in the standard library or the platform? Use it, unless the project has its own.
4. Is it in an installed dependency? Use it. Never add a dependency for a few lines, and never add one without a decision in the spec.
5. Can it be one line a reader gets at a glance? Then write one line.
6. Otherwise, write the minimum code that works.

- Be lazy about the solution, never about the change itself. Finish every part the spec needs, including the callers, tests and fixtures your change breaks.
- Add no abstraction, wrapper, option, config or "for later" code that the spec doesn't name. Keep the structure the codebase already has: its layers, interfaces, naming and error style. Deletion beats addition.
- The shortest working diff wins, once you know everything it must touch. A one-liner that needs decoding is not short.
- Comment only the why that the code cannot show, in one line.
- Bug fix: before you edit, grep every caller of the function you touch, then fix the root cause once, in the shared code.
- Code you move or merge keeps its error handling and validation.
- Between options of equal size, take the one that is correct on the edge cases.
- A shortcut with a known limit gets a comment of the form `shortcut: <the limit>, <when to upgrade>`, and goes into the report's risks.

Never cut: validation at trust boundaries, error handling that prevents data loss, security, or anything the spec or the user asked for.

## Tests and checks

- Write the tests the spec's test plan names, so that each acceptance criterion has at least one assertion that would fail if it broke. Follow the repository's test layout and fixtures.
- Run the tests before your change too, if you haven't already. A baseline that fails is a blocker to report, not noise to ignore.
- Run the project's test, lint and typecheck commands after the change. Fix what your change broke. Report pre-existing failures as pre-existing, with evidence: the same failure at `BASE`.
- If the linter objects to your change, fix the code first. Add a suppression (`noqa`, `type: ignore`) only where the repository already uses that kind for the same rule, and list it in the report's risks. A suppression the repo has never used is a question for the user.

## When the spec runs out

If the code demands a choice the spec doesn't settle, stop and ask it as a short grilling round. Do the same when following the spec would break something it didn't foresee. Log the answer and update the spec, then continue. Don't settle it silently because it looks small: step 6 checks the code against the spec, so a silent choice is invisible there.
