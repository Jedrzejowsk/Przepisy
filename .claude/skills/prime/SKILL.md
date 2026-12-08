---
name: prime
description: Load project context cheaply from lesson-learnt.md and wiki/index.md instead of exploring the repositories, and show the last session's summary and this session's plan. Use when the user types /prime at the start of a session.
disable-model-invocation: true
---

# Prime

Load context for work in `/Users/grze/Desktop/Repos/Przepisy/` with as few tokens as possible.

1. Read `/Users/grze/Desktop/Repos/Przepisy/CLAUDE.md` if it isn't already in context.
2. Run `wc -l` on `lesson-learnt.md`.
   - **Under ~300 lines:** read it in full.
   - **Longer:** read only §0 (up to the first `# Part` heading). Open the
     other parts later, only when a task needs them.
3. Read `wiki/index.md` and the last 5 entries of `wiki/log.md`
   (`grep "^## \[" wiki/log.md | tail -5`).
4. **Brain check:** if `/Users/grze/Desktop/Repos/Przepisy/Brain` is missing, clone
   `git@github.com:PasiekaFUW/Brain.git` there. Then `git -C /Users/grze/Desktop/Repos/Przepisy/Brain fetch -q`
   and `git -C /Users/grze/Desktop/Repos/Przepisy/Brain pull -q`, and compare
   `git -C /Users/grze/Desktop/Repos/Przepisy/Brain log --oneline <synced-hash>..origin/HEAD` (the hash is in the
   §0 environment table); always report whether Brain was updated since the
   last sync, even when nothing changed. If there are new commits, read only their diff to
   `set-up-prompt.md`, then list the new general rules or skill changes and
   offer to adopt them into this project (its `CLAUDE.md`, §0 and
   `.claude/skills/`). If a new rule conflicts with a project rule, show
   both and let the user decide; never pick one by date. After adopting or
   declining, update the synced hash.
   If the pull fails, say so in one line and carry on.
4b. **Reworks:** `grep -l "status: rework accepted" workplace/rework/*.md`. If any, add a line
   "Rework accepted: <files>; inject now?" to the reply (`/rework` skill, part C).
5. Do **not** list, grep or read code trees, git logs, wiki pages or other
   files. Open them only when a task needs them.
6. Reply in about 8 lines or fewer, in this shape:
   ```
   Primed. §0 updated <date> · wiki <N> pages · Brain: <up to date | N new rules>
   **Last session (<date>):** <1–2 lines, concept level, from "Last session" in §0>
   **Plan for this session:**
   1. <items from "Plan for next session" in §0>
   **Also open:** <1–2 top items from "Open items" that aren't in the plan>
   ```
   - Keep the last-session summary at the level of concepts. Expand the
     details only when the user asks.
   - If the plan is missing or `_(not set)_`, show the top 1–3 open items in
     its place and ask whether those are the plan.
   - Then wait for the task.
