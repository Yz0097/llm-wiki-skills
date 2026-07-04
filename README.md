# LLM Wiki — Claude Code Skills

Two Claude Code skills that turn your notes into a growing, interlinked wiki — maintained by an LLM. You write in `sources/`, the LLM reads and writes structured pages in `llm-wiki/`. Every time you add a source or ask a question, the wiki gets richer instead of starting from scratch. Based on the [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f#llm-wiki) pattern by Andrej Karpathy.

## Setup

**1. Clone this repo.**

**2. Open two windows:**

- **Obsidian** — open the cloned folder as a vault. This is where you browse, write source notes, and see the wiki grow.
- **Terminal** — `cd` into the folder and run `claude`. Then say:

  ```
  init the wiki
  ```

  Claude reads `CLAUDE.md`, loads the skills, and creates `llm-wiki/index.md` and `llm-wiki/log.md`. You're ready to go.

**3. Write your first source note** in `sources/` (use `template/wiki-source.md` as a starting point), then say `ingest sources/your-note.md`.

**4. Run `lint` once in a while** to keep the wiki healthy.

## What's in this repo

| File | Role |
|------|------|
| `.claude/skills/wiki-maintain/SKILL.md` | Ingest sources + lint health-checks |
| `.claude/skills/wiki-query/SKILL.md` | Search the wiki + synthesize answers |
| `template/wiki-page.md` | Template for concept/entity pages |
| `template/source.md` | Template for your source notes |
| `CLAUDE.md` | Project instructions for Claude Code |

## The two skills

### `wiki-maintain` — ingest & lint

**Ingest** follows a 7-step pipeline that turns a source note into structured, interlinked wiki pages:

1. **Read** the source from `sources/`
2. **Surface** what was found — ask which concepts to emphasize
3. **Write** wiki pages — one distinct concept per page (split by default)
4. **Flag contradictions** with existing pages
5. **Add backlinks** from the source to new wiki pages
6. **Update the index** (`llm-wiki/index.md`)
7. **Append to the log** (`llm-wiki/log.md`)

**Lint** runs 7 health-checks across the wiki:

| # | Check | What it catches |
|---|-------|-----------------|
| 1 | Contradictions | Two pages asserting conflicting facts |
| 2 | Orphans | Pages with zero inbound links |
| 3 | Missing pages | Wikilinks pointing to non-existent files |
| 4 | Stale claims | Older claims contradicted by newer sources |
| 5 | Index drift | Pages on disk but missing from the index |
| 6 | Dead-end pages | Pages with zero outbound wikilinks |
| 7 | Hub backlinks | Hub pages missing inbound links from their sub-pages |

Reports findings grouped by severity — never auto-fixes without approval.

### `wiki-query` — search & synthesize

1. Reads `llm-wiki/index.md` to find relevant pages
2. Drills into 3-5 candidate pages
3. Synthesizes an answer with wikilink citations
4. Offers to file substantive answers back as new wiki pages (so good answers don't disappear into chat history)

Matches answer format to question type: single-page summaries, side-by-side comparisons, connection-path syntheses, or coverage maps.

## How the pattern works

```
You write in sources/  →  LLM reads  →  LLM writes in llm-wiki/
                                               ↓
                                     index.md + log.md kept current
```

- **`sources/`** — your words. You write notes here after digesting material. The LLM reads but only edits when you ask (or to add backlinks after ingest).
- **`llm-wiki/`** — the LLM's words. Structured, interlinked wiki pages. The LLM writes and maintains them.
- **`index.md`** — a content catalog organized by category (Entities, Concepts, Sources, Topics, Comparisons). Read first on every operation.
- **`log.md`** — an append-only chronological record of every operation. Parseable with `grep`.

## Daily use

| Say this | To get this |
|----------|-------------|
| `ingest sources/foo.md` | Process a source into wiki pages |
| `lint` | Health-check the wiki |
| `query what is X?` | Search and synthesize an answer |
| `update llm-wiki/Page.md` | Improve an existing page |

## Design rules

**Split by default.** One distinct concept per page. Small pages are easier to read, query, and link to. If a source has natural grouping, create a hub page + individual sub-pages. Only merge when two concepts are trivially inseparable. Ask only about **emphasis** (which concepts to go deeper on), never "should I split?" — the answer is always yes.

**The boundary.** The LLM touches `sources/` in only two cases: you explicitly ask for an edit, or it adds backlinks after ingest (so you can see what was extracted). This keeps your thinking separate from the LLM's organization.

**Knowledge compounds.** Every source you ingest and every question you ask makes the wiki richer. The LLM reads the index, finds relevant pages, and builds on what's already there — cross-references stick around, contradictions get flagged, and nothing is lost between sessions.

## Reference

- [LLM Wiki — Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f#llm-wiki) — the original gist
- [Claude Code](https://claude.ai/code) — the LLM agent that powers the wiki
- [Obsidian](https://obsidian.md) — recommended IDE for browsing the vault
