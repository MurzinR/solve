# Spec template

Keep it short: a reviewer and an implementer read it, not a committee. Every line either cites a decision (`Q4`), cites a verified fact (`path:line` or a command and its result), or is marked `(agent default)`. A line with none of these is something you invented: cut it or turn it into a question.

```markdown
# <task title>

Base: `<branch>` @ `<BASE sha>` · Decisions: `decisions.md` · Original request: "<user's words, verbatim>"

## Goal
<1-3 sentences: the outcome for a caller or user, not the implementation.>

## Non-goals
- <what this change deliberately does not do, with the Q that excluded it, if any>

## Decisions
- **Q1 A**: <one line>
- **Q3 B**: <one line>
- (agent default) <one line>: <why it was safe to pick without asking>

## Behavior
Acceptance criteria, each as a situation and the observable result:
- **AC1** <input / situation> → <expected observable result: output, exit code, stored value, error>
- **AC2** ...
Include the failure and edge cases the decisions cover, not only the happy path.

**Errors**: for each way the changed path can fail (bad input, a missing file, a network or subprocess error, a partial failure), state what the caller sees: the message, the exit code or exception, and what state is left behind. If a failure keeps today's behavior, say so.

## Touches
```diff
 src/
 ├── module/
-│   └── old.py
+│   └── new.py        # why
```
Contracts affected: <public API / CLI / file format / schema / none>, and who consumes them.

## Test plan
- <test file or name> → AC1, AC2
- Commands: `<test>`, `<lint>`, `<typecheck>`

## Risks and open facts
- <the one fact the change is safe because of, and how step 6 will prove it>
- <anything still unverified>
```
