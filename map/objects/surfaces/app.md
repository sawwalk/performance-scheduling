---
type: object
cluster: surfaces
universe: live
status: verified
entity: src/performance_scheduling/app.py
---

# app - the Streamlit page

Two tabs, "Find schedules" and "Check a schedule", over the shared layer (`app.py:850`).

## Why this shape

A thin page for non-technical organisers (D3, D48). It is **the only file that imports Streamlit**, never imports `cli`, keeps data in memory only, shows no tracebacks and runs on one computer (D49, D53). The "Check a schedule" tab recomputes its result on every run and stores nothing in `st.session_state` (D55). Results go stale when a setting changes (D56).

## Shape

- Imports from `io`, `models`, `report`, `selection`, `solver`, `validator` (`app.py:23`-`74`), plus `pandas` and `streamlit`.
- Example file: `data/examples/tiny_feasible.csv` located relative to the package (`app.py:79`), so the page only works from a checkout.
- Widget wording is constants at the top (`*_LABEL`, `*_HELP`); those are not catalogued messages, but `st.error`/`st.warning`/`_show_problem` text is.

Citations: `src/performance_scheduling/app.py:14`, `app.py:79`, `app.py:168`, `app.py:638`, `app.py:850`

## Connected to

- **owns:** page layout and session state.
- **owned-by:** top of the import chain.
- **joins:** same shared layer as [cli](cli.md); started by [launcher](launcher.md).
- **looks-like-but-is-not:** [cli](cli.md).

## If you change this

- **Hits:** `tests/test_app.py`, `tests/test_ui_helpers.py` (Streamlit `AppTest`), `docs/ui-design.md` (including the manual browser checklist, section 11), `docs/user-guide.md` and `docs/images/` screenshots, `docs/error-messages.md` for new messages.
- **Does not hit:** `cli.py`, `validator.py`, `solver.py`.

## Surfaces

| Surface | Role |
|---|---|
| organiser in a browser on the same computer | uses |

## See

- Source: `src/performance_scheduling/app.py`
- Spec: `docs/ui-design.md`
