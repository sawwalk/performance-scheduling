---
type: process
status: verified
consumes: [../objects/data/performer-data.md, ../objects/data/schedule.md]
produces: [../objects/checking/schedule-check.md]
---

# check-a-schedule - test a running order against the gap rule

The schedule checker's movement, the same on the command line and in the page.

## Input -> Movement -> Output

Input is a performer CSV, a schedule CSV (one running order or several side by side) and a gap `k`. The files are read and cleaned, then each schedule is checked for structure and then spacing. Output is one `ScheduleCheck` per schedule, shown as sentences, an overview table and optionally a violations CSV.

## Why this shape

Structure is checked before spacing, so a file with a missing or misspelt performance gets a precise problem rather than a wrong spacing report. Reading never judges contents (D22): the checker owns every verdict.

## Steps

1. Read and clean performers: `io.parse_performers` (`src/performance_scheduling/io.py:217`).
2. Read schedules: `io.parse_schedules` (`io.py:331`); checks columns and positions only.
3. Check each schedule: `validator.check_schedules` (`validator.py:157`) -> `check_schedule` (`validator.py:100`).
4. Format: `report.format_check` / `format_overview` (`report.py:112`, `report.py:177`); optional CSV `format_violations_csv` (`report.py:208`).
5. Exit code on the CLI: `0` valid, `1` invalid, `2` input problem (`cli.py:230`).

## If you change this

- **Hits:** the gap rule ([schedule-check](../objects/checking/schedule-check.md)), the reports ([report](../objects/wording/report.md)), the exit codes in [cli](../objects/surfaces/cli.md), the "Check a schedule" tab in [app](../objects/surfaces/app.md).
- **Does not hit:** the finder's search, except that it calls the same check (`solver._cross_check`).

## Surfaces

| Surface | Role |
|---|---|
| `schedule-checker`, "Check a schedule" tab | run it |

## See

- Objects: [schedule-check](../objects/checking/schedule-check.md), [file-io](../objects/data/file-io.md), [report](../objects/wording/report.md)
- Source: `src/performance_scheduling/validator.py`
