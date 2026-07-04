# CLAUDE.md

This is an LLM Wiki project. Two skills are available: `wiki-maintain` (ingest + lint) and `wiki-query` (search + synthesize). Read their SKILL.md files on first use — they are the canonical reference for all wiki operations.

## Quick Start

When the user says "init the wiki":
- Create `llm-wiki/index.md` with sections: Entities, Concepts, Sources (table: Page | Type | Author | Date Ingested), Topics, Comparisons
- Create `llm-wiki/log.md` with a single `## [today] init | Wiki created` entry
- Create `sources/` if it doesn't exist
- Report what was set up

## Layout

```
sources/    — user-owned. LLM touches only for backlinks or when asked.
llm-wiki/   — LLM-owned. Wiki pages + index.md + log.md.
template/   — Templater templates for wiki pages and source notes.
```

## The Boundary

The LLM touches `sources/` in only two cases:
1. The user explicitly asks for an edit
2. Adding backlinks after ingest (so the user can see what was extracted)

## Frontmatter

Every page: `description` (one-line) + `created` (YYYY-MM-DD). Source notes add `author`, `source-type`, `url`.

## Split by Default

One distinct concept per page. Ask only about **emphasis**, never "should I split?" — the answer is always yes.
