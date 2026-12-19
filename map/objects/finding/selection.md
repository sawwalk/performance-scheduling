---
type: object
cluster: finding
universe: live
status: verified
entity: src/performance_scheduling/selection.py
---

# Selection - "which schedules" as typed text

Turns `1-3,7,20-22` or `all` into a `Selection`, and picks the chosen schedules out of the finder's numbered list.

## Why this shape

It lives in the shared layer because both the command line and the page need the same rules and must not import each other (D17, D19, D46). A selection is stored as joined ranges so `1-1000000` is tiny. An explicit pick longer than the limit is refused, not silently shortened (D19).

## Shape

- `parse_selection` (`selection.py:101`), `selection_from_numbers` (`:153`), `schedules_to_request` (`:158`), `next_pick` (`:169`), `apply_selection` -> `Picked` (`:191`).
- `Selection(ranges, select_all)` supports `in` and `count` (`None` for "all").
- Errors are `InputError`s with example text.

Citations: `src/performance_scheduling/selection.py:41`, `selection.py:101`, `selection.py:158`, `selection.py:191`

## Connected to

- **owns:** the pick syntax (`1-5`, `6-10`, `1,4,9`, `1-3,7,20-22`, `all`).
- **owned-by:** imports only `models`.
- **joins:** reads [solver](solver.md) results (`FinderResult`); feeds file names in [file-io](../data/file-io.md) (`schedules_file_name`).
- **looks-like-but-is-not:** [pins](../data/pins.md).

## If you change this

- **Hits:** `cli.py` (`--pick`, `--limit`, next-batch command), `app.py` pick field, `docs/error-messages.md`, `tests/test_selection.py`, `docs/schedule-finder.md`, decisions D17/D19.
- **Does not hit:** `solver.py` (it only receives a count to produce), `validator.py`.

## Surfaces

| Surface | Role |
|---|---|
| finder CLI, "Find schedules" tab | parse and apply |

## See

- Source: `src/performance_scheduling/selection.py`
