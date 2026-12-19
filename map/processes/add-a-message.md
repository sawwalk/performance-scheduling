---
type: process
status: verified
consumes: [../objects/wording/message-catalogue.md]
produces: [../objects/wording/message-catalogue.md]
---

# add-a-message - add or reword anything an organiser can read

A change to user-facing text is not done until the catalogue row exists.

## Input -> Movement -> Output

Input is a new or reworded message in the code. The catalogue check lists what the code can say and compares it with `docs/error-messages.md`. Output is a catalogue row and a green check.

## Why this shape

The wording tests are exact on purpose because the command line and the page depend on identical sentences. A message that is not catalogued fails the build instead of being discovered by an organiser.

## Steps

1. Put the wording in the shared layer (`report.py`, `io.py`, `selection.py`), not in `cli.py` or `app.py`, so the two front ends cannot disagree.
2. Run `python scripts/list_messages.py` to see what counts and how it reads.
3. Add a row to `docs/error-messages.md` (what it means, what to do).
4. Run `python scripts/list_messages.py --check` and `pytest tests/test_error_messages.py` (`scripts/list_messages.py:1`, `tests/test_error_messages.py:1`).
5. Update any exact-wording tests in `tests/` that the change touched, and screenshots in `docs/images/` if the visible text changed.
6. Record the decision as the next D-number in `docs/design-decisions.md`.

## If you change this

- **Hits:** [message-catalogue](../objects/wording/message-catalogue.md), [report](../objects/wording/report.md), whichever module owns the message.
- **Does not hit:** widget labels (`*_LABEL`, `*_HELP`, `*_HEADING`), which are not messages.

## Surfaces

| Surface | Role |
|---|---|
| developer, test suite | run the check |

## See

- Objects: [message-catalogue](../objects/wording/message-catalogue.md), [issue](../objects/wording/issue.md)
- Source: `scripts/list_messages.py`
