---
name: wiki-maintain
description: Ingest sources into the LLM Wiki and run lint health-checks. Covers the full ingest pipeline (read → discuss → write → backlink → index → log) and the 7 lint checks.
---

# wiki-maintain

This skill is the canonical reference for all wiki operations — read it, then execute.

## Layout

```
sources/    — user-owned. LLM touches only when: (a) user asks for an edit, (b) adding backlinks
llm-wiki/   — LLM-owned. Flat: all wiki pages + index.md + log.md
```

## Index & Log

**index.md** (`llm-wiki/index.md`) — content catalog. Sections: Entities, Concepts, Sources (table with Page/Type/Author/Date Ingested), Topics, Comparisons. Read first on every operation. Update after every ingest.

**log.md** (`llm-wiki/log.md`) — append-only chronological record. Format:
```
## [YYYY-MM-DD] <op> | <desc>
- What happened, pages touched: [[page]]
```
Ops: `init`, `ingest`, `query`, `lint`, `update`. Never edit past entries. Grep: `grep "^## \[" log.md | tail -5`.

## Frontmatter

Every page: `description` (one-line) + `created` (YYYY-MM-DD). Source notes add `author`, `source-type`, `url`.

## Ingest

### Granularity

**Split by default.** One distinct concept/effect/claim per page. Small pages are easier to read, query, and link to. If a source has natural grouping, create a hub + individual pages. Only merge when two concepts are trivially inseparable.

Ask only about **emphasis** (which concepts go deeper), never "should I split?" — the answer is always yes.

### Steps

1. **Read** the source from `sources/`
2. **Surface** what you found — ask only which concepts to emphasize
3. **Write** wiki pages in `llm-wiki/` — one per concept. For groups: hub + individual pages.
4. **Flag contradictions** — `> [!warning] Contradiction` where source conflicts with existing pages
5. **Add backlinks** — append to `## Connected Wiki Pages` at the bottom of the source note:
   ```
   > [[llm-wiki/page-name|specific-concept]]
   ```
   Alias names the concept extracted, not just the page title. One backlink per concept. Create the section if missing.
6. **Update index** — add/update rows in the Sources table and every relevant section (Concepts, Entities, Comparisons)
7. **Append to log** — `## [date] ingest | <source title>`

### Cross-Referencing

- `[[llm-wiki/page-name]]` for wiki links; `([[sources/article]])` for inline citations
- Every wiki page ends with `## References`
- A hub page links to its sub-pages; every sub-page links back to its hub

## Query

1. Read `llm-wiki/index.md` → identify relevant pages → read them
2. Synthesize answer with `[[wikilink]]` citations
3. Offer to file substantive answers as new pages in `llm-wiki/` (index + log if accepted)

## Lint

Run a health-check. Report grouped by severity — **do not auto-fix.**

### Checks

| # | Check | How |
|---|-------|-----|
| 1 | **Contradictions** | Compare claims across pages. Two pages asserting conflicting facts. |
| 2 | **Orphans** | Search `\[\[page name\]\]` across vault. Zero inbound links (excluding index/log). |
| 3 | **Missing pages** | Scan all wikilinks. `[[llm-wiki/...]]` pointing to a non-existent file. |
| 4 | **Stale claims** | Older source claim contradicted by a newer source. Compare dates. |
| 5 | **Index drift** | Glob `llm-wiki/*.md` vs. index entries. Pages in folder but not index. Exclude index/log. |
| 6 | **Dead-end pages** | Zero outbound wikilinks to other wiki pages. |
| 7 | **Hub backlinks** | Hub pages must have inbound links from their sub-pages. |

### Severity

- **Should fix** — broken links, missing cross-refs within a cluster, index drift, hub with no backlinks
- **Nice to have** — genuinely isolated orphans (no related content yet), missing sub-pages for documented concepts, dead-end pages

### Report Format

Group findings under `## Should fix` and `### Nice to have`. For each: what page, what's missing, and a one-line fix suggestion. End with a `### Clean` section listing what passed.
