---
type: object
cluster: checking
universe: live
status: verified
entity: src/performance_scheduling/validator.py
---

# ScheduleCheck - the verdict on one running order (the schedule checker)

`check_schedule(data, schedule, gap)` returns a `ScheduleCheck`; `check_schedules` does the same for several side-by-side schedules. `gap` is `k` in the docs.

## Why this shape

This is **the definition of "valid"** for the whole project: the finder cross-checks every schedule it finds with it (D39), so the two tools cannot disagree (D8). It never reads files or prints. Structural problems (a performance missing, repeated or unknown) are returned first and stop the spacing check, so a broken file gets a precise reason instead of a misleading spacing report.

## Shape

- Rule: for each performer in 2+ performances, sort their positions; for each neighbouring pair, `between = position_b - position_a - 1`; it is a `Violation` if `between < gap`. Breaks count as slots. `gap = 0` checks structure only; negative raises `ValueError`.
- `Violation`: performer, the two performances and positions, `slots_between`, `required`.
- `ScheduleCheck`: `schedule_name`, `gap_required`, `num_slots`, `num_breaks`, `problems` (structural `Issue`s), `violations` (sorted by position), `smallest_gap`; `valid` is "no problems and no violations".
- `SUGGESTION_SIMILARITY = 0.85` drives "did you mean" hints for unknown performances.

Citations: `src/performance_scheduling/validator.py:40`, `validator.py:51`, `validator.py:100`, `validator.py:157`, `src/performance_scheduling/models.py:218`, `models.py:235`

## Connected to

- **owns:** the meaning of the gap rule.
- **owned-by:** imports only `models`.
- **joins:** input [performer-data](../data/performer-data.md) and [schedule](../data/schedule.md); output rendered by [report](../wording/report.md); called by [solver](../finding/solver.md) (`_cross_check`).
- **looks-like-but-is-not:** [conflict-map](conflict-map.md) (clash facts used by the finder, not by this).

## If you change this

- **Hits:** `solver.py` (`_cross_check` raises if a found schedule fails), `report.py` (every sentence is built from `Violation`/`ScheduleCheck`), `cli.py` exit codes (`EXIT_VALID`/`EXIT_INVALID`), `app.py` "Check a schedule" tab, `tests/test_validator.py`, `tests/test_solver.py`, `tests/test_report.py`, `docs/schedule-checker.md`, `docs/problem-statement.md` (the rule), `docs/test-datasets.md` (known answers).
- **Does not hit:** `io.py` readers (they check file shape, not contents; D22), `selection.py`.

## Surfaces

| Surface | Role |
|---|---|
| `schedule-checker` command, "Check a schedule" tab | calls it |
| finder | cross-check only |

## See

- Source: `src/performance_scheduling/validator.py`
- Spec: `docs/schedule-checker.md`
