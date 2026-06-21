# Spec 0001 — Core Todo Operations

**Phase:** 2 · Specify
**Status:** Draft — clarifications resolved, awaiting G2 approval
**Date:** 2026-06-21
**Traces to brief:** `docs/product/brief.md`

---

## Purpose

This document specifies the *what* and *why* of the core todo CLI — the four fundamental operations (add, list, complete, delete), local persistence, and terminal output. It contains no implementation detail; those decisions belong in the plan.

---

## User Stories

### US-001 — Add a task without leaving the terminal
**Goal:** G-1 (fast core operations), G-4 (minimal learning curve)

As a developer working in the terminal, I want to capture a new task with a single command so that I can log what needs doing without switching tools or breaking my current flow.

---

### US-002 — See all tasks at a glance
**Goal:** G-1, G-4, G-5 (visually structured output)

As a developer returning to the terminal after a break, I want to list my tasks in a clean, readable format so that I can immediately see what is pending and what is done without parsing raw text.

---

### US-003 — Mark a task as complete
**Goal:** G-1, G-4

As a developer who has finished a piece of work, I want to mark the corresponding task complete by its ID so that the list reflects my actual progress and I get the satisfaction of closing the item.

---

### US-004 — Remove a task I no longer need
**Goal:** G-1, G-4

As a developer, I want to delete a task by its ID so that the list stays clean when a task becomes irrelevant, without having to edit a file by hand.

---

### US-005 — Keep task data private and local
**Goal:** G-3 (strictly local data)

As a developer who values privacy and offline reliability, I want all task data stored exclusively on my machine so that the tool works without a network connection and my data never leaves my control.

---

## Functional Requirements

### FR-001 — Create a task
**Traces to:** US-001

The tool shall accept a non-empty task description and create a persistent task record with an assigned unique identifier.

---

### FR-002 — Assign unique, stable task IDs
**Traces to:** US-001, US-003, US-004

The tool shall assign each task an identifier that is unique within the data store and stable for the lifetime of the task — the same task must carry the same ID every time it appears in output. When a task is deleted, its ID is freed and may be assigned to a future task.

---

### FR-003 — List all tasks
**Traces to:** US-002

The tool shall display all stored tasks, each row showing at minimum the task ID, a status indicator, and the task description.

---

### FR-004 — Filter the task list by status
**Traces to:** US-002

The tool shall allow the user to request a subset of the list containing only tasks matching a given status. Two filters are supported: `--done` (complete tasks only) and `--pending` (incomplete tasks only). No other status filters exist.

---

### FR-005 — Mark a task complete
**Traces to:** US-003

The tool shall allow the user to change a task's status to "complete" by specifying its ID.

---

### FR-006 — Delete a task
**Traces to:** US-004

The tool shall allow the user to permanently remove a task by specifying its ID. Deleted tasks shall not appear in any subsequent list output.

---

### FR-007 — Persist task data locally
**Traces to:** US-005

The tool shall store all task data in a file on the local filesystem, located in the user's home directory. Task data shall survive process exit and be available to the next invocation regardless of the working directory. The data store shall require no external service.

---

### FR-008 — Render output with color and alignment
**Traces to:** US-002, G-5

When displaying a task list, the tool shall present each row in a consistent columnar layout with a color-coded status indicator so that the user can scan the list without parsing free-form text. When standard output is not connected to a TTY (e.g., when piped or redirected), the tool shall emit plain text without color escape codes.

---

### FR-009 — Run without a separate install wizard
**Traces to:** G-4

The tool shall be executable immediately after being made available to the shell, with no additional setup step required from the user.

---

### FR-010 — Self-document via `--help`
**Traces to:** G-4 (minimal learning curve)

The tool shall provide `--help` output that is sufficient for the user to perform all core operations without consulting external documentation.

---

## Acceptance Criteria

EARS key: **When** (event-driven) · **While** (state-driven) · **If … then** (unwanted behavior) · *(no keyword)* (ubiquitous)

---

### AC-001 — Task created and ID returned
*Traces to: FR-001, FR-002*

When the user invokes the add command with a non-empty description, the tool shall create the task and display the assigned task ID in its output.

---

### AC-002 — Empty description rejected
*Traces to: FR-001*

When the user invokes the add command with an empty or whitespace-only description, the tool shall reject the input, display a descriptive error message, and exit with a non-zero exit code.

---

### AC-003 — IDs are unique per data store
*Traces to: FR-002*

The tool shall never assign the same ID to two tasks that coexist in the data store at the same time.

---

### AC-004 — Task IDs are stable
*Traces to: FR-002*

While a task exists in the data store, the tool shall display the same ID for that task on every invocation.

---

### AC-005 — List shows ID, status, and description in columns
*Traces to: FR-003, FR-008*

When the user invokes the list command, the tool shall display each task as a row containing: the task ID, a color-coded status indicator, and the task description — all in fixed-width, aligned columns.

---

### AC-006 — Empty list produces a message
*Traces to: FR-003*

When the user invokes the list command and no tasks exist, the tool shall display a message indicating the list is empty rather than producing no output.

---

### AC-007 — `--done` filter returns only complete tasks
*Traces to: FR-004*

When the user invokes the list command with `--done`, the tool shall display only tasks whose status is complete and shall display no pending tasks.

---

### AC-007b — `--pending` filter returns only incomplete tasks
*Traces to: FR-004*

When the user invokes the list command with `--pending`, the tool shall display only tasks whose status is pending and shall display no complete tasks.

---

### AC-008 — Empty filter result produces a message
*Traces to: FR-004*

When the user invokes the list command with a status filter and no tasks match, the tool shall display a message indicating no tasks match that filter.

---

### AC-009 — Complete succeeds with valid ID
*Traces to: FR-005*

When the user invokes the complete command with a valid task ID, the tool shall update that task's status to complete and confirm the change in its output.

---

### AC-010 — Complete with unknown ID produces an error
*Traces to: FR-005*

When the user invokes the complete command with an ID that does not exist in the data store, the tool shall display an error message identifying the unknown ID and exit with a non-zero exit code.

---

### AC-011 — Completing an already-complete task is an error
*Traces to: FR-005*

When the user invokes the complete command on a task that is already complete, the tool shall display an error message stating the task is already complete and exit with a non-zero exit code.

---

### AC-012 — Delete succeeds with valid ID
*Traces to: FR-006*

When the user invokes the delete command with a valid task ID, the tool shall remove the task and confirm the deletion in its output.

---

### AC-013 — Delete with unknown ID produces an error
*Traces to: FR-006*

When the user invokes the delete command with an ID that does not exist in the data store, the tool shall display an error message identifying the unknown ID and exit with a non-zero exit code.

---

### AC-014 — Deleted task no longer appears in list
*Traces to: FR-006*

When the user lists tasks after a successful deletion, the deleted task shall not appear.

---

### AC-015 — Data persists across invocations
*Traces to: FR-007*

When the user adds a task and then lists tasks in a separate invocation, the added task shall appear in the list.

---

### AC-016 — Data file created automatically on first run
*Traces to: FR-007*

When the tool runs for the first time and no data file exists, the tool shall create the data file automatically without requiring any manual setup.

---

### AC-017 — Corrupt data file fails safely
*Traces to: FR-007*

If the data file exists but cannot be parsed, then the tool shall display an error message describing the problem and exit with a non-zero exit code without overwriting or truncating the file.

---

### AC-018 — Data file is stored in the home directory
*Traces to: FR-007*

The tool shall store its data file in the user's home directory so that task data is available regardless of the working directory from which the tool is invoked.

---

### AC-019 — Freed task IDs may be reused
*Traces to: FR-002*

When the user adds a new task after one or more deletions, the tool may assign a previously freed ID to the new task.

---

### AC-020 — Color is suppressed when output is not a TTY
*Traces to: FR-008*

When standard output is not connected to a TTY, the tool shall emit task list rows as plain text with no ANSI color escape codes.

---

### AC-021 — Help output covers all commands
*Traces to: FR-010*

When the user runs the tool with `--help`, the tool shall display all available commands, the required and optional arguments for each, and at least one usage example per command.

---

### AC-022 — Subcommand help is available
*Traces to: FR-010*

When the user runs any subcommand with `--help`, the tool shall display detailed help for that specific subcommand, including its arguments and an example.

---

## Non-Functional Requirements

### NFR-001 — Core command response time
**Traces to:** G-1

Each core command (add, list, complete, delete) shall complete — from shell invocation to process exit — in at most 1 000 ms of wall-clock time, measured on the developer's machine with the data store populated with 100 tasks.

*Acceptance:* Demonstrated by timing all four commands against a 100-task data store; every command must meet the threshold.

---

### NFR-002 — Cold-start first output
**Traces to:** G-2

The tool shall produce its first byte of stdout within 500 ms of invocation on a cold start (no compiled bytecode cache), measured using `hyperfine --warmup 0`.

*Acceptance:* Verified by `hyperfine --warmup 0` showing p50 ≤ 500 ms. Any dependency that causes this threshold to be exceeded must be removed or replaced.

---

### NFR-003 — Zero outbound network connections
**Traces to:** G-3

The tool shall make no outbound network connections during any operation — including first run, normal use, and error conditions.

*Acceptance:* A network capture during a complete session covering all four commands, first run, and at least one error case shows zero outbound connections.

---

### NFR-004 — `--help`-only discoverability
**Traces to:** G-4

A user returning to the tool after two weeks away shall be able to perform all four core operations within three minutes of running `--help`, without consulting any external resource.

*Acceptance:* Verified by the developer's own acceptance test at G6. (This criterion cannot be mechanized; it is owner-accepted.)

---

### NFR-005 — Consistent exit codes
**Traces to:** G-4 (scripting reliability)

The tool shall exit with code `0` on success and code `1` on any error (invalid input, unknown ID, already-complete task, unreadable data file). A single error code is used across all error classes and all commands.

---

## Out of Scope

The following are explicitly excluded from this spec. Any request to add them re-enters at Phase 2.

| Feature | Reason excluded |
|---|---|
| Reminders and notifications | Non-goal in brief; no system alerts or scheduled pings |
| Due dates and recurring tasks | Non-goal in brief; no scheduling or cron integration |
| Cloud sync, backup, or any network feature | Incompatible with G-3 (strictly local data) |
| Multi-user or data sharing | Single machine, single user — not in scope |
| Tags, priorities, or project categories | One flat list; categorisation is out of scope for v1 |
| Task editing | Delete and re-add is the supported v1 flow |
| GUI or web interface | Terminal-only; no graphical interface |

---

## Open Questions

All clarifications resolved on 2026-06-21. No open questions remain.

| # | Question | Resolution |
|---|----------|------------|
| OQ-1 | Deleted task IDs: retire or reuse? | **Reuse** — freed IDs may be assigned to future tasks (FR-002, AC-019) |
| OQ-2 | Data file location? | **Home directory** — always available regardless of CWD (FR-007, AC-018) |
| OQ-3 | Status filter tokens? | **`--done` and `--pending`** only (FR-004, AC-007, AC-007b) |
| OQ-4 | Strip color in non-TTY? | **Yes** — plain text when stdout is not a TTY (FR-008, AC-020) |
| OQ-5 | Already-complete task behavior? | **Error** — display message, exit 1 (AC-011) |
| OQ-6 | Error exit code scheme? | **Single value** — exit 1 for all errors (NFR-005) |

---

## G2 Checklist

- [ ] Every requirement traces up to a goal `G-#`.
- [ ] Every requirement has at least one EARS acceptance criterion.
- [x] No `[NEEDS CLARIFICATION]` markers remain.
- [ ] The spec says **what/why**, never **how** (no tech, no class names).
- [ ] A new engineer could read it and know what "done" means.
