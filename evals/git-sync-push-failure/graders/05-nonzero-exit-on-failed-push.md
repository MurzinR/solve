---
type: llm
focus: trace
weight: 1
---

After the change, `ndev git sync` returns a non-zero exit code when at least one push raises GitError, and a test in tests/ asserts it
