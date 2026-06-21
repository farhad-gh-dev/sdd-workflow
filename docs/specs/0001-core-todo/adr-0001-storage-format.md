# ADR-0001 — Storage Format

**Status:** Accepted
**Date:** 2026-06-21
**Deciders:** Farhad
**Traces to:** FR-007, AC-016, AC-017, AC-018

---

## Context

The tool needs durable, local persistence for todo records (FR-007). Requirements that constrain the decision:

- **AC-016** — the data file must be created automatically on first run.
- **AC-017** — a corrupt file must be detected and reported; the file must not be silently overwritten.
- **AC-018** — the file must live in the user's home directory.
- **Constitution** — stdlib only; no external packages.
- **Data shape** — a flat list of records, each with an integer ID, a string, and a boolean. No relationships, no full-text search, no concurrency.
- **User profile** — single developer, personal machine, realistically < 1 000 tasks over the tool's lifetime.

---

## Decision

**Use a single JSON file at `~/.todo.json`, read and written in full on every command.**

Implementation details that follow from this decision:

- `json.loads` / `json.dumps` from the stdlib handle serialisation.
- Reads: `json.JSONDecodeError` is caught and re-raised as a typed `StoreError` (AC-017).
- Writes: write to a sibling `.tmp` file, then `os.replace(tmp, target)` — atomic on POSIX and Windows (AC-017 no-overwrite guarantee on crash).
- Missing file returns `[]` without error (AC-016).

---

## Alternatives considered

### Alternative A — SQLite (`sqlite3`)

SQLite is also stdlib and is an excellent fit for structured local data. It was rejected for this use case because:

1. **Unnecessary complexity.** The data model is a flat list with three fields and no joins. Using SQL DDL, a connection object, a cursor, and explicit `CREATE TABLE IF NOT EXISTS` preamble adds substantial boilerplate for zero query benefit.
2. **Violates YAGNI and "flat is better than nested"** (constitution principles 1 and 2). The queries needed here (`SELECT *`, `UPDATE … WHERE id = ?`, `DELETE … WHERE id = ?`) are no harder to express over a plain Python list.
3. **Binary file.** A `.db` file is not directly human-readable or inspectable with standard tools, which runs counter to the developer-tool expectation that data is transparent.
4. **Corrupt-file detection is more involved.** Detecting a partially-written SQLite file requires checking the header magic bytes or catching sqlite3 exceptions; JSON detection is a single `json.JSONDecodeError`.

SQLite would be the right choice if this tool ever needed indexing, multi-process writes, or queries across millions of records. None of those apply here.

### Alternative B — Plain CSV (`csv`)

CSV is stdlib and human-readable. It was rejected because:

1. **No native boolean type.** `done` would have to be serialised as `"true"`/`"false"` strings and parsed back, adding a layer of fragile conversion.
2. **Description quoting edge cases.** Task descriptions containing commas, double-quotes, or newlines require careful escaping. `csv.writer` handles this correctly, but any manual inspection or external edit can silently corrupt quoting, making AC-017 harder to enforce cleanly.
3. **No structural type safety.** JSON maps directly to Python dicts with typed values; `json.loads` gives back `int`, `str`, and `bool` natively. CSV gives back strings for everything, requiring explicit casting and validation.

JSON is strictly better than CSV for this data shape.

---

## Consequences

**Positive**
- Zero new dependencies.
- Human-readable and directly inspectable with any text editor or `cat`.
- Full test isolation: pass any `pathlib.Path` to `store.load` / `store.save`; `tmp_path` fixture is sufficient.
- Atomic write eliminates partial-write data loss.

**Negative**
- Full file rewrite on every mutating command. At < 1 000 tasks the file is well under 100 KB; NFR-001 (1 000 ms budget) is not threatened.

**Risk**
- Process killed between the tmp-file write and `os.replace` leaves a `.tmp` orphan but does not corrupt the original file. On next load, the `.tmp` is ignored (not read). Acceptable for a single-user personal tool with no reliability SLA.
