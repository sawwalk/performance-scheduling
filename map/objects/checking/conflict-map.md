---
type: object
cluster: checking
universe: live
status: verified
entity: src/performance_scheduling/conflicts.py
---

# ConflictMap - which performances clash, and who causes it

Two performances conflict when at least one performer is in both. Built once from `PerformerData` by `build_conflict_map`.

## Why this shape

One map holds two views of the same facts so the two tools never disagree: `shared` (pair -> shared performers, for naming a performer in a message) and `neighbours` (performance -> clashing performances, for fast "is this placement allowed?" tests in the finder). Every performance appears in `neighbours`, even with an empty set, so callers never handle a missing entry.

## Shape

- `shared: Mapping[frozenset[str], frozenset[str]]`, `neighbours: Mapping[str, frozenset[str]]`, helpers `conflict(a, b)` and `shared_performers(a, b)`.
- `build_conflict_map` goes performer by performer and records each pair of that performer's performances.

Citations: `src/performance_scheduling/models.py:108`, `src/performance_scheduling/conflicts.py:19`

## Connected to

- **owns:** nothing.
- **owned-by:** derived from [performer-data](../data/performer-data.md).
- **joins:** used by [solver](../finding/solver.md) (the clash-group and pinned-clash pre-checks, and the order in which the model is built; the capacity pre-check does not use it).
- **looks-like-but-is-not:** [schedule-check](schedule-check.md): `check_schedule` does **not** use this map; it walks each performer's performances directly (`validator.py:100`).

## If you change this

- **Hits:** `solver.py` (imports `build_conflict_map`), `tests/test_conflicts.py`, `tests/test_solver.py`, `docs/data-model.md`.
- **Does not hit:** `validator.py`, `report.py`, `io.py`.

## Surfaces

| Surface | Role |
|---|---|
| finder only | reads |

## See

- Source: `src/performance_scheduling/conflicts.py`
