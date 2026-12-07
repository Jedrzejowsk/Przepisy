---
name: accept
description: Move a finished recipe from workplace/idea/<name>.md into the recipe book, rebuild the PDF and archive the idea file. Use only when the user types /accept <name>.
disable-model-invocation: true
---

# Accept

Project-local skill (Przepisy only; **Brain: no**, never synced).
Book: `/Users/grze/Desktop/Repos/Przepisy/workplace/source/przepisnik.md`. Rules: `CLAUDE.md` and `lesson-learnt.md` Part B.

## 1. Check it is ready
- Read the idea file. At least one row in **Próby**, and the user said it is finished.
- **Only tested content goes in:** what the attempts and the user's statements give.
  Untested proposals and **Inne zastosowania** stay out unless the user confirmed them.
- Gaps (amounts, times, portions) go to the user as a numbered question list; wait.

## 2. Place it
- Pick the chapter. If none fits, propose a new chapter (name and position) and wait.
- Back up first: `cp -n przepisnik.md ../../archive/przepisnik-<date>-v<N>.md` (next free N).

## 3. Write it in book format
- `## <Tytuł>`, then `*<portions · time · use>*` subtitle.
- Ingredient lines `**Grupa:** a · b · c`, then numbered steps (bold lead word allowed), then `**Uwagi:**` notes.
- En dashes only; no AI mentions; nothing beyond the sources. Link base recipes as `[name](#github-slug)` (Polish letters kept).
- Add the recipe to the chapter's line in **Spis treści**.

## 4. Rebuild and verify
```bash
cd /Users/grze/Desktop/Repos/Przepisy/workplace/ksiazka && python3 md2tex.py && latexmk -interaction=nonstopmode przepisnik.tex
```
- md2tex fails on a link to a missing anchor: fix the slug.
- Check the log for overfull boxes; scan for spill-over pages (≤5 text lines) with `pdftotext`; render the new pages and look at them.
- Compare numbers/units between the idea file's final attempt and the book text.

## 5. Close
- Move the idea file to `archive/idea/<name>.md` (never delete).
- Update the recipe count in `wiki/sources/Own-notes_apple-notes-recipes.md` and any concept page the recipe illustrates; append `## [<date>] ingest | accepted: <title>` to `wiki/log.md`.
- Report: action | result | how it is now. Don't commit unless asked.
