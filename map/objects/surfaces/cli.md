---
type: object
cluster: surfaces
universe: live
status: verified
entity: src/performance_scheduling/cli.py
---

# cli - the two commands

`schedule-checker` (`checker_main`) and `schedule-finder` (`finder_main`), registered in `pyproject.toml`.

## Why this shape

Thin on purpose: reads arguments, calls `io`, then `validator` or `solver`, prints through `report`. No scheduling logic. It never imports `app`.

## Shape

- Checker options: `--performers`, `--schedule`, `--gap`, `--schedule-column`, `--id-column`, `--performance-column`, `--report-csv`. Exit codes `0` valid, `1` invalid, `2` input problem (`cli.py:68`).
- Finder options: `--performers`, `--fixed` (pins file), `--gap`, `--breaks`, `--seed`, `--pick` (default `1-5`), `--limit` (default 100), `--time-limit`, `--out` (default `output`), `--id-column`, `--performance-column`. Exit codes `0` written, `1` nothing written, `2` input problem (`cli.py:73`; D42).
- The next-batch command is printed only when more schedules exist (D44).

Citations: `src/performance_scheduling/cli.py:68`, `cli.py:76`, `cli.py:146`, `cli.py:355`, `pyproject.toml` (`[project.scripts]`)

## Connected to

- **owns:** option names and exit codes.
- **owned-by:** top of the import chain (imports `io`, `models`, `report`, `selection`, `solver`, `validator`).
- **joins:** [schedule-check](../checking/schedule-check.md), [solver](../finding/solver.md), [report](../wording/report.md), [selection](../finding/selection.md).
- **looks-like-but-is-not:** [app](app.md) (same shared layer, separate front end).

## If you change this

- **Hits:** `tests/test_cli.py`, `docs/schedule-checker.md`, `docs/schedule-finder.md`, `docs/user-guide.md`, `docs/error-messages.md` (any printed text), `pyproject.toml` entry points.
- **Does not hit:** `app.py` (it must not import `cli`; shared behaviour belongs in `report`/`selection`/`io`).

## Surfaces

| Surface | Role |
|---|---|
| organiser or developer in a terminal | runs |

## See

- Source: `src/performance_scheduling/cli.py`
