---
name: compact
description: Reduce entropy in the knowledge base. Consolidate lesson-learnt.md and wiki/ (merge duplicates, fold old corrections into standing rules, rewrite bloated concept pages as syntheses, mark superseded pages, list contradictions for the user to decide, archive old log entries). Use when the user types /compact, or propose it when the guidance thresholds are clearly exceeded.
disable-model-invocation: true
---

# Compact

Goal: keep `/prime` cheap and the wiki coherent **without losing information**.
Everything removed from an active file is moved to `/Users/grze/Desktop/Repos/Przepisy/archive/`, never
deleted.

## Guidance thresholds (soft)
These are signals, not limits. A page that is longer than the guide but
dense and well organised can stay as it is.

| Item | Consider compacting when roughly… | Typical action |
|---|---|---|
| §0 corrections table | > 40 rows | Fold older rows into a "Standing rules" list; archive the raw rows |
| `lesson-learnt.md` total | > 300 lines | Tighten wording, merge overlaps, archive resolved items |
| Concept page | > 80 lines, or reads like a pile of appended notes | Rewrite it as a synthesis: definition → consensus → disagreements → open questions |
| `wiki/log.md` | > 100 entries | Move entries older than ~3 months to `archive/log-YYYY.md`; keep a 1-line summary per month |
| Open `⚠️ Contradiction` flags | any flag older than ~2 sessions | Ask the user to decide it, or turn it into an "Open items" entry |

## Steps
1. **Measure:** run `wc -l` on the files and grep for `⚠️ Contradiction`.
   Show a short table of what exceeds the guidance and what you propose.
2. **Ask** before rewriting more than a few pages. Small merges and dedups
   can go ahead.
3. **Consolidate:** never decide a contradiction yourself, and never by
   date: list it for the user. Merge duplicates (keep the most specific wording and
   every citation); mark superseded pages with `superseded_by:` and move
   them to a "Superseded" section of the index; rewrite concept syntheses
   and `diff` the old and new citation sets so nothing is lost; fold old §0
   rows into "Standing rules" and keep the newest ~10 in the table.
4. **Archive** removed text to `archive/<file>-<date>.md`.
5. **Update** `wiki/index.md` and append `## [date] compact | <summary>` to
   `wiki/log.md`.
6. **Report** a table of files, lines before and after, and the action
   taken. Don't commit; `/collapse` does that.

## Never
- Never delete content outright, and never drop a citation or a number.
- Never modify the raw source files the wiki was built from.
