---
type: object
cluster: data
universe: live
status: verified
entity: src/performance_scheduling/models.py
---

# Pins - items fixed to slots

The finder's fixed positions: slot number (from 1) -> a performance key or `BREAK`. `PinLoad` wraps pins read from a file.

## Why this shape

Pins are *claims*, not checked facts: nothing in `Pins` verifies them against a show. The finder's pre-checks do that, so an impossible pin produces an explanation instead of a crash (D34, D40). Numbering from 1 matches how organisers count (D10).

## Shape

- `slots: Mapping[int, str]`, `display_names`, derived `break_positions` and `performance_positions`.
- The file reader refuses a position or a performance used twice (D36).

Citations: `src/performance_scheduling/models.py:180`, `models.py:206`, `src/performance_scheduling/io.py:480`

## Connected to

- **owns:** nothing.
- **owned-by:** read by `io.parse_pins`; on the page, built in a sheet of cells in `app.py` (D68).
- **joins:** consumed by [solver](../finding/solver.md) (`_pin_problems`, `_pinned_clash_problems`, `_build_model`).
- **looks-like-but-is-not:** a "pick" in [selection](../finding/selection.md) (which found schedules to write).

## If you change this

- **Hits:** `io.parse_pins`, `solver.py` pre-checks and model, `app.py` pin cells and "These cannot all be kept" box, `cli.py` `--fixed` option (`cli.py:375`), `tests/test_io.py`, `tests/test_solver.py`, `docs/schedule-finder.md`.
- **Does not hit:** `validator.py` (the checker never sees pins; the finder cross-checks that pins are honoured itself in `solver._cross_check`).

## Surfaces

| Surface | Role |
|---|---|
| finder CLI | reads a pins file (`--fixed`) |
| page | builds pins in memory |

## See

- Source: `src/performance_scheduling/models.py`
