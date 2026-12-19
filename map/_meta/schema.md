# schema - the card types and statuses

## Types (closed set)

| `type:` | Where | Template |
|---|---|---|
| `object` | `objects/<cluster>/<slug>.md` | [../_templates/object.md](../_templates/object.md) |
| `process` | `processes/<slug>.md` | [../_templates/process.md](../_templates/process.md) |

## Frontmatter

- `cluster:` one of `data`, `checking`, `finding`, `wording`, `surfaces`
- `universe:` `live`, `leftover` or `ghost`
- `status:` `stub` (frontmatter only), `verified` (has a date, a source revision and citations) or `stale`
- `entity:` the owning file, relative to the repo root

## Rules

- File names are kebab-case slugs.
- Hits / Does not hit are first-order only, and "Does not hit" names the obvious wrong neighbour.
- Verified here means: checked against the source in the uploaded zip on 2026-12-19 (no git history was available, so there is no commit id).
- `_index.md` files are generated: `python -I map/_tools/index.py map/objects/<cluster>`.
