---
type: object
cluster: wording
universe: live
status: verified
entity: docs/error-messages.md
---

# message-catalogue - every message the tools can show

`docs/error-messages.md` lists each user-facing message, what it means and what to do. It is **kept true by a script and a test**, so a message without a row fails the build.

## Why this shape

The catalogue is checked against the code with `ast`, importing nothing from the package (so it never loads OR-Tools or Streamlit), which means it cannot drift. Placeholders in f-strings count as `…`.

## Shape

- Check: `python scripts/list_messages.py --check` (also prints with no flag). Today it reports all 136 messages are catalogued.
- Test: `tests/test_error_messages.py` runs the same check.
- What counts as a message is defined in the docstring at the top of `scripts/list_messages.py` (calls like `Issue(...)`, `InputError(...)`, `st.error(...)`, module constants such as `UNEXPECTED_PROBLEM`, text in `MESSAGE_FUNCTIONS`; not widget labels, docstrings or `--help`).

Citations: `scripts/list_messages.py:1`, `tests/test_error_messages.py:1`

## Connected to

- **owns:** the rule "a new message needs a catalogue row" (task-plan section 0, rule 1).
- **owned-by:** `docs/error-messages.md` (human-written rows), `scripts/list_messages.py` (the check).
- **joins:** reads every module under `src/performance_scheduling/`.
- **looks-like-but-is-not:** `_archive/test_error_messages.py`, a **ghost** older copy (archived 2026-12-19) that imported a module that does not exist.

## If you change this

- **Hits:** any added or reworded message in `io`, `validator`, `solver`, `selection`, `report`, `cli`, `app`; `tests/test_error_messages.py`; `docs/error-messages.md`.
- **Does not hit:** widget labels (`*_LABEL`, `*_HELP`, `*_HEADING`), docstrings, `--help` text.

## Surfaces

| Surface | Role |
|---|---|
| developers and the test suite | run the check |

## See

- Source: `scripts/list_messages.py`, `docs/error-messages.md`
- Process: [add-a-message](../../processes/add-a-message.md)
