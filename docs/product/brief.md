# Product Brief — Personal CLI Todo Tool

**Phase:** 1 · Discovery
**Status:** Draft — awaiting G1 approval
**Date:** 2026-06-21

---

## Problem

Existing task-management tools (Todoist, Notion, Apple Reminders) are too heavy, cloud-dependent, or GUI-bound. For a developer working in the terminal, switching to a separate app to log a task breaks flow and adds friction. There is no single-command, local-only, visually clean tool that stays out of the way.

A plain text file (`echo "task" >> todo.txt`) is private and fast but unstructured — no status tracking, no readable list, no satisfying completion flow.

The gap: something between a text file (too primitive) and a full app (too heavy).

---

## Target User

Solo developer, personal machine, terminal-native. Currently learning Python. This is a personal productivity tool — not designed for other users, no multi-user requirements.

---

## Vision

A distraction-free terminal tool that captures and closes tasks without leaving the keyboard. It loads instantly, outputs a clean colored list, and keeps all data local. The entire interface fits in `--help`.

---

## Goals

### G-1 — Fast core operations
**Every core command (add, complete, list, delete) returns output in under 1 second.**

Metric: Wall-clock time from shell invocation to process exit ≤ 1 000 ms for each core command, measured on the developer's machine with the local data store already populated with 100 tasks.

---

### G-2 — Instant startup
**The tool produces its first output in under 500 ms on a cold start.**

Metric: Time from shell invocation to first byte of stdout ≤ 500 ms with no `.pyc` cache (simulates first run after install). Measured with `hyperfine --warmup 0`.

> **Note — original target was 5 seconds. That was rejected.** Five seconds is laggy, and "laggy" is the first-listed product risk. Python with lean imports starts in < 200 ms; 500 ms gives headroom for storage access. If any dependency pushes past 500 ms, drop the dependency.

---

### G-3 — Strictly local data
**No data ever leaves the machine.**

Metric: A `tcpdump` / Wireshark capture during any operation (including first run and error cases) shows zero outbound network connections.

---

### G-4 — Minimal learning curve
**A new user (the developer returning after two weeks away) can perform all core operations using only `--help` output, with no external documentation.**

Metric: All core operations executable within 3 minutes of running `<tool> --help` for the first time, verified by the developer's own acceptance test at G6.

---

### G-5 — Visually structured output
**Task lists render with color and fixed-column alignment, not raw plain text.**

Metric: The list command outputs at minimum: a task ID, a color-coded status indicator, and the task description — aligned in columns. Verified by visual acceptance at G6. (Aesthetic goals cannot be fully mechanized; this one is owner-accepted, not CI-checked.)

---

## Scope

| In scope | Notes |
|---|---|
| Add a task | With a description; returns the new task ID |
| List tasks | All tasks; optionally filtered by status |
| Mark a task complete | By task ID |
| Delete a task | By task ID |
| Local persistent storage | File on disk; format TBD in plan phase |
| Colored, aligned terminal output | See G-5 |
| Single-binary / `python -m` invocation | No install wizard; runs directly |

---

## Non-Goals

- **Reminders and notifications** — no system alerts, no scheduled pings
- **Scheduled or recurring tasks** — no due dates, no cron integration
- **Cloud sync or backup** — no external network calls of any kind (see G-3)
- **Multi-user or sharing** — single machine, single user
- **Tags, priorities, or projects** — one flat list; no categorization hierarchy
- **Task editing** — delete and re-add is sufficient for v1

---

## Risks

| ID | Risk | Why it matters | Mitigation |
|----|------|----------------|------------|
| R-1 | Python import overhead breaks G-2 | Heavy third-party packages (e.g., a full ORM) can push cold-start past 500 ms | Profile imports before adding any dependency; prefer stdlib |
| R-2 | Confusing CLI interface (the second stated failure mode) | Inconsistent flag naming or too many subcommand levels makes the tool harder to use than a text file | Design the full command interface on paper before writing code; treat `--help` readability as a first-class acceptance criterion |
| R-3 | Scope creep (tags, priorities, due dates) inflates complexity | Each "small addition" erodes the simplicity that makes the tool worth using | YAGNI is in the constitution; this non-goals list is the first enforcement point |
| R-4 | Abandoned because a text file is "good enough" | If the tool isn't meaningfully faster or more satisfying than `echo "task" >> todo.txt`, it won't get used | G-1, G-2, and G-5 together must clear this bar; if they don't, the tool has failed |
| R-5 | Learning Python on the implementation erodes quality gates | `mypy --strict` and `pytest` are non-negotiable per the constitution, but both have a learning curve | Build smallest features first; let the quality gates teach — don't skip them to ship faster |
