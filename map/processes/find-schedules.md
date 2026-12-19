---
type: process
status: verified
consumes: [../objects/data/performer-data.md, ../objects/data/pins.md]
produces: [../objects/data/schedule.md]
---

# find-schedules - list valid running orders, or say why there are none

The schedule finder's movement, shared by the command and the page.

## Input -> Movement -> Output

Input is a performer CSV plus gap, breaks, optional pins, seed, how many to list and a time limit. Everything is pre-checked, then CP-SAT lists schedules, each is cross-checked with the checker, and the chosen ones are picked by number. Output is a side-by-side schedules CSV (never overwriting) or an explanation of why there are none.

## Why this shape

The output file name is checked **before** the search so a clash is reported at once, not after a long wait (`io.check_output_free`, `io.py:685`). "Show more" re-runs the search and skips; there is no bookmark (D33). Asking for one extra schedule is how the tool learns whether more exist.

## Steps

1. Read performers and pins: `io.parse_performers`, `io.parse_pins` (`io.py:217`, `io.py:480`).
2. Parse the pick and work out how many to request: `selection.parse_selection`, `schedules_to_request` (`selection.py:101`, `:158`).
3. Pre-check, search, explain: `solver.find_schedules` (`solver.py:421`).
4. Cross-check every schedule found: `solver._cross_check` (`solver.py:514`).
5. Choose the numbered ones: `selection.apply_selection` (`selection.py:191`).
6. Write: `io.write_schedules` (`io.py:693`), named by `schedules_file_name` (`io.py:669`); print the next-batch command only if more exist (`cli.py:331`).

## If you change this

- **Hits:** [solver](../objects/finding/solver.md), [selection](../objects/finding/selection.md), [pins](../objects/data/pins.md), [file-io](../objects/data/file-io.md), the finder in [cli](../objects/surfaces/cli.md) and [app](../objects/surfaces/app.md), the numbering users rely on.
- **Does not hit:** the checker's rule (only called).

## Surfaces

| Surface | Role |
|---|---|
| `schedule-finder`, "Find schedules" tab | run it |

## See

- Objects: [solver](../objects/finding/solver.md), [selection](../objects/finding/selection.md)
- Source: `src/performance_scheduling/solver.py`
