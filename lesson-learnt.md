# Lessons Learnt: Przepisy

Read by `/prime` at the start of a session, in place of reading the repos.
Extended by Claude whenever I correct it, and by `/collapse` before a
window closes. Newest entries go at the top of each section.

## 0. User corrections and working knowledge

| Date | Correction / knowledge | Apply as |
|---|---|---|
| 2026-12-07 | Project skills load only when Claude Code is started in `/Users/grze/Desktop/Repos/Przepisy`; elsewhere run them by reading their SKILL.md | — |
| 2026-12-07 | Claude files (CLAUDE.md, lessons, wiki, skills) at the repo root; domain files in a subfolder; no symlink/stub workarounds | Set-up Step 2 |
| 2026-12-07 | Session hand-over: `/collapse` writes a concept-level "Last session" summary and **asks me** for the next session's plan; `/prime` shows both, with details only on request | The blocks at the end of §0 |
| 2026-12-07 | Skill limits and thresholds are **soft guidance**, never hard caps | Phrase thresholds as "consider when ~…" |
| 2026-12-07 | Name wiki source pages by the **real first author**, not the raw filename | `raw_path` keeps the original filename |
| 2026-12-07 | Ingest: cover all topics evenly by default, and create concept pages generously | Unless I say otherwise |
| 2026-12-07 | When a skill handles one source per run, a directory argument is an explicit batch | — |
| 2026-12-07 | Back up skills under git when they're created (project-local `.claude/skills/`) | — |
| 2026-12-07 | Notes and meta files live outside code repos; ask before writing in protected repos; raw sources are forbidden | `CLAUDE.md` → Permissions |
| 2026-12-07 | Output style: brief, tables, long output goes to `output.md`, "Correction noted", prompt tips, propose skills for recurring tasks | `CLAUDE.md` → Output style |
| 2026-12-07 | Conflicts (Brain vs project, old vs new entry) are mine to decide; never resolve by date | `CLAUDE.md` → Conflicts |
| 2026-12-07 | Proposals as a numbered table (action \| urgency \| now \| will be \| decision + recommendation), answered with item numbers; finished work as a table | `CLAUDE.md` → Output style |
| 2026-12-07 | No emojis in produced material; bold words instead | — |
| 2026-12-07 | Commit only when asked or on `/collapse` | `CLAUDE.md` → Permissions |
| 2026-12-07 | Published material is frozen: checksums recorded, verified after every rebuild | `CLAUDE.md` → Permissions |
| 2026-12-07 | Personal data only in gitignored files | `CLAUDE.md` → Permissions |
| 2026-12-07 | Say what was verified for real and what only simulated | — |
| 2026-12-07 | Render generated visuals (slides, plots, documents) and look at them before reporting; check build logs for overflows and warnings | — |
| 2026-12-07 | No unnecessary code: when asked "do we need X?", check every caller and remove it if nothing needs it | — |
| 2026-12-07 | Back up before big restructures; give a revert recipe for any change I may want undone | — |
| 2026-12-07 | Questions I answered with "no change wanted" are logged so the proposal isn't made again | `/collapse` step 1 |
| 2026-12-07 | Before changing a process, state its effect on the key constraint (time, cost) | — |
| 2026-12-07 | Before saying "correct" or "consistent", check it mechanically; verify generated output by decoding or reading the output itself, never by reading the generator's code | — |
| 2026-12-07 | Back up before every document edit (`cp -n` into a backup folder); afterwards read the saved file back and render it | — |
| 2026-12-07 | Session scratch folders vanish: save reusable generators and scripts into the project before the session ends | — |
| 2026-12-07 | Rebuilds change bytes even when content is identical: compare content (text or rendered pixels) and restore unchanged files so commits show only real changes | `/collapse` step 2 |
| 2026-12-07 | Short requests: act with sensible defaults, then report choices and trade-offs; ask only for real choices (installs, accounts, personal data) | — |
| 2026-12-07 | Mock-ups and placeholders never invent facts (handles, numbers, names) | — |
| 2026-12-07 | (If the project reports measured numbers) uncertainty to 2 significant digits, value to the same decimal place, e.g. 12.19 ± 0.12 | — |

**Environment facts (save re-discovering them):**

| Item | Value |
|---|---|
| Notes repo | `/Users/grze/Desktop/Repos/Przepisy`, origin none (local only) |
| Env | no special rule |
| Brain | clone at `/Users/grze/Desktop/Repos/Przepisy/Brain` (gitignored); synced at `271a29a` (updated by `/prime` and `/collapse`). Clone via SSH: HTTPS reports "not found" because the repo is private |
| Efficient batch ingest | Parallel read-only reader subagents grouped by topic return drafts, and the main session writes the pages. That keeps the raw text out of the main context |

**Open items:**
_(none yet)_

**Last session (2026-12-07):**
- Workspace set up from the set-up prompt.

**Plan for next session (set by user):**
_(not set)_

---

# Part A: Recipes

_(Decisions, status and open issues about the recipe collection.)_
