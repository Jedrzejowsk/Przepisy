---
name: ingest
description: Ingest a source document (a recipe, cookbook chapter, PDF, note or article) into the wiki. Write a source summary page, create or update concept pages, update index.md and log.md. Use when the user types /ingest <path>.
disable-model-invocation: true
---

# Ingest

Wiki root: `/Users/grze/Desktop/Repos/Przepisy/wiki/`. Rules: `/Users/grze/Desktop/Repos/Przepisy/CLAUDE.md`.

**Raw sources are read-only.** Never modify, move, rename or commit the input
file. Write only inside `wiki/`.

## Steps (one source per run; a directory or a list = an explicit batch)
1. Read `wiki/index.md`, then read the source in full (PDFs over 10 pages
   in chunks of up to 20 pages). Look at the key figures and tables, not
   only the text.
2. Tell the user the 3–5 main takeaways in a short table and ask whether
   anything should be emphasised or skipped. For "batch" or
   "no discussion", skip the question.
3. Write `wiki/sources/<FirstAuthor>_<Year>_<short-slug>.md` (use the real
   first author, not the filename) with:
   - frontmatter: `title`, `authors`, `year`, `doi`/`arxiv`/`url` (only if
     they appear in the source), `raw_path`, `ingested`
   - **Summary** (5–10 lines)
   - **Key numbers**: a table of quantity | value ± unc | where (page,
     table or equation). Values must be copied from the source, never from
     memory.
   - **Methods / techniques used**
   - **Relevance to this project**
   - **Links**: the `[[concept]]` pages it feeds
4. For each concept the source substantially covers, create or update
   `wiki/concepts/<concept-slug>.md`: definition, how this source treats
   it, any contradiction with other sources (flag it as
   `> ⚠️ Contradiction:`), and backlinks. A single source typically touches
   3–10 pages.
5. Update `wiki/index.md`: add or refresh one line per page you touched.
6. Append to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <title>` plus one
   line listing the pages you touched.
7. Reply with a table: page | created/updated | one-line note. Don't commit;
   `/collapse` does that.

**Batch tip:** for several large sources, use ~3 parallel read-only reader
subagents grouped by topic. They return drafts, and the main session writes
the pages.
