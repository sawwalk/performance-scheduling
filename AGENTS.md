# performance-scheduling - agent entry

Two tools for a dance-show organiser: a **schedule checker** (tests a running order) and a **schedule finder** (finds running orders with pins and breaks), used from the command line or a local Streamlit page. Say "schedule checker" and "schedule finder", never "Tool 1 / Tool 2". British spelling.

## Where things live

| Path | What it holds |
|---|---|
| `src/performance_scheduling/` | the app (code layers: `models <- io, conflicts, selection, report <- validator <- solver <- cli, app`) |
| `tests/` | one test file per module; wording tests are exact on purpose |
| `scripts/` | developer tools (API summary, message catalogue check) |
| `docs/` | the as-built spec and the decision log; start at [docs/project-brief.md](docs/project-brief.md) |
| `data/examples/` | synthetic CSVs only; real data lives in `data/private/` and is never opened |
| `_archive/` | files kept but not in use; ignore them |
| `map/` | the system map: what each part is and what else moves if you change it |

## Route by task

| If you are | Go to |
|---|---|
| new here, or need the rules and the handover | [docs/project-brief.md](docs/project-brief.md), then [docs/task-plan.md](docs/task-plan.md) section 0 |
| asking "what is X?" or "what does changing X hit?" | [map/AGENTS.md](map/AGENTS.md) |
| changing a user-facing message | [map/processes/add-a-message.md](map/processes/add-a-message.md) |
| changing a public function or class name | [map/processes/regenerate-api-summary.md](map/processes/regenerate-api-summary.md) |
| using the tools as an organiser | [docs/user-guide.md](docs/user-guide.md) |

## Rules that always apply

1. Never open real performer data (`data/private/`); use `data/examples/`.
2. Record every decision as the next D-number in [docs/design-decisions.md](docs/design-decisions.md) (take the number after the last row of the table; the handover in `task-plan.md` is stale).
3. Finish a change with `pytest` and `ruff check src tests scripts`.

Do not load `docs/video_tutorials/` (23 MB) or `docs/images/`.
