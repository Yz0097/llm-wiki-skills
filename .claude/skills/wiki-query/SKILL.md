---
name: wiki-query
description: Search and synthesize answers from the LLM Wiki. Covers finding relevant pages, cross-referencing, citing sources, and filing valuable answers back as new pages.
---

# wiki-query

Read this, then execute. Use alongside `wiki-maintain` for the full picture of index.md and log.md conventions.

## How to Query

### 1. Read the index

Start with `llm-wiki/index.md`. It catalogs every page by category (Entities, Concepts, Sources, Topics, Comparisons) with one-line summaries. Scan the relevant sections to identify candidate pages.

If the index doesn't have enough, fall back to:
- Grep for keywords across `llm-wiki/` and `sources/`
- Suggest that the user find a new source to fill the gap

### 2. Read the candidate pages

Drill into the pages identified in step 1. Don't read everything — the index's one-liners should narrow you to 3-5 pages. Read those fully.

### 3. Synthesize

Answer the question by synthesizing across pages. Rules:

- **Cite everything.** Every claim that comes from a wiki page gets a wikilink: `([[llm-wiki/page-name]])`. Every claim from a source gets: `([[sources/article]])`.
- **Surface contradictions.** If two pages disagree, say so — don't pick one silently.
- **Be precise about gaps.** If the wiki doesn't cover part of the question, say what's missing and what source would help.

### 4. Offer to file the answer

If the answer is substantive — a comparison, analysis, or connection not already in the wiki — offer to file it:

> "This is worth keeping. File it as `llm-wiki/...`?"

If the user says yes:
- Write the page in `llm-wiki/` (follow frontmatter: `description` + `created`)
- Add it to `llm-wiki/index.md` under the appropriate section
- Append to `llm-wiki/log.md`: `## [date] query | <page created>`

This is how the wiki compounds — good answers don't disappear into chat history.

## Answer Formats

Match the format to the question:

| Question type | Format |
|---------------|--------|
| "What is X?" | Single-page summary with citations |
| "Compare X and Y" | Side-by-side table or contrast page |
| "How does X relate to Y?" | Narrative synthesis with wikilinks showing the connection path |
| "What does the wiki say about X?" | Summary of all relevant pages, noting coverage and gaps |

## Cross-Referencing in Answers

- `[[llm-wiki/page-name]]` — link to a wiki page
- `[[llm-wiki/page-name|display text]]` — link with custom text
- `([[sources/article]])` — inline parenthetical citation to a source
- `[[llm-wiki/page-name#header]]` — link to a specific section (if you know the heading)

## When the Wiki Doesn't Have Enough

1. Say what you found and what's missing
2. Suggest a source that would fill the gap (web search, a paper, an article)
3. Offer to help the user write a source note for it
