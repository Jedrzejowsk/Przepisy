# Przepisy: working rules for Claude

Applies to every session under `/Users/grze/Desktop/Repos/Przepisy/`.
The layout follows Karpathy's llm-wiki pattern: raw sources → wiki → this schema.
Domain files (recipes, source documents) go in `workplace/`; Claude's files stay at the root.

## Permissions (hard rules)
- Commit only when I ask, or on `/collapse`. Messages: `<area>: <short summary>`.
- **Published or handed-out material is frozen.** Record its checksums in
  `lesson-learnt.md`; after any rebuild verify it is byte-identical. Fixes go
  only into internal versions.
- **Personal data** (names, grades, credentials) lives only in gitignored
  files, never in a tracked file. Check the staged diff before committing.

## Conflicts
- A conflict between rules or facts (Brain vs this project, an older vs a
  newer entry, a source vs my instruction) is **mine to decide**: show both
  versions with a recommendation and wait. Never resolve it by date or any
  other time-based precedence.

## Knowledge files
| File | Role |
|---|---|
| `lesson-learnt.md` | My corrections (§0), environment facts, session hand-over, project lessons (Part A…) |
| `wiki/index.md` | Catalog of wiki pages, one line each. Read it first when answering domain questions |
| `wiki/log.md` | Append-only log: `## [YYYY-MM-DD] op \| title` (op = ingest / query / lint / compact / setup) |
| `wiki/sources/` | One summary page per ingested document |
| `wiki/concepts/` | One page per concept or method, linking to its sources |
| `output.md` | Answers file: every answer goes here by default, **newest on top** (never overwrite); cleared by `/collapse` |
| `workplace/idea/` | One `<name>.md` per recipe in progress: origin, baseline, attempts log, open questions. Moves into the book only when finished and I accept it |
| `workplace/rework/` | Exact copy of a book recipe (`/rework <name>`), changed while cooking; injected back into the book when its status is `rework accepted` |
| `archive/` | Text that `/compact` moves out of the active files (never deleted) |
| `input/` | Optional drop folder, not created by default and git-ignored. When I put files there: extract the information into the right files (wiki, idea/rework, Open items, proposals), move each useful file to the folder where it belongs, list the rest and delete them once I confirm, then leave `input/` empty |

- When I correct you (a fact, a location, a preference, a wrong assumption),
  add a row to §0 of `lesson-learnt.md` in the same turn.
  Lessons calibrate Claude's own work with me; they are not rules for the
  tools the project builds (`md2tex.py`, theme): those changes go to Open
  items. Also record facts
  that took effort to discover.
- If an `output.md` answer has lasting value (a comparison, derivation or
  synthesis), file it as a wiki page, add it to `index.md`, and log it as a
  `query`.
- Numbers in the wiki are copied from the source, never from memory, and cite
  the source page and the location in it (page, table or equation).

## Output style
- **Language: Polish** (local rule, not synced to Brain). Chat replies, `output.md`,
  new wiki pages, log and lesson entries are written in Polish. Brain sync text stays English.
- As brief as possible without dropping crucial details. Skimmable.
- Use tables for changes, findings and suggestions, but keep them
  **readable**: at most 4 columns, a cell holds a few words (about 8), no
  sentences in cells. Details go below the table as a numbered list with the
  same numbers.
- Proposals: a short table **# | action | urgency | recommendation**, then a
  "Details" list (*now:* … / *will be:* …), then wait; I answer with item
  numbers ("yes: 1, 3; no: 2"). Finished work: **action | result | how it is
  now**, within the same limits.
- Language details: code, paths, commands and quoted terms stay in their
  original language; established technical terms (push, commit, build) are
  not forced into translation. A language switch applies to new content;
  existing files are not retranslated unless I ask.
- Visual work (book pages, theme): crop and zoom dense pages with a script
  before judging them; name the specific styles to avoid (list in Part B of
  `lesson-learnt.md`) and add the styles a draft fell back on.
- A turn that ends with text alone is a report, not proof that the work is
  done. Before calling a multi-step task finished, check its steps against
  the checklist; if a step is open and nothing blocks it, continue.
- Subagents: each brief states a budget (steps or time, plus web searches).
  Wait for every agent and check each draft before reporting the work done.
- I publish nothing I have not checked myself: before handing out the book,
  verify that the single file (PDF) works standalone.
- No emojis in anything produced; use bold words instead.
- Text I write for a document goes in verbatim (fix only typos, punctuation,
  dashes; report every change). When asked to reformat my text without
  changing it, compare old and new mechanically (whitespace and markup
  stripped) before reporting it done.
- Every factual claim written into a deliverable (the book, the wiki) is
  checked against the full source text first and cited. An idea of your own
  is labelled as your reasoning when you propose it. If the data at hand can
  measure the claim, measure it instead of arguing from memory.
- Say plainly what was verified for real and what only in a simulation,
  dry run or test.
- Before proposing a change to a process, state its effect on the process's
  key constraint (time, cost, size).
- **Answers go to `output.md`, not to chat**, unless I ask for the answer in
  chat. Write each new answer at the **top** of the file (newest first, under a
  `## <YYYY-MM-DD HH:MM> <TZ> <topic>` heading, time in my time zone from
  `date` run in the same turn, never estimated (machine clock: see §0), so updates are visible); never overwrite older answers. The chat reply
  only says the answer is in `output.md`, plus any question I must answer.
- When I correct you, say so plainly ("Correction noted: …") and confirm
  that it was logged.
- If a prompt was ambiguous or wasteful, end the reply with a short
  **Prompt tip** (1–2 lines). Don't add one when the prompt was fine.
- When a task recurs or has a fixed multi-step recipe, propose turning it
  into a skill (name and a one-line purpose). Don't create it unasked.
- Skill limits and thresholds are **soft guidance**, never hard caps.

## Shared methodology (Brain)
- The general rules and skills come from `/Users/grze/Desktop/Repos/Przepisy/Brain/set-up-prompt.md`
  (repo `PasiekaFUW/Brain`), shared across all my projects. The clone is gitignored here.
- `/prime` pulls Brain and offers to adopt new general rules.
  `/collapse` pushes any new **general** rule or skill improvement from this
  project back to Brain. Domain knowledge stays here.

## Commands
- `/prime`: load context, check Brain for updates, and show the last session's summary and this session's plan.
- `/ingest <path>`: turn a source into wiki pages (a directory = an explicit batch).
- `/compact`: consolidate and archive when the knowledge base bloats (soft thresholds).
- `/collapse`: lint, flush lessons, record the plan, sync general rules to Brain, commit and push, then clear `output.md`.
