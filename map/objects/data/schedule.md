---
type: object
cluster: data
universe: live
status: verified
entity: src/performance_scheduling/models.py
---

# Schedule - one running order

A tuple of slots, slot 1 first; each slot is a performance key or `BREAK`. `ScheduleLoad` wraps schedules read from a file.

## Why this shape

Breaks are ordinary slots (D1), so spacing is just position arithmetic and a break between two performances satisfies "at least one break". `display_names` lets the checker name a performance that is *not* in the performer data (a typo) the way the organiser wrote it.

## Shape

- `name` (for example `schedule_4`), `slots`, `display_names` (ignored when comparing).
- `num_slots`, `num_breaks`, `positions()` (key -> position from 1, breaks left out; a repeated performance keeps its later position).
- `BREAK = "BREAK"`; the loader rejects any performance called "break".

Citations: `src/performance_scheduling/models.py:31`, `models.py:134`, `models.py:167`

## Connected to

- **owns:** nothing.
- **owned-by:** read by `io.parse_schedules`; produced by the [solver](../finding/solver.md).
- **joins:** [schedule-check](../checking/schedule-check.md) judges it; [selection](../finding/selection.md) picks among found ones.
- **looks-like-but-is-not:** [pins](pins.md) (a few fixed slots, not a whole order).

## If you change this

- **Hits:** `io.py` (`parse_schedules`, `schedule_rows`, `format_schedules`, `write_schedules`), `validator.py`, `solver.py`, `report.py`, `app.py` tables, `tests/test_models.py`, `tests/test_io.py`, the side-by-side CSV format in `docs/input-data.md`.
- **Does not hit:** `conflicts.py` (works on performers and performances, not on order).

## Surfaces

| Surface | Role |
|---|---|
| checker (file in) | reads |
| finder (file out) | writes, side by side, never overwriting (D12, D43) |

## See

- Source: `src/performance_scheduling/models.py`
