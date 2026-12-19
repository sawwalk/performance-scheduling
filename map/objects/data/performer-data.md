---
type: object
cluster: data
universe: live
status: verified
entity: src/performance_scheduling/models.py
---

# PerformerData - the cleaned performer table

The cleaned contents of the performer CSV: who is in which performance. `PerformerLoad` wraps it with the warnings and row counts from loading.

## Why this shape

Everything is stored by **key** (cleaned, lower-cased text) with the first-seen spelling kept separately for display, so the checker and finder compare keys and the organiser still sees their own spelling. It is frozen and read-only so the checker, finder and page can share one value safely.

## Shape

- `performances_by_performer`: performer key -> set of performance keys.
- `performer_names`, `performance_names`: key -> display name.
- Derived: `performance_keys` (sorted), `performers_by_performance` (the table the other way round).
- `PerformerLoad` adds `warnings`, `rows_read`, `rows_used`. Errors never appear in it: they raise `InputError`.

Citations: `src/performance_scheduling/models.py:64`, `models.py:94`

## Connected to

- **owns:** nothing; it is a value.
- **owned-by:** built only by [file-io](file-io.md) (`parse_performers`).
- **joins:** [conflict-map](../checking/conflict-map.md) is derived from it; [schedule-check](../checking/schedule-check.md) and [solver](../finding/solver.md) take it as input.
- **looks-like-but-is-not:** [schedule](schedule.md) (an order of performances, not who is in them).

## If you change this

- **Hits:** `io.py` (`parse_performers` builds it), `conflicts.py`, `validator.py` (`check_schedule`), `solver.py` (`find_schedules`), the table helpers in `app.py`, `tests/test_models.py`, `tests/test_io.py`, `docs/data-model.md`, `docs/api-summary.md`.
- **Does not hit:** `selection.py` (works on schedule numbers, never on performers), `report.py` wording of picks.

## Surfaces

| Surface | Role |
|---|---|
| `cli.py`, `app.py` | read it from `io`, pass it on; never build it |

## See

- Source: `src/performance_scheduling/models.py`
- Spec: `docs/data-model.md`, `docs/input-data.md`
