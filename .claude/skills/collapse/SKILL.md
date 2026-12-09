---
name: collapse
description: Prepare to close the session. Lint the knowledge base, write every unrecorded correction and lesson into lesson-learnt.md, summarise the session, ask the user for the next session's plan, commit and push the notes repo, and sync general rules to Brain, then clear output.md. Use when the user types /collapse.
disable-model-invocation: true
---

# Collapse

Run before the user closes the window. Nothing learnt this session may be lost.

## 0. Lint the knowledge base (quick pass)
Check `lesson-learnt.md` and `wiki/` for:
- contradictions between entries or pages, and claims that look outdated:
  list them for the user to decide (never assume the newer entry wins)
- orphan wiki pages missing from `index.md`, or with no inbound links
- concepts mentioned often that have no page of their own
- duplicate §0 rows
Fix the trivial problems directly (typos, duplicates, missing index lines).
Contradictions are never trivial: list them in the report for the user. Append
`## [date] lint | <summary>` to `wiki/log.md`.

## 1. Flush lessons
Review the whole conversation. For everything not yet in
`/Users/grze/Desktop/Repos/Przepisy/lesson-learnt.md`, add:
- user corrections and preferences → §0 table (date, correction, apply as)
- environment facts that took effort to find → §0 environment table
- project lessons (failures, fixes, decisions) → the matching Part, citing
  commit hashes where they exist
- questions the user answered with "no change wanted" → a line in the
  matching Part, so the proposal is not made again
- open items left unfinished → the "Open items" list at the end of §0
  (a backlog maintained by Claude; replace the previous list)
Keep entries terse. Don't duplicate existing ones: update them instead.

## 1b. Session summary and the next session's plan
At the end of §0, keep these two blocks, replacing the previous versions:
```
**Last session (YYYY-MM-DD):**
- 2–4 bullets covering *what* was done and *why*: the concept, not the details
  (no file lists or numbers; those can be looked up on request)

**Plan for next session (set by user YYYY-MM-DD):**
1. …
```
- Write the summary yourself from the conversation.
- **Ask the user** what the plan for the next session is. Use AskUserQuestion
  with `multiSelect: true` and 2–4 candidate goals taken from the open items
  and from where this session stopped. The "Other" option lets them type a
  free plan. Always include a **None** option. Record their answer in their own
  terms. Don't invent a plan.
- If the user skips the question, write `_(not set)_`.

Do this before step 2 so that the summary and plan are committed.

## 2. Commit and push the notes repo
```bash
cd /Users/grze/Desktop/Repos/Przepisy && git add -A . && git commit -m "<area>: <short summary>"
```
- Push (`git push`) only if a remote is configured; with no remote, commit
  and skip the push.
- `git add -A .` stages only the workspace (it may be a subfolder of a
  larger repo). Check `git status --short --ignored .` for new files an
  allow-list `.gitignore` would silently drop.
- Check the staged diff holds no personal data.
"collapse" is standing permission to commit and push.
Skip the commit if nothing changed. Skills are in `.claude/skills/`, so they
are committed too.

## 2b. Sync general rules up to Brain
1. **Candidates:** `git -C /Users/grze/Desktop/Repos/Przepisy/Brain pull -q`, then scan all of §0,
   `CLAUDE.md` and `.claude/skills/` (not only this session's changes) for
   rules that are **general** (they would help an unrelated project) and are
   not yet in `/Users/grze/Desktop/Repos/Przepisy/Brain/set-up-prompt.md`. Skip rows whose "Apply as" cell
   is tagged `Brain: no` or `Brain: synced`. If none are left, skip this step.
2. **Ask once:** a numbered table (# | rule, rewritten domain-free | where
   it goes in the template | recommendation); the user answers with item
   numbers. **Conflicts** with rules already in Brain get their own rows
   showing both versions: the user decides, never the date.
3. **Accepted items go in automatically**, without asking again: merge each
   following the "Maintenance contract" (no domain content, placeholders
   kept, no duplicates), commit `sync from Przepisy: <summary>` and push.
4. Tag the source rows in §0 `Brain: synced` or `Brain: no` (so they are not
   proposed again), update the "Brain synced at" hash, and commit and push
   the notes repo again.

## 2c. Clear `output.md`
Only after steps 1 and 2b. Go through every entry in `output.md` and make sure
its lasting knowledge is forwarded: corrections and project facts to
`lesson-learnt.md`, syntheses to the wiki (logged as `query`), general rules
to Brain (step 2b, accepted or declined). Then empty the file and commit
(`<area>: clear output.md`). If anything could not be forwarded, keep that
entry and list it in the report.

## 3. Report
Reply with a table of the lessons added, the recorded plan, the notes commit
hash and push status, the Brain sync, the `output.md` clearing. Keep it under 10 lines.
