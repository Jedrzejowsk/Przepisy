---
name: rework
description: Rework an existing book recipe while cooking. /rework <name> copies the recipe exactly as it is in the book into workplace/rework/<slug>.md; later edits go into that file; when its status is "rework accepted" it is injected back into the book. Use when the user types /rework, asks to change a recipe file in workplace/rework/ during cooking, or marks a rework accepted.
---

# Rework

Project-local skill (Przepisy only; **Brain: no**, never synced).
Book: `/Users/grze/Desktop/Repos/Przepisy/workplace/source/przepisnik.md`. Folder: `workplace/rework/`.
Rules: `CLAUDE.md`, `lesson-learnt.md` Part B.

## File format
```
<!-- rework
status: w trakcie
recipe: <exact "## " heading from the book>
started: <date>
-->
<the recipe, from its "## " line up to (not including) the next "## ", "# " or "---">
<!-- koniec przepisu -->

## Zmiany i notatki z gotowania
| Data | Zmiana | Dlaczego / obserwacja |
|---|---|---|
```
The text between the header comment and `<!-- koniec przepisu -->` is what goes back into the book. Everything after the marker stays out.

## A. `/rework <name>`: start
1. Find the recipe: `<name>` matches a `## ` heading (case-insensitive substring, Polish letters allowed). If there are several matches or none, list the candidates and wait.
2. If `workplace/rework/<slug>.md` already exists, open it instead of overwriting it.
3. Copy the recipe **byte-exact** with a script, not by retyping. Check it: the extracted block must be equal to the book's block (`diff` → empty).
4. Snapshot the same block to `archive/rework/<slug>-<date>-original.md`. This is the base for the conflict check in C.
5. File name: the heading's slug, lowercase, hyphens, no Polish letters (`marynata-nocna-do-miesa.md`).

## B. During cooking
- The user may edit the file by hand. When asked by prompt, edit only the recipe part, in book format (en dashes, `·` separated groups, numbered steps, `**Uwagi:**`).
- Add a row to **Zmiany i notatki** for every change (the user's words for the why).
- Never add anything the user didn't say or confirm. Proposals go to chat first.

## C. Inject: status `rework accepted`
Triggered when the user sets the status by hand or asks. `/prime` lists files with this status.
1. **Conflict check:** the book's current block must still equal the archived original. If the book changed meanwhile, show both versions and wait.
2. Back up the book: `cp -n przepisnik.md ../../archive/przepisnik-<date>-v<N>.md` (next free N).
3. Replace the block in the book with the recipe part of the rework file (by script, exact).
4. If the heading changed, update its slug in every `](#…)` link and in **Spis treści**.
5. Show a table of what changed (numbers/units compared old vs new, steps added/removed). This is the user's review before the build.
6. Rebuild and verify:
   ```bash
   cd /Users/grze/Desktop/Repos/Przepisy/workplace/ksiazka && python3 md2tex.py && latexmk -interaction=nonstopmode przepisnik.tex
   ```
   Check the log for overfull boxes, scan for spill-over pages (≤5 text lines) with `pdftotext`, and render the changed pages and look at them.
7. Update the wiki pages that cite changed numbers (concept pages, source page); append `## [<date>] ingest | rework accepted: <title>` to `wiki/log.md`.
8. Move the rework file to `archive/rework/<slug>-<date>.md` (never delete).
9. Report: action | result | how it is now. Don't commit unless asked.
