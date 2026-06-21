# AGENTS.md

Read `.ai/constitution.md` before writing any code. The rules there are non-negotiable.

## What agents must do
- Run `mypy --strict`, `ruff check`, `ruff format --check`, and `pytest` before declaring work done.
- Write at least one test for any non-trivial logic added or changed.
- Use type annotations on every function signature.

## What agents must not do
- Add a dependency without a clear reason why the stdlib is insufficient.
- Leave `# type: ignore`, `# noqa`, or `pass` in place without a comment explaining why.
- Refactor, clean up, or rename things outside the scope of the current task.
- Create or modify documentation files unless explicitly asked.
- Commit or push without being asked.

## Workflow
1. Read the task. If anything is ambiguous, ask one focused question before writing code.
2. Make the smallest change that satisfies the task and passes all four quality gates.
3. Report: what changed, what tests cover it, and any tradeoffs made.
