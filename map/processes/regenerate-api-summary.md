---
type: process
status: verified
consumes: []
produces: []
---

# regenerate-api-summary - keep docs/api-summary.md true

`docs/api-summary.md` lists every public function, container, exception and constant. It is generated, so never hand-edit it.

## Input -> Movement -> Output

Input is the installed package. `scripts/make_api_summary.py` reads the modules and prints signatures with the first docstring line. Output is the new `docs/api-summary.md`.

## Why this shape

It is meant to be attached to a chat **instead of** the source files, so a stale summary misleads every later session. No test guards it, so the rule is a habit: regenerate after any public-name change (`docs/task-plan.md` section 0, rule 2).

## Steps

1. Install the package from the project folder: `pip install -e ".[dev]"`.
2. Run `python scripts/make_api_summary.py > docs/api-summary.md` (`scripts/make_api_summary.py:1`).
3. Skim the diff: only the names you changed should move. Note the script covers `models`, `io`, `conflicts`, `selection`, `report`, `validator`, `solver` and `cli`, not `app.py` (`scripts/make_api_summary.py:23`).

## If you change this

- **Hits:** `docs/api-summary.md`, and `docs/project-brief.md`, which tells readers to use it.
- **Does not hit:** the code and the tests.

## Surfaces

| Surface | Role |
|---|---|
| developers and chat sessions | read the output |

## See

- Source: `scripts/make_api_summary.py`
