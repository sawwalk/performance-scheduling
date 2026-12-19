# map - how to walk it

## Walk

1. Know the noun? Open its card under `objects/<cluster>/`; clusters have a generated `_index.md`.
2. Changing something? Open [effects/CONTEXT.md](effects/CONTEXT.md), find the row, open only the cards it names.
3. Following a movement (a run, a message, a regeneration)? Open `processes/`.
4. Cards are short and cite source. If a card and the code disagree, the code wins: fix the card.

## Universes

| Universe | Meaning | Here |
|---|---|---|
| live | in force; implement against it | everything under `src/performance_scheduling/` |
| leftover | present, not the main path | `notebooks/search_experiment.ipynb` (the experiment behind D29; results are kept in `docs/search-approaches.md`) |
| ghost | filed but not wired; do not implement against | `_archive/test_error_messages.py` (moved out of `src/` on 2026-12-19; see `_archive/README.md`) |

## Name collisions

- "Gap" and `k` and `gap` are the same thing: the fewest slots between two performances that share a performer (`validator.py:100`).
- "Schedule checker" and "schedule finder" are the product names; in code they are `validator.py`/`checker_main` and `solver.py`/`finder_main`.
- A "pick" is a typed choice of schedule numbers (`1-3,7,all`); a "pin" fixes an item to a slot. They are unrelated.
- A break is `BREAK` in `slots`, occupies a slot, and counts as spacing (D1; `models.py:31`).

## Notes

- The package has no `__init__.py` and works as a namespace package; `docs/repo-structure.md` now says so by omission. Add one only if packaging needs it.
- Decision numbers run to D66; the next is D67 (the handover in `docs/task-plan.md` was corrected on 2026-12-19).
