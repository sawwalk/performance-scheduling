# effects - if you are changing X, open these cards

First-order only. If a row and a card disagree, fix the card, then this row.

| If you are changing | Open |
|---|---|
| the gap rule or what "valid" means | [schedule-check](../objects/checking/schedule-check.md), then [solver](../objects/finding/solver.md) (it cross-checks) |
| a performer or schedule field, or the CSV formats | [performer-data](../objects/data/performer-data.md) or [schedule](../objects/data/schedule.md), then [file-io](../objects/data/file-io.md) |
| pins or how they are refused | [pins](../objects/data/pins.md), then [solver](../objects/finding/solver.md) |
| the order or numbering of found schedules, or the OR-Tools version | [solver](../objects/finding/solver.md), [selection](../objects/finding/selection.md) |
| the `--pick` syntax or the limit | [selection](../objects/finding/selection.md), [cli](../objects/surfaces/cli.md) |
| any sentence an organiser reads | [add-a-message](../processes/add-a-message.md), [report](../objects/wording/report.md) |
| a command option or exit code | [cli](../objects/surfaces/cli.md) |
| the page layout or what it stores | [app](../objects/surfaces/app.md); read D48, D49, D53 first |
| how the page starts, or who can reach it | [launcher](../objects/surfaces/launcher.md), then `docs/data-privacy.md` |
| a public function or class name | [regenerate-api-summary](../processes/regenerate-api-summary.md) |
| the order of imports (a new module) | `docs/repo-structure.md` dependency rule; no card owns it |

## What points in from outside

The owner confirmed on 2026-12-19 that nothing outside this repository points into it (no shortcuts, scheduled jobs, other repos or agent configs). If that changes, record each consumer on the card it lands on.
