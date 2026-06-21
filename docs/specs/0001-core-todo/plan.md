# Plan — 0001 Core Todo Operations

**Phase:** 3 · Plan
**Status:** Draft — awaiting G3 approval
**Date:** 2026-06-21
**Traces to spec:** `docs/specs/0001-core-todo/spec.md`

---

## Architecture

### Component Overview

The application is a single Python package runnable as `python -m todo`.

```
todo/
├── __main__.py    # entry point; delegates immediately to cli.main()
├── cli.py         # argument parsing (argparse); maps commands to core functions
├── core.py        # domain logic: add, list, complete, delete
├── store.py       # JSON persistence; knows nothing of the domain beyond serialisation
└── render.py      # output formatting; knows nothing of domain logic
```

### Dependency Graph

```
cli.py  ─▶  core.py  ─▶  store.py
                └─▶  render.py
```

`cli.py` owns argv parsing and nothing else. It calls functions in `core.py` and passes the result exit code back to the shell.

`core.py` orchestrates each operation: it calls `store.py` to load and persist state, applies domain rules (validation, ID assignment, status transitions), and calls `render.py` to produce output strings.

`store.py` is stateless: `load(path) -> list[Todo]` and `save(path, todos) -> None`. It knows about serialisation and atomic writes; it has no domain logic.

`render.py` produces strings from `Todo` objects. It accepts an `is_tty: bool` flag and strips ANSI codes when false. It has no I/O of its own.

**No external dependencies.** Every import is from the Python 3.12 stdlib.

---

## Data Model

### Todo

```python
@dataclass
class Todo:
    id: int           # positive integer; smallest available at creation time
    description: str  # non-empty, whitespace-stripped at creation
    done: bool        # False on creation; True after complete command
```

`created_at` is omitted — the spec has no display or ordering requirement for timestamps (YAGNI).

### On-disk schema (`~/.todo.json`)

```json
{
  "todos": [
    {"id": 1, "description": "Write the plan", "done": false},
    {"id": 3, "description": "Review the spec", "done": true}
  ]
}
```

The `todos` array is the authoritative list. Ordering within the array is insertion order; `list` displays them in that order.

**ID assignment.** At `add` time: collect the set of IDs currently in the store; find the smallest positive integer absent from that set. This is O(n) and satisfies both AC-003 (no two live tasks share an ID) and AC-019 (freed IDs are reusable). No separate counter field is needed.

**Atomic write.** `store.save` writes to `path.with_suffix(".tmp")` then calls `os.replace(tmp, path)`. This ensures the file is never partially written (AC-017 safe-failure guarantee).

**Missing file.** `store.load` returns an empty list when the file does not exist (AC-016). It raises a descriptive `StoreError` when the file exists but is not valid JSON (AC-017), without touching the file.

### Schema versioning

None. The schema is intentionally minimal and single-user. If a migration is ever needed, the request re-enters at Phase 2.

---

## CLI Contract

### Entry point

```
python -m todo <command> [args]
```

FR-009 (no install wizard) is satisfied: the package is directly executable after being added to the Python path. Shell aliasing (`alias todo="python -m todo"`) is a one-time user step outside the spec.

### Commands

#### `add`

```
todo add <description>
```

| Element | Detail |
|---------|--------|
| `description` | Positional, one or more tokens; joined with spaces if unquoted |
| Success output | `Added task #<id>.` (stdout) |
| Success exit code | `0` |
| Empty/whitespace description | Error message on stderr; exit `1` |

#### `list`

```
todo list [--done | --pending]
```

| Element | Detail |
|---------|--------|
| `--done` | Show only tasks where `done=True` |
| `--pending` | Show only tasks where `done=False` |
| No flag | Show all tasks |
| `--done` + `--pending` | argparse `add_mutually_exclusive_group` — rejected at parse time |
| Success exit code | `0` (empty result is not an error) |
| Empty result | Print informational message; exit `0` |

Column layout (TTY):

```
 1  [ ]  Buy milk
 3  [✓]  Write the plan
```

- ID column: right-aligned, width = digits of largest ID
- Status column: `[✓]` (green) for done, `[ ]` (dim) for pending — ANSI only when `sys.stdout.isatty()` is true
- Description column: left-aligned

When `sys.stdout.isatty()` is false, output is plain ASCII with no escape codes (AC-020). Status indicator becomes `[x]` and `[ ]` in plain mode.

#### `complete`

```
todo complete <id>
```

| Element | Detail |
|---------|--------|
| `id` | Positional integer |
| Success output | `Completed task #<id>.` (stdout) |
| Success exit code | `0` |
| Unknown ID | Error to stderr; exit `1` |
| Already complete | Error to stderr; exit `1` |

#### `delete`

```
todo delete <id>
```

| Element | Detail |
|---------|--------|
| `id` | Positional integer |
| Success output | `Deleted task #<id>.` (stdout) |
| Success exit code | `0` |
| Unknown ID | Error to stderr; exit `1` |

#### `--help`

argparse provides `--help` at the root and per subcommand automatically. The root parser is configured with a description and an epilog that contains one example per command. Each subcommand parser is configured with a description, argument help strings, and a usage example in its epilog.

### Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Any error: empty input, unknown ID, already-complete task, corrupt store |

---

## Storage decision

See [ADR-0001 — Storage Format](adr-0001-storage-format.md).

---

## Test strategy

### Approach

All tests use `pytest`. No external mocking libraries — `store.py` accepts a `pathlib.Path` argument, so the `tmp_path` fixture provides full isolation without any monkey-patching. Tests that exercise TTY-sensitive rendering call `render.py` directly with `is_tty=True` or `is_tty=False`.

`core.py` functions accept an explicit `store_path: Path` parameter; tests pass a temp path. This keeps the test surface identical to production without environment manipulation.

### Acceptance criterion → test mapping

| AC | Test name | Kind | What it proves |
|----|-----------|------|----------------|
| AC-001 | `test_add_returns_assigned_id` | unit | stdout contains `#<n>` after add |
| AC-002 | `test_add_empty_description_exits_1` | unit | `""` and `"   "` → exit 1, error on stderr |
| AC-003 | `test_ids_unique_across_adds` | unit | 5 sequential adds produce 5 distinct IDs |
| AC-004 | `test_id_stable_across_list_calls` | unit | same task ID appears on two separate list calls |
| AC-005 | `test_list_columns_contain_id_status_desc` | unit | each row has all three fields in order |
| AC-006 | `test_list_empty_store_shows_message` | unit | empty store → non-empty, non-blank output |
| AC-007 | `test_list_done_filter_excludes_pending` | unit | `--done` output has no pending task |
| AC-007b | `test_list_pending_filter_excludes_done` | unit | `--pending` output has no done task |
| AC-008 | `test_list_filter_no_match_shows_message` | unit | filter with zero matches → informational message, not blank |
| AC-009 | `test_complete_valid_id_marks_done` | unit | task.done is True after complete; exit 0; stdout confirms |
| AC-010 | `test_complete_unknown_id_exits_1` | unit | unknown ID → exit 1; stderr names the missing ID |
| AC-011 | `test_complete_already_done_exits_1` | unit | already-done task → exit 1; stderr states reason |
| AC-012 | `test_delete_valid_id_confirms` | unit | exit 0; stdout confirms deletion |
| AC-013 | `test_delete_unknown_id_exits_1` | unit | unknown ID → exit 1; stderr names the missing ID |
| AC-014 | `test_deleted_task_absent_from_list` | unit | task missing from subsequent list output |
| AC-015 | `test_data_persists_across_store_calls` | integration | save then load in a new call returns same todos |
| AC-016 | `test_store_load_creates_file_on_first_run` | integration | `store.load` on absent path returns `[]`; `store.save` creates the file |
| AC-017 | `test_corrupt_file_raises_and_leaves_file` | unit | `store.load` raises `StoreError`; file content unchanged |
| AC-018 | `test_default_store_path_is_home_dir` | unit | `default_store_path()` equals `Path.home() / ".todo.json"` |
| AC-019 | `test_freed_id_is_reused` | unit | add(A), delete(A), add(B) → B.id == A.id |
| AC-020 | `test_no_ansi_codes_when_not_tty` | unit | `render.list_rows(todos, is_tty=False)` contains no `\x1b[` |
| AC-021 | `test_help_output_names_all_commands` | unit | `--help` stdout contains add, list, complete, delete |
| AC-022 | `test_subcommand_help_exits_0` | unit | `add --help`, `list --help`, `complete --help`, `delete --help` each exit 0 |
| NFR-001 | `test_perf_four_commands_under_1s` | perf | `time.perf_counter` around core function calls with 100-task store; each ≤ 1 000 ms |
| NFR-002 | *(manual — hyperfine)* | manual | cold-start p50 ≤ 500 ms; verified at G6 |
| NFR-003 | *(manual — network capture)* | manual | zero outbound connections; verified at G6 |
| NFR-004 | *(owner acceptance)* | manual | developer performs all four ops within 3 min of `--help`; G6 |
| NFR-005 | covered by AC-002, 010, 011, 013, 017 tests | — | exit 1 on all named error classes |

### Notes on integration tests

AC-015 and AC-016 call `store.load` and `store.save` directly rather than spawning a subprocess. The persistence contract is the serialisation round-trip: load what was saved. Subprocess tests would also test shell entry-point wiring, which belongs in a separate smoke test if needed; that is out of scope for this spec.

### Non-automatable criteria

NFR-002, NFR-003, and NFR-004 require external tooling or human judgement. They are verified manually by the owner during the G6 acceptance run and documented in the G6 checklist.

---

## G3 Checklist

- [ ] Every `FR-###`/`NFR-###` is addressed by something in the plan.
- [ ] Each major decision has an ADR with at least one rejected alternative.
- [ ] The plan respects the constitution (stdlib only, mypy --strict, ruff, pytest).
- [ ] The test strategy says how each acceptance criterion will be proven.
