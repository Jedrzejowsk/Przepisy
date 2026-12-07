---
name: idea
description: Start or update a recipe in progress in workplace/idea/<name>.md (origin, baseline, attempts log, open questions). Use when the user types /idea <name> or describes a new dish they want to work out, or reports an attempt at one.
---

# Idea

Project-local skill (Przepisy only; **Brain: no**, never synced).
Folder: `/Users/grze/Desktop/Repos/Przepisy/workplace/idea/`. Rules: `/Users/grze/Desktop/Repos/Przepisy/CLAUDE.md`.

## New idea
1. File name: short Polish slug, lowercase, hyphens (`tost-mascarpone-miod.md`). If a file for the same dish exists, update it instead.
2. Write in Polish, using the template below. The **Skąd pomysł** and **Co jest** sections hold only what the user said.
3. Mark anything Claude proposes (baseline, options, amounts) **nie testowane**, and keep it apart from the user's facts.
4. Append `## [<date>] query | idea: <title>` to `wiki/log.md`.

```
# <Tytuł>

**Status:** pomysł – jeszcze nie ugotowany
**Rozpoczęty:** <date>

## Skąd pomysł
## Co jest
## Propozycja wyjściowa (nie testowana)
## Inne zastosowania (nie testowane)        <- optional
## Próby
| Data | Co zrobione | Ilości | Wynik | Zmienić |
|---|---|---|---|---|
## Otwarte pytania
```

## Reporting an attempt
- Add one row to **Próby** in the user's own terms (amounts as stated, "na oko" is fine).
- Update **Status** (`w trakcie – N prób`) and strike or answer the **Otwarte pytania** it settles.
- Don't change the baseline to match unless the user says the attempt is the new baseline.

## Report
One table: action | result. Offer `/accept <name>` when the user calls the dish finished.
