## 2026-12-09 18:23 Książka: stopka stron poziomych, Białko, Instrukcja

**Decyzje:** 1 ok (grupy sosów zostają) · 2 nie (bez pod-podrozdziałów) · 3 poziomo tylko tabela · 4 commit przy `/collapse`.

| Akcja | Wynik | Jak było |
|---|---|---|
| Stopka stron poziomych | Motyw rysuje osobny pasek fal na szerokość strony poziomej | Fale kończyły się w 2/3 szerokości (pasek liczony raz, dla strony pionowej) |
| Strony poziome | Tylko tabele; gdy tabela otwiera przepis, tytuł idzie z nią. Teraz: rosół (tabela), Marynaty (tytuł + tabela), Desery/tort (tytuł + tabela) – 5 stron poziomych zamiast 8 | Cały przepis poziomo |
| Białko | 4 strony: **Drób** (kurczak, indyk, kaczka) · **Czerwone mięso** · **Ryby i zamienniki mięsa** · **Marynaty** (tabela czasów, potem nocna, drób, czerwone mięso, ryby, dorada i tofu) | 13 osobnych stron |
| Rozdział 1 | „Instrukcja” | „Skomponuj swój obiad” |
| Wygląd | Etykiety pod podtytułem w ramce (jak na początku przepisu); podtytuł nie zostaje sam na dole strony; mniejsze odstępy między wierszami tabel i w spisie treści | Paski z boku, osierocony podtytuł |
| Tabela marynat | Krótsze nazwy marynat w kolumnie „Marynata” (szczegóły pod tabelą) | Tabela przelewała 1 wiersz na nową stronę |

**Sprawdzone naprawdę:** build bez błędów i overfull; 63 strony; linki: 0 zepsutych; brak prawie pustych stron i osieroconych podtytułów (sprawdzone skryptem); obejrzane: Drób, tabela marynat, Marynaty (ciąg dalszy), tort.
**Kopia motywu:** `archive/backup/przepisnik-theme-2026-12-09.sty`.

## 2026-12-09 18:07 Książka: Białko, podrozdziały sosów, spis treści, strony poziome

**Correction noted:** sprawdzone połączenia są w przepisach (nie w tabeli rozdz. 1); „opcjonalnie” zamiast „opcj.”. Oba zapisane w §0.

| Akcja | Wynik | Jak było |
|---|---|---|
| Legenda „Zapis:” | Usunięta z książki i z generatora | Sama na str. 5 |
| Nazwy sosów | 14 zmian, np. „Tajski kurczak z bazylią” → „Tajski sos z bazylią”, „Kurczak w sosie romesco” → „Sos romesco”. Bez zmian: chili verde, ragu z indykiem, goleń (mięso dusi się w sosie), dak galbi, tikka masala, gulasz meksykański | Nazwy z mięsem |
| Sprawdzone połączenia | 25 przepisów: linia „*Sprawdzone: mięso · baza · dodatek*” pod tytułem; tabela w rozdz. 1 usunięta | Tabela w rozdz. 1 |
| Rozdz. 4 Białko | Podrozdziały: **Drób** (kurczak, indyk, kaczka) · **Czerwone mięso** (wołowina, wieprzowina) · **Ryby i zamienniki mięsa** (zakup i filetowanie, tofu) · **Marynaty** (tabela czasów, nocna, do drobiu, do czerwonego mięsa, do ryb, dorada i tofu) | „Mięso i białko”, marynaty rozrzucone po stronach |
| Tabela czasów marynowania | 11 wierszy, czasy z przepisów (np. kurczak krótka ok. 2 h+, wieprzowina min. 30 min – najlepiej 3 h lub noc, sandacz 15–30 min, filety 15–20 min, tofu 10–15 min, dorada: czas nie podany) | – |
| Rozdz. 5 Sosy | Podrozdziały wg rodzaju dania: **Stir-fry** (5) · **Gochujang** (4) · **Inne azjatyckie** (2: tajski z bazylią, mango-paprykowy) · **Curry** (4, z sosem orzechowym) · **Ramen** (2) · **Gulasze** (4) · **Sosy europejskie** (4) | Jeden ciąg / „Wok” |
| Spis treści | 3 poziomy z wcięciami: rozdział (pogrubiony) → podrozdział (kapitaliki, kolor) → przepis (wcięty) | Podrozdziały wyglądały jak błąd |
| Strony poziome | Przepis z tabelą idzie na poziome A5 (ramka i fale się dopasowują): rosół z resztek udek (2 str.), czasy marynowania (2 str.), tort (4 str.) | Tabele ściśnięte w pionie |
| „opcjonalnie” | 67 zamian | „opcj.” |
| Kopie | `archive/backup/md2tex-2026-12-09.py`, `archive/backup/przepisnik-2026-12-09-modular.md` | – |

**Sprawdzone naprawdę:** build bez błędów i bez overfull; 71 stron (63 pionowe, 8 poziomych); linki: 0 zepsutych; brak przelewów na prawie puste strony (krótkie są tylko Indyk i Kaczka – jeden temat na stronę). Obejrzane: spis treści, tabela czasów, rosół, tort (strony poziome).
**Drobne zmiany, by uniknąć przelewów:** honey-gochujang nie jest pierwszy w „Gochujang”; w chili verde i korean usunięte powtórzenia (dodatek był już w linii „Sprawdzone”); marynaty dorady i tofu na wspólnej stronie (to samo danie).

**Do decyzji:**

| # | Akcja | Pilność | Jak jest | Jak będzie | Decyzja |
|---|---|---|---|---|---|
| 1 | Grupy sosów | średnia | 7 podrozdziałów jak wyżej | Popraw nazwy lub przydział (np. sos orzechowy w Curry?) | zostawić, chyba że coś nie pasuje |
| 2 | Pod-podrozdziały (np. Azjatyckie → Stir-fry / Gochujang / Curry / Ramen) | niska | Jeden poziom | Dodatkowy poziom w spisie treści | nie – spis już czytelny |
| 3 | Tort na 4 stronach poziomych | niska | Cały przepis poziomo (tabela na górze) | Tylko tabela poziomo, kroki pionowo | zostawić |
| 4 | Commit | – | Niezacommitowane | Na Twoją prośbę | czekam |

## 2026-12-09 17:41 Nowy układ książki: wykonane

**Decyzje:** tak: 1, a, c; b → jeden rozdział „Sosy”; 3 nie (pliki zostają po angielsku).

| Akcja | Wynik | Jak jest teraz |
|---|---|---|
| Układ | 1 Skomponuj swój obiad · 2 Bazy · 3 Śniadania · 4 Mięso i białko · 5 Sosy · 6 Dodatki · 7 Sałatki · 8 Desery | `workplace/source/przepisnik.md`, PDF przebudowany: 66 stron (było 55) |
| Rozdz. 1 | 5 kroków + tabela 26 sprawdzonych połączeń (sos, mięso, baza, dodatek), każdy wiersz linkuje do sosu | Nowy |
| Mięso i białko | Marynata nocna, Kurczak (6 sposobów), Indyk, Kaczka, Wołowina, Wieprzowina, Ryby: zakup i filetowanie, Ryba: marynaty, Tofu | Przygotowanie mięsa było w każdym przepisie; „Ryby” były rozdziałem 9 |
| Sosy | 25 przepisów w jednym rozdziale (kolejność: wok, curry, ramen, duszone); etykiety **Baza** i **Mięso** z linkiem; kroki bez zmian | 5 rozdziałów (Wok, Curry, Ramen, Gulasze) |
| Curry | Kurczak + sandacz scalone w „Czerwone curry z bakłażanem i cukinią”: wspólne składniki, osobne kroki 3 (kurczak) i 4 (sandacz) | Dwa przepisy |
| Dodatki / Sałatki | Osobne rozdziały, tekst bez zmian | Jeden rozdział |
| Baza ze słoika | Opcj., w rozdz. 1 i na początku Baz | – |
| Kopia | `archive/przepisnik-2026-12-09-v7.md` | – |
| Pilot | Usunięty (zastąpiony pełną wersją) | `workplace/source/pilot/` |
| Lekcja, log | §0: nowy układ i wzór przepisu sosu; `wiki/log.md`: wpis | – |

**Sprawdzone naprawdę:**
- Treść: porównanie słów stara/nowa wersja – ubyły tylko duplikaty ze scalonego curry i nazwy starych rozdziałów; doszły słowa z rozdz. 1 i etykiet. Linki: 0 zepsutych.
- Build: 0 błędów, 0 overfull. Strony obejrzane: rozdz. 1 (tabela), Kurczak, sosy.

**Odstępstwo:** chili verde zostało w oryginalnym zapisie (bez etykiet Baza/Mięso) – z etykietami przelewało się o 1 linię na prawie pustą stronę.

**Do decyzji:**

| # | Akcja | Pilność | Jak jest | Jak będzie | Decyzja |
|---|---|---|---|---|---|
| 1 | Legenda „Zapis:” sama na str. 5 | niska | Spis treści urósł do 2 stron, legenda przeszła na nową stronę | Legenda nad spisem treści (zmiana w `md2tex.py`) | tak |
| 2 | Doenjang ramen przelewa 13 słów na następną stronę | niska | Było tak też w starej wersji (66 słów) | Bez zmian | zostawić |
| 3 | Nazwy sosów bez mięsa (jak curry, honey-gochujang) | średnia | Pozostałe tytuły z mięsem, np. „Tajski kurczak z bazylią” | Np. „Tajski sos z bazylią” – zmienia tytuły z Twoich notatek | nie |
| 4 | Commit | – | Zmiany niezacommitowane | `book: modular layout` przy `/collapse` lub na prośbę | czekam |

## 2026-12-09 17:23 Nowy układ książki: pilot (punkt 8)

**Decyzje:** tak: 1–9; w punkcie 5 baza ze słoika oznaczona jako **opcj.**

| Akcja | Wynik | Jak jest teraz |
|---|---|---|
| Reguła: repo po polsku | Dopisana do `CLAUDE.md` (Output style) i §0 `lesson-learnt.md`; lokalna, Brain: nie | Odpowiedzi, `output.md`, nowe wpisy po polsku; istniejące pliki nadal po angielsku |
| Kopia książki | `archive/przepisnik-2026-12-09-v7.md`, identyczna z oryginałem (`cmp`) | Książka `przepisnik.md` i PDF **nietknięte** |
| Pilot | `workplace/source/pilot/przepisnik-pilot.md` → `przepisnik-pilot.pdf` (26 stron, 0 błędów, 0 overfull) | Osobny plik, generator bez zmian |
| Rozdział 1 „Skomponuj swój obiad” | 5 kroków (baza **opcj.** ze słoika, mięso, sos, dodatek, sałatka **opcj.**) + tabela sprawdzonych połączeń | Nowy |
| Rozdział „Mięso i białko” | Marynata nocna (przeniesiona), Kurczak (krojenie, marynata nocna i krótka), Wołowina (krojenie, obsmażanie) | Przygotowanie mięsa było w każdym przepisie |
| Sosy | Honey-gochujang, czerwone curry, gulasz meksykański: etykiety **Baza** i **Mięso** na górze, kroki bez zmian, link do rozdziału mięsa | Przepisy całe |
| Dodatki / Sałatki | Dwa osobne rozdziały, tekst bez zmian | Jeden rozdział „Dodatki” |

**Odstępstwa od propozycji (do Twojej oceny):**

| # | Co | Dlaczego |
|---|---|---|
| a | Linia „Sprawdzone połączenia” pod każdym sosem **usunięta**; połączenia są tylko w tabeli rozdziału 1 | Etykiety Baza + Mięso + podtytuł już podają sprawdzone połączenie; dodatkowa linia przelewała gulasz na prawie pustą stronę |
| b | Podrozdziały sosów jako osobne rozdziały („Sosy: wok”, „Sosy: curry”, „Sosy: dania duszone”) | Generator nie ma podrozdziałów; tak nie trzeba go zmieniać |
| c | „Czerwone curry z kurczakiem, bakłażanem i cukinią” → „Czerwone curry z bakłażanem i cukinią” | Sos bez mięsa w nazwie; w pełnej wersji curry z kurczakiem i z sandaczem to ten sam sos, dwa połączenia (scalić?) |

**Sprawdzone naprawdę:** build PDF, log bez błędów, strony obejrzane (rozdz. 1, Kurczak, wok, gulasz), brak stron przelewowych poza krótkimi stronami mięsa (Wołowina 36 słów: z założenia, jeden temat na stronę).
**Uwaga:** strony „Mięso i białko” są krótkie (pół strony lub mniej), bo każdy przepis zaczyna się od nowej strony.

**Pytania:**
1. Pilot OK? Jeśli tak, robię resztę (~30 przepisów).
2. Odstępstwa a, b, c: tak/nie?
3. Przetłumaczyć istniejące pliki Claude (`CLAUDE.md`, `lesson-learnt.md`, wiki) na polski? Koszt: jednorazowo duża edycja; synchronizacja z Brain (po angielsku) wymaga wtedy tłumaczenia przy każdym `/collapse`. Rekomendacja: **nie**, tylko nowe wpisy po polsku.

## 2026-12-09 17:10 Book layout: "Skomponuj swój obiad" (proposal)

**Your idea:** each part of a dinner gets its own chapter: base (stock) → meat or protein → sauce → filling → salad. Instead of 30 finished dishes, the book shows the parts and how to combine them.

**Effect on the key constraint (size and effort):** this rewrites most of the book (~660 lines, 44 recipes). About 30 dinner recipes have to be split into three or four parts. Their steps are interleaved today (meat out, sauce, meat back), so each split is real editing work, not a move. The book's length stays about the same, maybe a few pages shorter because shared steps appear once. Nothing has been handed out yet (no checksums recorded), so nothing is frozen.

**Main risk:** the book may only contain what you actually cooked. A free "pick any meat with any sauce" grid would claim combinations nobody tested. That is why item 6 lists the tested combinations separately.

### Proposed chapter order

| # | Chapter | Contents (from the current book) |
|---|---|---|
| 0 | **Skomponuj swój obiad** (new, 1–2 pages) | Four steps: base → meat → sauce → filling, plus salad. Note: no own base → stock from a jar (chicken or beef) |
| 1 | **Bazy** | 7 stocks + chili paste (unchanged) |
| 2 | **Śniadania** | Shakshuka (unchanged) |
| 3 | **Mięso i białko** (new) | Per protein (chicken, turkey, duck, beef, pork, fish, tofu): how to cut, how to marinate, how to fry. The overnight marinade and fish filleting move here |
| 4 | **Sosy** | All current dinner recipes reduced to the sauce: vegetables, spices, stock, order of steps, where the meat goes back in. Subchapters: wok, curry, ramen, stews |
| 5 | **Dodatki** | Fillings: rice with cloves, lime-coriander rice, puree (+ noodles, tortillas where recipes use them) |
| 6 | **Sałatki** | Pumpkin salad, rocket salad (as a subchapter of 5 or its own chapter) |
| 7 | **Desery** | Unchanged |

### Decisions

| # | Action | Urgency | How it is now | How it will be | Decision |
|---|---|---|---|---|---|
| 1 | Adopt the modular layout above | high | Chapters by cuisine or technique (wok, curry, ramen, stews) | Chapters by component; the current subchapters survive inside **Sosy** | yes |
| 2 | New chapter **Mięso i białko** | high | Prep is repeated in each recipe, the marinade is a base, fish is chapter 9 | One section per protein; recipes link to it | yes |
| 3 | Name for "wypełnienie" | medium | Dodatki | **Dodatki** (the usual word; covers rice, potatoes, noodles). Alternatives: "Podstawa", "Węglowodany" | Dodatki |
| 4 | Salads | low | Inside Dodatki | Own chapter **Sałatki**, right after Dodatki | own chapter |
| 5 | Jar stock note | low | Not in the book | One line in chapter 0 and in Bazy (your words: "you can buy a chicken or beef base in a jar") | yes |
| 6 | Combinations: only tested ones | high | Each recipe = one tested combination | Each sauce ends with **Sprawdzone połączenia:** the meat, base and filling actually cooked with it. Other pairings only as "spróbuj też" if you say so | tested only |
| 7 | Dishes where meat and sauce are one process (pulled chicken, braised shank, ragu, mushroom shank) | medium | Whole recipe | Stay whole under **Sosy → dania duszone**, with the meat inside the recipe | keep whole |
| 8 | How to do it | medium | — | Back up first. Pilot 3 recipes (one each: wok, curry, stew), render the PDF, you judge it, then do the rest | pilot first |
| 9 | Chili idea | — | `workplace/idea/chili-indyk-azjatycka-marynata.md` | Put on hold as you asked; untouched | hold |

**Verified:** chapter list and recipe structure read from `workplace/source/przepisnik.md`. The generator already handles tables, so the overview page in chapter 0 needs no generator change. Nothing has been edited or built yet.
