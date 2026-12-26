---
tags: [solve]
max_turns: 120
timeout_seconds: 1800
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash, Agent]
---

/solve в ndev `git sync` пишет «Push completed successfully» и возвращает 0, даже если пуш какой-то ветки упал. Надо, чтобы CI это замечал.
