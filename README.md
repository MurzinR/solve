# solve

A Claude Code skill for solving a task in an existing codebase end to end:

1. **Intake** — restate the task, explore the code, callers, tests and release conventions.
2. **Grill** — small rounds of numbered questions grounded in the real code, each option with its cost and a recommendation. Say "decide the rest yourself" to delegate; public contracts are still asked.
3. **Spec** — a short spec with acceptance criteria, audited by a fresh subagent.
4. **Plan approval** — no code before you approve.
5. **Implement** — the smallest complete change (ponytail-style).
6. **Self-review** — two independent reviewers (behavior + blast radius, tests + standards) with mutation checks in a disposable copy.
7. **Hand-back** — what changed, decisions, checks, risks. Nothing is committed.

## Install

```sh
git clone https://github.com/MurzinR/solve ~/.claude/skills/solve
```

Then in a repo: `/solve <task>`.

## Layout

- `SKILL.md` — the workflow
- `references/` — grilling, spec, spec review, implementation, review and blast-radius guides
- `examples/` — question and summary formats
- `evals/` — test cases (run against the public [numdes/ndev](https://github.com/numdes/ndev)), in the `claude plugin eval` layout

## Credits

Combines and adapts [Lancetnik/skills](https://github.com/Lancetnik/skills) (grilling from futorio/grilling-v2, spec-review, review, blast-radius, show-me) and [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail). MIT — see [LICENSE.txt](LICENSE.txt).
