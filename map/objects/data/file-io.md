---
type: object
cluster: data
universe: live
status: verified
entity: src/performance_scheduling/io.py
---

# file-io - the only place files are touched

Reads and cleans the performer CSV, schedule CSV and pins CSV; writes schedule and report files.

## Why this shape

`io.py` is the one module that touches the filesystem, so the checker and finder logic stay pure and testable (docs/repo-structure.md dependency rule). It cleans text but never changes names: suspected typos are warnings only, and the organiser fixes the source file (D21). The schedule reader checks structure but not contents, so the checker can say exactly what is wrong (D22).

## Shape

- Readers: `parse_performers` (`io.py:217`), `parse_schedules` (`io.py:331`), `parse_pins` (`io.py:480`), with `load_*` wrappers that read a path first.
- Cleaning: `clean_text`, `make_key`, `decode_text` (UTF-8 with or without a byte-order mark; delimiter detected as `,` `;` or tab).
- Writers: `schedules_file_name`, `check_output_free`, `write_schedules`, `write_text(exclusive=True)`. Files are named by seed and pick and **never overwritten** (D43); output is UTF-8 with a BOM for Excel.
- Similarity thresholds for typo warnings: `ID_SIMILARITY` 0.90, `PERFORMANCE_SIMILARITY` 0.92 (`io.py:51`).

Citations: `src/performance_scheduling/io.py:44`, `io.py:669`, `io.py:712`

## Connected to

- **owns:** the file formats in `docs/input-data.md`.
- **owned-by:** imports only `models`.
- **joins:** builds [performer-data](performer-data.md), [schedule](schedule.md), [pins](pins.md); raises [issue](../wording/issue.md) values.
- **looks-like-but-is-not:** Python's stdlib `io` module (same name; this one is `performance_scheduling.io`).

## If you change this

- **Hits:** every reader's callers in `cli.py` and `app.py`, `tests/test_io.py`, `docs/input-data.md`, `docs/error-messages.md` (any message text), `data/examples/*.csv` expectations in `docs/test-datasets.md`.
- **Does not hit:** `validator.py` and `solver.py` (they never read files or print).

## Surfaces

| Surface | Role |
|---|---|
| `cli.py` | reads and writes through it |
| `app.py` | decoding of uploads and the bundled example file only |

## See

- Source: `src/performance_scheduling/io.py`
- Spec: `docs/input-data.md`
