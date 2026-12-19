---
type: object
cluster: wording
universe: live
status: verified
entity: src/performance_scheduling/models.py
---

# Issue - one problem or warning

`Issue(severity, message, row)`: the unit of "something to tell the organiser". `Severity` is `ERROR` (input unusable, processing stops) or `WARNING` (usable, but worth saying). `InputError` is the exception that carries **every** issue found, not just the first.

## Why this shape

Reporting all problems at once saves the organiser repeated fix-and-retry loops. `row` is the spreadsheet row as the organiser sees it (header is row 1), or `None` for the whole file.

## Shape

- `Issue.__str__` prints `ERROR: row N: message`.
- Readers and the solver return or raise `Issue`s; `report.py` and the page format them.

Citations: `src/performance_scheduling/models.py:34`, `models.py:42`, `models.py:56`

## Connected to

- **owns:** nothing.
- **owned-by:** created in [file-io](../data/file-io.md), [schedule-check](../checking/schedule-check.md), [solver](../finding/solver.md), [selection](../finding/selection.md).
- **joins:** rendered by [report](report.md); every message text is listed in the [message-catalogue](message-catalogue.md).
- **looks-like-but-is-not:** `Violation` (a spacing breach in a *valid-shaped* schedule, not an input problem).

## If you change this

- **Hits:** every module that makes or prints issues (`io`, `validator`, `solver`, `selection`, `report`, `cli`, `app`), `tests/test_models.py`.
- **Does not hit:** `conflicts.py`.

## Surfaces

| Surface | Role |
|---|---|
| CLI prints them; page shows them in boxes | reads |

## See

- Source: `src/performance_scheduling/models.py`
