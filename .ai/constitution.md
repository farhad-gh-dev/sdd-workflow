# Constitution

## Engineering Principles
1. **YAGNI.** Build only what the current task requires. No speculative abstractions.
2. **Flat is better than nested.** Prefer simple control flow; avoid deep class hierarchies.
3. **Explicit over implicit.** No magic; behaviour must be obvious from reading the call site.
4. **No unnecessary deps.** Reach for the stdlib first; add a third-party package only when the stdlib cannot do the job cleanly.

## Tech Constraints
- Language: Python 3.12+
- Type checker: `mypy --strict` (no `# type: ignore` without a comment explaining why)
- Linter: `ruff` (covers formatting, import order, and lint in one pass)
- Tests: `pytest`; unit tests are required for all non-trivial logic
- Target: single developer, personal machine; no multi-user or production-server concerns

## Definition of Done
A change is done when **all four** are true:
1. `mypy --strict` passes with zero errors
2. `ruff check` and `ruff format --check` pass with zero warnings
3. `pytest` passes; new behaviour has at least one test
4. The feature works end-to-end when run manually once

## Decision Rules
- **Ship fast** is the tiebreaker: when two approaches both meet the quality bar, pick the one that ships sooner.
- Quality gates (types, lint, tests) are not negotiable — "ship fast" never means skipping them.
- When in doubt about scope, do less. A smaller correct thing beats a larger speculative one.
- Delete code rather than commenting it out.
