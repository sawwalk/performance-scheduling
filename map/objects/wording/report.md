---
type: object
cluster: wording
universe: live
status: verified
entity: src/performance_scheduling/report.py
---

# report - the words, shared by the command line and the page

Turns check results and finder results into plain-language text and CSV text. Returns strings and data; never prints.

## Why this shape

Wording lives in the shared layer so the commands and the page **cannot disagree** (D26, D46). The tests that check wording are exact on purpose, so a rewording is a deliberate, visible change.

## Shape

- Checker output: `group_violations` (clashing pairs first, then who is affected), `describe_pair`, `format_check`, `overview_rows`, `format_overview`, `format_totals`, `format_violations_csv`; long issue lists cut at `MAX_ISSUES_SHOWN = 20`.
- Finder output: `format_found`, `format_written`, `format_availability`, `format_missing`, `format_larger_gap_prompt` (a plain invitation, nothing is checked; D14, D16), `no_schedules_heading`, `format_no_schedules`.
- `CSV_COLUMNS` fixes the violations CSV layout.

Citations: `src/performance_scheduling/report.py:27`, `report.py:62`, `report.py:112`, `report.py:208`, `report.py:236`, `report.py:284`

## Connected to

- **owns:** the sentences organisers read.
- **owned-by:** imports only `models` (so it sits beside `validator`, not after it).
- **joins:** reads [schedule-check](../checking/schedule-check.md) results and [solver](../finding/solver.md) results; sentences are catalogued in [message-catalogue](message-catalogue.md).
- **looks-like-but-is-not:** [issue](issue.md) (the data; this is the formatting).

## If you change this

- **Hits:** `cli.py` and `app.py` output, `tests/test_report.py`, `tests/test_cli.py`, `tests/test_app.py` (exact wording), `docs/error-messages.md` (via the catalogue check), `docs/schedule-checker.md`, `docs/schedule-finder.md`, screenshots in `docs/images/` and `docs/user-guide.md` if the visible text changes.
- **Does not hit:** `validator.py` and `solver.py` logic (their own messages live in those files).

## Surfaces

| Surface | Role |
|---|---|
| CLI, page | read |

## See

- Source: `src/performance_scheduling/report.py`
