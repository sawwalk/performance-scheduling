# Pin cells: things to update after the re-design is accepted

The new pins drop-down is built and its tests pass. Do these once you are happy with it in your browser.

## Check in the browser first
Already checked in headless Chromium with `tiny_feasible.csv` and Streamlit 1.66.1: the drop-down stays open
after picks and after a search, each filled cell has a clear (x) button, and the cells form one column with slot numbers on
the left, also on a narrow window.
- [x] With the real show file: long names are readable and the grid is comfortable to use.
- [x] Try it in your own browser, including lowering the breaks with a pin in the last slot.

## Documents
- [x] `ui-design.md` section 4.3: replace the Slot / Item / Add pin / Remove sketch and bullet with the cells.
- [x] `ui-design.md` section 4.5: add the `pins_removed` session key.
- [x] `ui-design.md` section 11: update the manual checklist steps that use the old pin form.
- [x] `user-guide.md`: rewrite the "Pins (optional)" row (cells, clearing, moving, the break limit) and the "pin list" wording in the no-schedule paragraph.
- [x] `design-decisions.md`: add D68 (text below; D67 was already taken) and note that it replaces the form in D54 and D56 (3).
- [x] `project-brief.md`: update the test count, the pins line (D54, D56) and the Streamlit note if the version changes.

## Pictures and video
- [x] Retake `docs/images/find-schedules-tab.png`.
- [ ] Check the walkthrough video in `vids/` for the old pin controls. (Skipped at the owner's request.)

## Text of D68
Pins are a one-column sheet in a drop-down, slot numbers on the left, one row per slot, each a list of valid items. A performance picked in one
cell is not offered in the others. Break is offered only as many times as there are breaks (never with 0).
To move a pin, clear it and pick it again. Lowering the breaks removes pins in slots that no longer exist, and
any pinned breaks over the limit (latest slots first), and the page lists what was removed.
