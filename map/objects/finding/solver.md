---
type: object
cluster: finding
universe: live
status: verified
entity: src/performance_scheduling/solver.py
---

# solver - the schedule finder's engine

`find_schedules(data, gap, breaks, pins, seed, count, time_limit)` lists the first `count` valid schedules or says why there are none. It hides the search engine (OR-Tools CP-SAT, D29) behind one function.

## Why this shape

Everything is checked **before** searching, and every schedule found is **cross-checked** with the schedule checker; a failure raises (`RuntimeError`) because it means a bug here, not a bad input (D39, D47). A failed pre-check comes back as status `EXHAUSTED` with reasons, never as an exception. OR-Tools is loaded only when a search runs, so the checker installs and runs without it (`SolverNotInstalled` otherwise). The seed shuffles the order the model is built in; it is repeatable for the same input, seed and OR-Tools version, not dictionary-ordered (D30, D32, D38).

## Shape

- Pre-checks: `_pin_problems` (`solver.py:108`), `_capacity_problems` (`:160`), `_group_problems` (`:209`), `_pinned_clash_problems` (`:233`).
- Search: `_build_model` (`:299`), `_list_schedules` (`:346`); on failure `_blocking_pins` (`:373`) and `_why_none_exist` (`:390`).
- Result: `FinderResult(status, schedules, explanation, blocking_pins)`; `FinderStatus` is `FOUND`, `EXHAUSTED` or `STOPPED` (the time limit proves nothing).
- Defaults: `DEFAULT_TIME_LIMIT = 30.0`; the solver's own seed is fixed at 1 (`_SOLVER_SEED`, `solver.py:59`).
- Schedules are named `schedule_1`, `schedule_2`, ... by their place in the list (D20).

Citations: `src/performance_scheduling/solver.py:55`, `solver.py:421`, `solver.py:514`, `src/performance_scheduling/models.py:260`, `models.py:268`

## Connected to

- **owns:** the order and numbering of found schedules.
- **owned-by:** imports `models`, `conflicts`, `validator` and nothing to its right.
- **joins:** takes [performer-data](../data/performer-data.md) and [pins](../data/pins.md); uses [conflict-map](../checking/conflict-map.md) and [schedule-check](../checking/schedule-check.md); returns [schedule](../data/schedule.md) values.
- **looks-like-but-is-not:** [selection](selection.md) (chooses among results after the fact; "show more" re-runs the search and skips, D33).

## If you change this

- **Hits:** `cli.py` finder, `app.py` "Find schedules" tab, `report.py` no-schedule wording, `docs/error-messages.md` (the pre-check sentences are messages), `tests/test_solver.py` (brute-force comparison on small shows), `docs/schedule-finder.md`, `docs/search-approaches.md`, the OR-Tools pin in `pyproject.toml` (`>=9.15,<10`, D41), and the numbering of found schedules.
- **Does not hit:** `io.py`, `selection.py` parsing rules, `validator.py` (it is called, not edited).

## Surfaces

| Surface | Role |
|---|---|
| `schedule-finder` command | calls it |
| "Find schedules" tab | calls it |

## See

- Source: `src/performance_scheduling/solver.py`
- Spec: `docs/schedule-finder.md`, `docs/search-approaches.md`
