# Lessons Learnt: Przepisy

Read by `/prime` at the start of a session, in place of reading the repos.
Extended by Claude whenever I correct it, and by `/collapse` before a
window closes. Newest entries go at the top of each section.

## 0. User corrections and working knowledge

| Date | Correction / knowledge | Apply as |
|---|---|---|
| 2026-12-16 | Ten sam schemat dania, ale inna metoda i proporcje (tajski ramen z woka vs z garnka) → **drugi pełny przepis** obok starego, nie zastąpienie ani krótka sekcja „Wariant” (decyzja użytkownika). Uzupełnia wiersz 2026-12-09 (wariant → `/rework`) | Przy ingest obiadu: proponuj rework/wariant przy tych samych proporcjach, drugi przepis przy innej metodzie; Brain: no |
| 2026-12-16 | Gdy przepis przelewa się na drugą stronę: skracać tylko własne sformułowania Claude'a (powtórzenia ramki w krokach), nigdy słowa użytkownika; zgłaszać każde skrócenie | Brain: proposed 2026-12-16 |
| 2026-12-16 | Przeformatowanie tekstu użytkownika „bez zmian”: porównać starą i nową treść mechanicznie (bez białych znaków i znaczników) przed zgłoszeniem | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-16 | Każde twierdzenie w książce/wiki sprawdzone w pełnym tekście źródła i zacytowane; własne pomysły oznaczone jako rozumowanie; mierzyć, co dane pozwalają zmierzyć | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-16 | Godzina w nagłówku `output.md` z `date` w tej samej turze, nigdy szacowana | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-16 | `/collapse` nie pyta o plan: domyślnie „Zacznij tam, gdzie skończyliśmy” + konkretne następne kroki; plan podany przez użytkownika zapisany jego słowami. Zastępuje wiersz 2026-12-07 (pytanie z opcją None) – decyzja użytkownika | `collapse` krok 1b; Brain: synced (adopted) |
| 2026-12-14 | Opcjonalny folder zrzutu `input/` (gitignored): wyciągnąć informacje, przydatne pliki przenieść na miejsce, resztę usunąć dopiero po potwierdzeniu, folder zostawić pusty | `CLAUDE.md` → Knowledge files, `.gitignore`; Brain: synced (adopted) |
| 2026-12-13 | Tytuł książki: **„Książka Kucharska”** (nie „Przepiśnik”). Nazwy plików (`przepisnik.*`) bez zmian | `przepisnik.md` linia 1; Brain: no |
| 2026-12-13 | Typografia: jednoliterowe słowa (a, i, o, u, w, z) nigdy na końcu linii – twarda spacja do następnego słowa, w całej książce | `md2tex.py` `inline()`; sprawdzenie: `pdftotext -layout` + grep linii kończących się jedną literą; Brain: synced |
| 2026-12-13 | W tekstach użytkownika zamieniać powtórzenia na synonimy (np. „na wiele sposobów” → „na różne sposoby”), zgłaszając każdą zmianę | Brain: synced |
| 2026-12-13 | Instrukcja = tekst użytkownika w 1. osobie: schemat **Białko → Baza → Sos → Dodatek → Sałatka** (białko pierwsze: budulec organizmu; baza nieobowiązkowa, ale daje głębię smaku, rosół = kolagen); każdy krok linkuje do rozdziału. Uzupełnienia w miejscach „[…]” tylko z treści, którą podał | `przepisnik.md` rozdz. 1; od 2026-12-13 także słoik w kroku 2 i akapit zachęty na końcu; Brain: no |
| 2026-12-13 | Bazy w dwóch podrozdziałach: **Płynne** (od najpospolitszych: kurczak → kaczka → wołowe → rybny → królik) i **Pasty**. „Rosół z resztek udek kurczaka” → **„Rosół z kurczaka”**; paitan (też kurczak) zaraz po nim. Sosy: „16 porcji” usunięte z nazwy stir-fry z kremem tofu; **Inne azjatyckie po Ramen** (Stir-fry, Gochujang, Curry, Ramen, Inne azjatyckie, Gulasze, Sosy europejskie) | `przepisnik.md` (spis treści + kolejność rozdziałów); Brain: no |
| 2026-12-13 | Strona **„Podziękowania”** (nazwa zostaje; „Wstęp” cofnięty) ma tekst użytkownika (wzmianka o modelach językowych jest w nim) zakończony „Dziękuję, że mogę dla Was gotować…” i podpisem *Grzegorz Jędrzejowski* w prawym dolnym rogu tekstu; skład przyjazny dla oka: prosto, nie kursywą, 11,5/17 pt, bez przenoszenia wyrazów, wyrównanie do lewej. Dawna treść (ChatGPT, Claude, fora, „na oko”) usunięta na prośbę. Tekst użytkownika odtwarzać dosłownie, poprawiać tylko literówki i myślnik (zgłaszając to) | `przepisnik.md`; `md2tex.py`: ostatnia linia *kursywą* = podpis; Brain: synced (ogólna część) |
| 2026-12-13 | Czytelne tabele: max 4 kolumny, kilka słów w komórce, bez zdań; szczegóły jako lista numerowana pod tabelą. Propozycje: **# \| akcja \| pilność \| rekomendacja** + „Szczegóły” (teraz / będzie). Konflikt z formatem 5-kolumnowym rozstrzygnięty przez użytkownika na rzecz Brain | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-13 | Kod, ścieżki i ugruntowane terminy (push, commit, build) bez tłumaczenia; zmiana języka dotyczy tylko nowych treści | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-13 | Nagłówki `output.md` ze strefą czasową: `## YYYY-MM-DD HH:MM CET temat` | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-13 | Zakończenie tekstem to raport, nie dowód ukończenia: sprawdź kroki wg listy; subagenci z budżetem, czekać na wszystkich, sprawdzić każdy szkic | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-13 | Gęste strony przycinać i powiększać skryptem przed oceną; nazywać konkretne style do unikania (lista w Part B) | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-13 | Publikować tylko sprawdzony, samodzielnie działający pojedynczy plik (PDF książki) | `CLAUDE.md` → Output style; Brain: synced (adopted) |
| 2026-12-13 | Lekcje kalibrują pracę Claude'a ze mną, nie reguły narzędzi projektu (`md2tex.py`, motyw) – te idą do Open items | `CLAUDE.md` → Knowledge files; Brain: synced (adopted) |
| 2026-12-13 | Nie przypisywać osób ani rzeczy przez eliminację jako faktu: pokazać kandydatów, dowody i sposób sprawdzenia | Brain: synced (adopted) |
| 2026-12-13 | Web: nie iść za przekierowaniami do paywall-proxy (np. `tollbit.*`); szukać innego źródła | Brain: synced (adopted) |
| 2026-12-13 | Pliki systemowe (`.DS_Store`) w globalnym ignore `~/.config/git/ignore` – już tam są (sprawdzone `git check-ignore`) | Brain: synced (adopted) |
| 2026-12-09 | Obiad z innym mięsem, bazą lub warzywami niż w przepisie, ale tym samym schematem (np. indyk w marynacie + leczo + boczniaki = „Gulasz meksykański”) to **wariant przepisu z książki** → `/rework`, nie nowy pomysł. Dopasowanie oceniaj po schemacie dania, nie po liście składników | Przy ingest obiadu najpierw szukaj przepisu o tym samym schemacie; Brain: synced (general form) |
| 2026-12-09 | Sprawdzone połączenia (mięso · baza · dodatek) są **w samym przepisie** (linia „*Sprawdzone: …*” pod tytułem), nie w zbiorczej tabeli rozdziału 1 | Każdy nowy sos dostaje tę linię; Brain: no |
| 2026-12-09 | W książce pisz „opcjonalnie”, nigdy „opcj.”; legenda „Zapis:” usunięta (niepotrzebna) | `przepisnik.md`; Brain: no |
| 2026-12-09 | Układ książki: 1 Instrukcja → 2 Bazy (Płynne, Pasty) → 3 Śniadania → 4 Białko (4 strony, nie strona na każde mięso: Drób, Czerwone mięso, Ryby i zamienniki mięsa, Marynaty z tabelą czasów) → 5 Sosy (podrozdziały wg rodzaju dania: Stir-fry, Gochujang, Curry, Ramen, Inne azjatyckie, Gulasze, Sosy europejskie – kolejność od 2026-12-13; bez kategorii „wok”) → 6 Dodatki → 7 Sałatki → 8 Desery. Nazwy sosów bez mięsa, blisko oryginału; dania, gdzie mięso dusi się w sosie, zachowują nazwę | `### Nazwa` = podrozdział (`md2tex.py`); Brain: no |
| 2026-12-09 | Spis treści hierarchiczny z wcięciami (rozdział → podrozdział kapitalikami → przepis); płaskie wpisy podrozdziałów wyglądały jak błąd formatowania | `md2tex.py` (tocloft); Brain: synced |
| 2026-12-09 | Książka głównie na ekran: **tylko tabele** na poziomych stronach A5 (tytuł przepisu idzie z nimi, gdy tabela otwiera przepis), reszta pionowo; druk – zajmiemy się, gdy będzie potrzebny. Na stronach poziomych motyw rysuje osobny, szerszy pasek fal | `md2tex.py` `\landscapeon`, `przepisnik-theme.sty` `\theme@wideband`; Brain: no |
| 2026-12-09 | Linki w tekście książki wyróżnione subtelnie: kolor akcentu (bez ramek i podkreśleń); spis treści bez zmian | `md2tex.py` `\linktext`; Brain: no |
| 2026-12-09 | Repo język: polski (reguła lokalna) – czat, `output.md`, nowe strony wiki, wpisy logu i lekcji po polsku | `CLAUDE.md` → Output style; Brain: no |
| 2026-12-08 | Answers go to the top of `output.md` (newest first, never overwritten, headings `## YYYY-MM-DD HH:MM <topic>`), not to chat, unless I ask for chat; chat only points there. `/collapse` clears it after its knowledge reaches lessons, wiki and Brain | `CLAUDE.md` → Output style; `/collapse` step 2c; Brain: synced |
| 2026-12-08 | When I edit generated output and call it the new standard, update the generator until it reproduces my version byte for byte, checked by comparing the output | `md2tex.py`; Brain: synced |
| 2026-12-08 | Before adding downloaded files, compare checksums with existing copies; copy with `cp -n` | Brain: synced |
| 2026-12-07 | A document built from my sources contains only what the sources say: no added information, intros or filler | Book: `md2tex.py` adds layout only; Brain: synced |
| 2026-12-07 | Generated files are never edited by hand: change the source (markdown) or the generator, then rebuild | `przepisnik.tex` is generated; Brain: synced |
| 2026-12-07 | Scripted builds run non-interactively (`-interaction=nonstopmode`); otherwise a TeX error waits for input and the build hangs | Environment table → Recipe book PDF; Brain: synced |
| 2026-12-07 | Design changes are judged on rendered pages; check mechanically for near-empty spill-over pages after each layout change | Book build; Brain: synced |
| 2026-12-07 | Recipe book must read as written by a person: no mention of AI except the acknowledgements page (ChatGPT, Claude, forums; everything cooked; the user cooks by eye and keeps checking, so amounts vary); no marketing adjectives, "fancy/pro/supreme" labels, editor or second-person notes, em dashes | Edit `workplace/source/przepisnik.md`, then rebuild; Brain: synced |
| 2026-12-07 | Project skills load only when Claude Code is started in `/Users/grze/Desktop/Repos/Przepisy`; elsewhere run them by reading their SKILL.md | — |
| 2026-12-07 | Claude files (CLAUDE.md, lessons, wiki, skills) at the repo root; domain files in a subfolder; no symlink/stub workarounds | Set-up Step 2 |
| 2026-12-07 | Session hand-over: `/collapse` writes a concept-level "Last session" summary and the next session's plan (od 2026-12-16 bez pytania, domyślnie „zacznij tam, gdzie skończyliśmy”); `/prime` shows both, with details only on request | The blocks at the end of §0 |
| 2026-12-07 | Skill limits and thresholds are **soft guidance**, never hard caps | Phrase thresholds as "consider when ~…" |
| 2026-12-07 | Name wiki source pages by the **real first author**, not the raw filename | `raw_path` keeps the original filename |
| 2026-12-07 | Ingest: cover all topics evenly by default, and create concept pages generously | Unless I say otherwise |
| 2026-12-07 | When a skill handles one source per run, a directory argument is an explicit batch | — |
| 2026-12-07 | Back up skills under git when they're created (project-local `.claude/skills/`) | — |
| 2026-12-07 | Notes and meta files live outside code repos; ask before writing in protected repos; raw sources are forbidden | `CLAUDE.md` → Permissions |
| 2026-12-07 | Output style: brief, tables, answers go to `output.md` (not chat), "Correction noted", prompt tips, propose skills for recurring tasks | `CLAUDE.md` → Output style |
| 2026-12-07 | Conflicts (Brain vs project, old vs new entry) are mine to decide; never resolve by date | `CLAUDE.md` → Conflicts |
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
| 2026-12-07 | Mock-ups and placeholders never invent facts (handles, numbers, names); example values in questions (folder names, labels) are neutral placeholders like `<name>`, never invented personal names | — |
| 2026-12-09 | Forms that need personal data (national ID numbers, names): the generator asks the user for that data at run time and writes only to a git-ignored folder; Claude checks the layout with dummy data in a preview mode and never copies personal data into documents | Brain: synced (adopted) |
| 2026-12-07 | (If the project reports measured numbers) uncertainty to 2 significant digits, value to the same decimal place, e.g. 12.19 ± 0.12 | — |
| 2026-12-07 | Access to a user's repo from this machine's account (PasiekaFUW) goes through a collaborator invite by default, not a second SSH key | When a push says "not found", ask the user to add PasiekaFUW as collaborator; Brain: synced |
| 2026-12-07 | Recipes in progress live in `workplace/idea/<name>.md`; they enter the book only when finished and accepted. Skills `/idea` and `/accept` are project-local | Brain: no |
| 2026-12-07 | Book recipes are changed through `workplace/rework/<slug>.md` (exact copy, edited while cooking), injected back at status `rework accepted`. Skill `/rework` is project-local | Brain: no |

**Environment facts (save re-discovering them):**

| Item | Value |
|---|---|
| Notes repo | `/Users/grze/Desktop/Repos/Przepisy`, origin `git@github.com:Jedrzejowsk/Przepisy.git`, branch `master`. The local SSH key signs in as **PasiekaFUW**, added as collaborator (default for user repos); push works, `master` tracks `origin/master` |
| Env | no special rule |
| Brain | clone at `/Users/grze/Desktop/Repos/Przepisy/Brain` (gitignored); synced at `29c139f` (updated by `/prime` and `/collapse`). Clone via SSH: HTTPS reports "not found" because the repo is private |
| Recipe book PDF | `cd workplace/ksiazka && python3 md2tex.py && latexmk przepisnik.tex` (TeX Live 2025, LuaLaTeX via `latexmkrc`, A5). Page theme (frame, seigaiha waves, wind swirls) in `ksiazka/design/przepisnik-theme.sty`. Always build with `-interaction=nonstopmode` when scripted: a TeX error otherwise waits for input and hangs. The .tex is generated from `workplace/source/przepisnik.md`: edit the markdown, not the .tex |
| Skills that can't be self-invoked | `/ingest`, `/collapse`, `/accept` have `disable-model-invocation`: only the user's typed command starts them; `/rework` and `/idea` Claude can run |
| Clock | zegar maszyny = czas lokalny **CET** (sprawdzone 2026-12-13, `date`); nagłówki `output.md` z `date` |
| Web search limit | Limit wyszukiwań na sesję jest wspólny dla wszystkich subagentów: każdy brief z budżetem wyszukiwań, część zostawić dla głównej sesji |
| Efficient batch ingest | Parallel read-only reader subagents grouped by topic return drafts, and the main session writes the pages. That keeps the raw text out of the main context. Give each agent its own scratch subfolder: a shared one gets overwritten |

**Open items:**
- **Review książki (2026-12-13), propozycje bez decyzji** (rekomendacja: tak 1–4, 6–10; nie 11; punkt 5 nieaktualny): **1** „Makro” w sosie cytrynowo-oliwkowym renderuje się jako ciąg kroku 4 (brak pustej linii) · **2** Korean stir-fry: „Sprawdzone” w podtytule → osobna linia · **3** zwroty redakcyjne: „Warianty z notatki”, „nie podany” (tabela marynat), „ilość nie ustalona” · **4** chili verde: masło klarowane brak w składnikach, brak etykiet Baza/Mięso · **6** pisownia: Konbu/kombu, mleko/mleczko kokosowe, „ewent.” (13×) · **7** potoczne: „go-to”, „mrożona OK”, „max” · **8** sformułowania: tautologia w bulionie wołowym, jajka w szakszuce, „piórka lub piórka z półkrążków”, podwójne „paski” w hokkaido · **9** makaron: jedna nazwa pasty chili; linki do marynat (mango, tajski ramen) · **10** podtytuł stir-fry z kremem tofu powtarza ryż · **11** wersaliki zostają.
- Paitan postawiony zaraz po rosole (oba z kurczaka) – czeka na potwierdzenie.
- s. 47: „Tajski sos z bazylią” – „Uwagi” i „Białko” przelewają się na osobną stronę (starsze); zostawić czy poprawić?
- Luki w treści (tylko użytkownik): curry z masłem orzechowym krok 4 (przez analogię) · marynata nocna: ilości oleju sezamowego i proszków · szakszuka: kurkuma, minuty pod przykryciem; miód z chili nietestowany · Korean stir-fry: ilość bulionu · ocet do ryżu: ilość · tort: mała wersja nieprzetestowana, zostaje?
- Rework `workplace/rework/gulasz-meksykanski.md` (w trakcie): pytania **A** czosnek/imbir w marynacie proszek czy świeże · **B** kiedy leczo, co to „baza przypraw” · **C** ilości · **D** wynik, czas pod przykryciem. Propozycje z 2026-12-09: **1** sekcja „Wariant (indyk, leczo)” w gulaszu · **2** idea `chili-indyk-azjatycka-marynata.md` do archiwum · **3** gramy marynaty jako ilości „Marynaty nocnej” · **4** ½ gwiazdki anyżu w ryżu z goździkami · **5** `/ingest`: krok dopasowania po schemacie dania.
- Skill `/accept`: dostosować do nowego układu (podrozdziały Sosów i Baz, linia „Sprawdzone:”, etykiety Baza/Mięso, Białko).
- „Tajski ramen z woka” (wstawiony 2026-12-16, ilości uzupełnione tego samego dnia): brak porcji, ilości makaronu, liczby liści limonki; kiedy konbu; czy „marynata azjatycka” = Marynata nocna.
- Idea `tost-mascarpone-miod.md`: jeszcze nie gotowana.
- Doenjang ramen: 13 słów na drugiej stronie (użytkownik: zostawić).

**Last session (2026-12-16):**
- Nowy przepis z gotowania: tajski ramen z woka (indyk, bulion z kaczki, warzywa smażone na paście z bazy, dużo mleka kokosowego) wstawiony jako drugi przepis obok starego tajskiego ramenu, bo metoda i proporcje są inne.
- Ilości i technika (warzywa oblepione bazą, smażone, nie gotowane) uzupełnione słowami użytkownika; przepis zmieszczony na jednej stronie skróceniem własnych sformułowań.
- Przyjęte reguły z Brain: mechaniczne porównanie przy przeformatowaniu, cytowanie źródeł, godzina z `date`, `/collapse` bez pytania o plan.

**Plan for next session (2026-12-16):**
1. Zacznij tam, gdzie skończyliśmy: braki w „Tajskim ramenie z woka” (porcje, makaron, liście limonki, kiedy konbu, która marynata).
2. Przejść przez większą liczbę przepisów (plan z 2026-12-13, nadal otwarty): decyzje 1–10 z review książki, rework gulaszu meksykańskiego (pytania A–D).

---

**Brain rules declined (2026-12-08 / 2026-12-13, do not propose again):**
- "Claude never writes an AI acknowledgment": the book's existing acknowledgements page stays as it is (user's decision).
- Heavy-job RAM/temperature checks, GUI sample files and minimal GUI steps, virtualenv/kernelspec paths after moves, symbolic checks of source formulas: not relevant to this repo.
- (2026-12-13) `TODO.md` (dublowałby Open items), leak guard, `changes.md` (upstream), VS Code `openRepositoryInParentFolders`: nie dotyczą tego repo.
- (2026-12-16) Dzielone zipy z chmury (`…-1-001.zip`): nie dotyczy tego repo.
- (2026-12-14) Izolowane czytanie wrażliwych źródeł (firewalled reading): w przepisach brak takich źródeł.

# Part A: Recipes

**Book:** `workplace/source/przepisnik.md`, edited from `workplace/source/source.md` (raw Apple Notes export, never modified). Pre-decision version: `archive/przepisnik-2026-12-07-v1.md`.

**Decisions on the source's gaps (2026-12-07, U1–U17):**

| # | Recipe | Decision |
|---|---|---|
| U1 | Peanut-butter curry | Method like the other curries: meat fried and removed, vegetables, stock, then peanut butter right after (easier: pre-mix it with the stock). Step 4 order is by analogy |
| U2 | Rabbit broth | Method like other stocks; kombu only at the very end, heat off. User: rabbit is a bad base |
| U3 | 16-portion stir-fry | Stock split ~700 ml sauce / ~300 ml tofu cream (depends on blending, blender size). Batches = as much as fits without meat stacking; no fixed ⅓. Rice: link to rice with cloves |
| U4 | Noodle stir-fry | The 250–300 ml stock is one amount, not two |
| U5 | Honey-gochujang | Emphasise balancing seasoning by tasting |
| U6 | Korean stir-fry | Stock added to the list, amount not set |
| U7 | Fish & tofu | Oyster sauce added to the sauce step |
| U8 | Red chicken curry | "cukier palmowy" removed |
| U9 | Chili paste | "pasta chili z czosnkiem" = "ostra pasta paprykowa": same paste |
| U10 | Dorada stock | Shiitake and kaffir for the last 5–10 min |
| U11 | Rice | Vinegar after cooking, at the end; amount unknown, add and taste (too sour easily) |
| U12 | Chicken-thigh broth | "All at once" variant discarded |
| U13 | Beef stocks | Keep both; shank (longer) is better but more time-consuming |
| U14 | Overnight marinade | Belongs to beef shank |
| U15 | Matcha–yuzu cake | Only the big version was actually made |
| U16 | Pike-perch curry | "Bulion z sandacza i kurczaka" = a mix of two stocks |
| U17 | Hokkaido stir-fry | Chickpeas added at the end, with pak choi |

**User's cooking method (2026-12-07):** meat for the wok is cut into strips and marinated overnight in ~100 ml soy sauce per 1.2 kg, with sesame oil, garlic powder, ginger powder, optionally lemongrass powder and fish sauce, water to cover; potato starch is mixed in the next morning before frying. Book: base recipe "Marynata nocna do mięsa", used by the 16-portion stir-fry, noodle stir-fry, honey-gochujang, hokkaido and duck (soy scaled per kg; each recipe keeps its own starch amount). Gochujang marinades (Korean stir-fry, dak galbi), fish and the pork-in-peanut-sauce marinade were left as they were. Pork tenderloin is cut into talarki.

# Part B: Book build and design

- Poziome strony, doprecyzowanie (2026-12-13): tytuł przepisu idzie w poziom tylko wtedy, gdy tabelę poprzedza sam podtytuł (wcześniej także ramka składników, przez co ramka rosołu łamała się między stronami). Krótki ogon po tabeli (< `SHORT_TAIL` = 600 znaków do następnego nagłówka, np. „Gaza po użyciu”) zostaje na stronie poziomej, zamiast zostawiać prawie pustą stronę pionową. Zmiana dotknęła tylko rosołu (diff `.tex`). Brain: synced (general form). **Do decyzji użytkownika (nadal otwarte 2026-12-16):** wiersz §0 2026-12-09 mówi „tylko tabele na poziomych stronach”; ogon po tabeli to wyjątek.
- Luźniejsze odstępy (2026-12-13, prośba użytkownika): rozdziały bez przepisów z krótkim tekstem (`ROOMY = {"Instrukcja"}` w `md2tex.py`) mają `\medskip` po akapitach i listę `[itemsep=7pt,topsep=12pt]`; reszta książki bez zmian.
- Orientacja nagłówka (2026-12-13): `table_first` w `md2tex.py` szukał pierwszego `## ` w całym pliku, więc rozdział bez przepisów („Instrukcja”) przechodził w poziom, gdy pierwszy przepis następnego rozdziału zaczynał się tabelą (po przesunięciu „Rosołu z kurczaka” na początek Baz). Teraz szuka tylko w obrębie rozdziału; rozdział, którego pierwszy przepis otwiera tabela (Bazy, Desery), otwiera się poziomo razem z nim, inaczej strona rozdziału zostaje z jednym zdaniem. Po każdej zmianie kolejności: lista stron poziomych (`pdfinfo` per strona). Brain: synced (general form).
- **Style do unikania** (uzupełniać po każdym szkicu): szara, wyrównana do lewej pagina (wyglądała na przypadkową); płaski spis treści z mieszanymi poziomami; ramki i podkreślenia linków; prawie puste strony z przelanym tekstem.
- Layout: `md2tex.py` reads `workplace/source/przepisnik.md` and writes the `.tex`; per recipe, "**Label:** text" lines before the first step go into a tinted ingredients box, later ones become notes; each recipe starts on a new page.
- Theme decisions (user, 2026-12-07): Susanoo motif; seigaiha band at the bottom; page number in a white disc on the band; spirals in the top corners without tails; title page: pale waves over the whole page, white title panel, plain corners; running head = chapter name centred between accent rules (the left-aligned grey head looked accidental).
- Renumbering chapters: a regex on `^N\. \*\*` also matches recipe steps with a bold lead word; restrict it to the TOC block (before the first `---`) and to `# N.` headings, then diff against the backup (2026-12-08). Brain: synced (general form).
- LaTeX pitfalls met: `\setlength` with arithmetic needs `\dimexpr` (calc not loaded); conditionals inside TikZ/pgfmath in the shipout hook broke when a page ended mid-list ("Extra \else"): choose pieces before drawing; longtable `\endhead` repeated a stray header above a recipe title, so headers are not repeated.
- Modular layout (2026-12-09): `### Name` = subdivision (own page, TOC line, running head "chapter · name"); TOC has three indented levels (chapter, subdivision in small caps, recipe); a flat list of mixed levels looked like a formatting error.
- Landscape pages: in LuaLaTeX swap `\paperwidth/\paperheight`, `\pagewidth/\pageheight`, `\textwidth/\hsize/\linewidth`, `\textheight/\vsize/\@colht` globally after `\clearpage` (`\landscapeon/off`); the theme frame follows, but the wave band was pre-rendered once at portrait width, so a second band box is needed for landscape.
- Spill fixes that keep content: reorder recipes inside a group (a long recipe should not share the page with a subdivision heading), drop duplicates created by the restructure, `\needspace` keeps a subheading with its text; check with the word-count scan plus an "ends with a colon" orphan scan.
- Answered "no change wanted" (2026-12-09): no sub-sub-divisions of sauces; doenjang spill stays; integral dishes (chili verde, ragu, goleń, dak galbi, tikka, gulasz) keep their names.
