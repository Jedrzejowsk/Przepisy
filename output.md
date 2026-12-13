## 2026-12-13 14:00 CET Rosół z kurczaka wstawiony do książki

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Konflikt | brak (książka = oryginał) | – |
| Wstawienie | przepis z reworku | `przepisnik.md`, Bazy → Płynne |
| Kopia książki | `archive/przepisnik-2026-12-13-v12.md` | archive |
| Układ stron | składniki pionowo, tabela + gaza poziomo | s. 6–8 |
| Build | rc=0, 0 overfull, 65 stron | PDF; s. 6–9 obejrzane |
| Wiki | `home-stocks.md`, indeks, log | wiki |
| Plik reworku | `archive/rework/rosol-z-kurczaka-2026-12-13.md` | archive |

**Poprawki składu (generator):**
1. Ramka składników rosołu łamała się między stronami, bo tytuł szedł w poziom razem z tabelą. Teraz tytuł idzie w poziom tylko, gdy tabelę poprzedza sam podtytuł (tort, tabela marynat bez zmian).
2. „Gaza po użyciu” zostawała sama na prawie pustej stronie pionowej. Teraz krótki tekst po tabeli zostaje na stronie poziomej.

Sprawdzone porównaniem `.tex`: zmiany dotyczą tylko rosołu.

**Znalezione przy okazji (starsze):** s. 47 – „Tajski sos z bazylią”: „Uwagi” i „Białko” przelewają się na osobną stronę (58 słów). Do decyzji: zostawić (jak doenjang) czy skrócić/przenieść?

## 2026-12-13 13:54 CET Rework: Rosół z kurczaka

Zmiany są w `workplace/rework/rosol-z-kurczaka.md` (status: w trakcie); książka jeszcze nietknięta. Oryginał: `archive/rework/rosol-z-kurczaka-2026-12-13-original.md`.

| Element | Było | Jest |
|---|---|---|
| Resztki | z 4 kg udek | to **albo** 2 karkasy + skrzydełka |
| Marchew / pietruszka | 2 / 2 | 1 duża / 1 duża |
| Por / cebula | 2 / 2 | 1 / 1 duża |
| Czosnek | 5 ząbków | główka na pół, nieobrana |
| Liście laurowe / ziele | 3 / 5 | 5 / 7 |
| Etap 0 | – | opcjonalne oczyszczanie |
| Same kości | 1 h | 3–4 h |
| Warzywa + przyprawy | osobno, bez czasu końca | razem, ostatnie 2–4 h |
| Czas całkowity | ok. 4 h | ok. 5–6 h |
| Cedzenie | sito lub gaza | gaza (polecam) lub sito |
| Gaza po użyciu | – | 4 kroki na końcu |

**Szczegóły**
1. Nóżki z karkasów: obrać z mięsa, mięso jako białko w innym przepisie (link do Drobiu), w „Przygotowaniu”.
2. Etap 0: zagotować resztki na dużym ogniu, wylać wszystko, wyczyścić pod zimną wodą (opcjonalnie).
3. Gaza dopisana też jako składnik „Do cedzenia”.
4. Czas całkowity 5–6 h wyliczyłem (3–4 h kości + ok. 2 h warzywa); pozostałe liczby są Twoje.
5. Zostawione bez zmian: seler, 10 ziaren pieprzu, opcjonalne zioła i imbir, zdanie „kości… oczyść – nie trzeba bardzo dokładnie”, etapy soli i przechowywania.

**Do decyzji:** napisałeś „warzywa, gdy kończymy za 2–4 h”, a potem „warzywa 2 h”. Wpisałem: „gdy do końca zostały 2–4 h … zwykle ok. 2 h”. Tak zostawić?

## 2026-12-13 13:44 CET Instrukcja: odstępy

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Odstęp tekst – lista | 12 pt (był ~4 pt) | s. 5 |
| Odstęp między krokami | 7 pt (był 2 pt) | s. 5 |
| Odstęp między akapitami | + mały odstęp | s. 5 |
| Build | rc=0, 0 overfull, 65 stron | s. 5 obejrzana, mieści się |

Zmiana dotyczy tylko rozdziału Instrukcja (`ROOMY` w `md2tex.py`); listy w przepisach bez zmian.

## 2026-12-13 13:43 CET Instrukcja v2, sierotki, tytuł

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Sierotki (a, i, o, u, w, z) | 32 → 0 w całej książce | `md2tex.py` (twarda spacja) |
| Instrukcja | synonimy, słoik, akapit zachęty | rozdz. 1, s. 5 |
| Tytuł | „Książka Kucharska” | strona tytułowa, metadane PDF |
| Build | rc=0, 0 overfull, 65 stron | PDF; s. 1 i 5 obejrzane |

**Sierotki:** objęte także „w” i „z” (polska reguła składu, nie tylko samogłoski). Sprawdzone na tekście PDF: żadna linia nie kończy się jednoliterowym słowem (3 trafienia to rozstrzelone paginy „d o dat k i”, nie tekst).

**Zmiany w Twoim tekście** (powtórzenia → synonimy):
1. „na wiele sposobów” → „na różne sposoby” (Twoja propozycja).
2. „gdy tworzę dania” → „gdy tworzę potrawy”.
3. Krok 2: „Nie trzeba dawać żadnej bazy, ale poprawia ona” → „Nie jest ona konieczna, ale poprawia”; dopisane „Gotowy bulion można też kupić w słoiku.”
4. Krok 3: „Mając źródło białka” → „Mając białko” (źródło białka jest już w kroku 1).
5. Krok 4: „Sos i białko podaję” → „Całość podaję”.
6. Krok 5: „uzupełniam danie również o sałatkę” → „dokładam do posiłku również sałatkę” („uzupełniam” jest w kroku 3).
7. Akapit końcowy: przecinek po „Oczywiście”; „to dobrze najpierw” → „dobrze jest najpierw”.

**Tytuł:** zmieniony w źródle, w komentarzach motywu i w `design/preview.tex`. Nazwy plików (`przepisnik.md`, `przepisnik.pdf`) bez zmian.

## 2026-12-13 13:37 CET Instrukcja: nowy tekst

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Rozdział 1 | Twój tekst, 2 akapity + 5 kroków | `przepisnik.md` |
| Kolejność kroków | Białko, Baza, Sos, Dodatek, Sałatka | s. 5 |
| Build | rc=0, 0 overfull, 65 stron | PDF, s. 5 obejrzana |

**Uzupełnione miejsca** (do akceptacji):
1. „Dostępne opcje można znaleźć -” → „…w rozdziale [Białko]”.
2. Twój nawias → „Nie trzeba dawać żadnej bazy, ale poprawia ona głębię smaku, a gotując rosół, dostarczam w ten sposób kolagenu.”
3. „wzmianka gdzie są” → „powstaje sos: [Sosy]”.
4. „wzmianka o dziale” → „: [Dodatki]”.
5. Sałatka → „: [Sałatki]”.

**Poprawki językowe:** „źródło białko” → „źródło białka”; „podaje” → „podaję”; „danię” → „danie”; przecinki przed „a” i przy „gdy tworzę dania”. Dodane pogrubione słowa na początku kroków (jak wcześniej), linki w kolorze akcentu.

**Usunięte z Instrukcji:** zdanie o bazie ze słoika (zostaje na początku rozdziału Bazy) i stara lista (kaczka, królik…). Punkt 5 review z 13:20 jest przez to nieaktualny.

## 2026-12-13 13:33 CET Dlaczego Instrukcja była pozioma

**Przyczyna:** błąd w `md2tex.py` (`table_first`). Dla nagłówka rozdziału generator szukał pierwszego przepisu w całym pliku, a nie w tym rozdziale. „Instrukcja” nie ma przepisów, więc trafiał na pierwszy przepis Baz. Po zmianie kolejności jest nim „Rosół z kurczaka”, który zaczyna się tabelą, więc strona Instrukcji też poszła w poziom. Wcześniej pierwszy był Paitan (bez tabeli), dlatego błąd się nie pokazywał.

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Poprawka | szukanie tylko w obrębie rozdziału | `md2tex.py` `table_first` |
| Instrukcja | pionowo | s. 5 |
| Bazy | otwarcie poziomo razem z rosołem | s. 6–8 (jak Desery z tortem) |
| Build | rc=0, 0 overfull, 65 stron | PDF |

Poziome strony teraz: Bazy + rosół (3), tabela marynat (1), Desery + tort (2). Brak prawie pustych stron (sprawdzone skanem). Pierwsza próba (Bazy w pionie) zostawiała stronę rozdziału z jednym zdaniem (17 słów), dlatego Bazy otwierają się poziomo. Strony 5 i 6 obejrzane na podglądzie.

## 2026-12-13 13:28 CET Spis treści: Bazy i Sosy

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Bazy: podział | Płynne, Pasty | rozdz. 2 + spis treści |
| Płynne: kolejność | kurczak, kaczka, wołowe, rybny, królik | rozdz. 2 |
| Zmiana nazwy | „Rosół z kurczaka” (był: z resztek udek) | przepis + linki |
| Stir-fry z kremem tofu | bez „16 porcji” | przepis + linki |
| Sosy: kolejność | Inne azjatyckie po Ramen | rozdz. 5 + spis treści |
| Build | rc=0, 0 overfull, 65 stron (było 63) | PDF |

Sprawdzone mechanicznie: poza nazwami i nagłówkami „Płynne”/„Pasty” żadna linia treści nie zniknęła ani nie doszła (porównanie z `archive/przepisnik-2026-12-13-v9.md`); wszystkie linki wewnętrzne działają; brak prawie pustych stron. Spis treści obejrzany na podglądzie. +2 strony to nowe strony podrozdziałów.

Do potwierdzenia: **paitan** (też z kurczaka) postawiłem zaraz po rosole, przed kaczką. Kolejność wołowych bez zmian: goleń, potem pręga.

## 2026-12-13 13:24 CET Podziękowania: nazwa, skład, podpis

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Nazwa | z powrotem „Podziękowania” | `przepisnik.md` |
| Nowe zdanie | osobny akapit po „Mam nadzieję…” | `przepisnik.md` |
| Podpis | prawy dolny róg tekstu, kursywa, kolor akcentu | `przepisnik.md` + `md2tex.py` |
| Skład | prosto, 11,5/17 pt, bez przenoszenia wyrazów | `md2tex.py` |
| Build | rc=0, 0 overfull, 63 strony | PDF, s. 2 sprawdzona wizualnie |

Podpis jest w źródle jako ostatnia linia `*Grzegorz Jędrzejowski*`; generator zamienia ostatnią linię kursywą w podpis. Propozycje review (1–11) z wpisu 13:20 nadal czekają na decyzję.

## 2026-12-13 13:20 CET Review przepiśnika + Wstęp

**Zrobione: Wstęp**

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Podziękowania → Wstęp | Twój tekst, strona 2 | `przepisnik.md`, PDF |
| Generator | nazwa strony z nagłówka | `md2tex.py` |
| Build | rc=0, 0 overfull, 63 strony | `przepisnik.pdf` |
| Kopia przed zmianą | `archive/przepisnik-2026-12-13-v8.md` | archive |

Poprawki w Twoim tekście (do akceptacji): „kieruje” → **„kieruję”**; „cel - danie” → „cel – danie” (półpauza jak w całej książce). Usunięta dawna treść: ChatGPT/Claude, fora, „gotuję na oko, ilości się zmieniają”. Wygląd bez zmian (kursywa, wyśrodkowane w pionie). Sprawdzone na wyrenderowanej stronie.

**Review: propozycje** (cała książka przeczytana; mechanicznie: linki, myślniki, „opcj.”, puste strony – czysto)

| # | Akcja | Pilność | Rekomendacja |
|---|---|---|---|
| 1 | Makro przyklejone do kroku 4 | wysoka | tak |
| 2 | Korean stir-fry: linia „Sprawdzone” | średnia | tak |
| 3 | Zwroty redakcyjne usunąć | średnia | tak |
| 4 | Chili verde: składniki i etykiety | średnia | tak |
| 5 | Instrukcja: duplikat, „Mięso”, królik | niska | tak |
| 6 | Ujednolicić pisownię | niska | tak |
| 7 | Słowa potoczne | niska | tak |
| 8 | Drobne sformułowania | niska | tak |
| 9 | Pasta chili, brakujące linki | niska | tak |
| 10 | Skrócić podtytuł stir-fry 16 porcji | niska | tak |
| 11 | WIELKIE LITERY (NIE, PARTIAMI…) | – | nie, zostają |

**Szczegóły**
1. *Teraz:* w „Sosie cytrynowo-oliwkowym” (s. 51) linia „Makro (bez dodatków)” renderuje się jako ciąg kroku 4 (brak pustej linii w źródle). *Będzie:* osobny akapit.
2. *Teraz:* „sprawdzone: wieprzowina lub wołowina, ryż” w podtytule; jedyny sos bez osobnej linii. *Będzie:* `*Sprawdzone: wieprzowina lub wołowina · bulion · ryż*`.
3. *Teraz:* „Warianty z notatki:” (ryż), „nie podany” (tabela marynat, dorada), „ilość nie ustalona” (Korean, baza). *Będzie:* „Warianty:”, „–”, „tyle, by podgrzać i połączyć składniki”.
4. *Teraz:* kurczak smażony na maśle klarowanym, w składnikach tylko oliwa; brak etykiet Baza/Mięso. *Będzie:* masło klarowane w składnikach; `**Baza:**` bulion ~300 ml, `**Mięso:**` udka z linkiem do Drobiu.
5. *Teraz:* zdanie „Opcjonalnie: jeśli nie masz własnego…” w Instrukcji i w Bazach; krok 2 „Mięso” wymienia królika (w Białku go nie ma). *Będzie:* zdanie tylko w Bazach; krok 2 „Białko”, bez królika.
6. *Teraz:* „Konbu” (1×) vs „kombu” (3×); „mleko kokosowe” (4×) vs „mleczko” (4×); „ewent.” (13×). *Będzie:* „kombu”, „mleko kokosowe”, „ewentualnie” (lub „opcjonalnie”, gdy o to chodzi) – jak przy „opcj.”.
7. *Teraz:* „sandacz – go-to”, „mrożona OK”, „max 7 min”. *Będzie:* „sandacz – najczęściej”, „może być mrożona”, „najwyżej 7 min”.
8. *Teraz:* bulion wołowy „ma dłuższe czasy… ale zajmuje więcej czasu” (tautologia); szakszuka „upewnij się, że żadne nie jest zepsute, ale nie sprawdzaj ich nad patelnią”; „piórka lub piórka z półkrążków”; hokkaido „w paski) 900 g – cienkie paski”. *Będzie:* „gotuje się dłużej, ale wychodzi lepszy”; „każde jajko sprawdź poza patelnią”; „piórka”; jedno „cienkie paski”.
9. *Teraz:* makaron: „pasty chili lub domowej pasty z czosnkiem” (to ta sama pasta, U9); „marynata nocna” bez linku w sosie mango; marynata w tajskim ramenie bez linku. *Będzie:* „pasty chili z czosnkiem” z linkiem; linki do Marynat.
10. *Teraz:* podtytuł powtarza ryż, który jest też w „Sprawdzone”. *Będzie:* `*Kurczak, warzywa, kremowy sos tofu*`.
11. Wersaliki to Twoje ostrzeżenia, a nie błąd; rekomendacja: zostawić.

Skutek dla procesu: tylko edycja `przepisnik.md` + przebudowa (~1 min); liczba stron prawdopodobnie bez zmian (sprawdzę skanem pustych stron).

**Luki w treści – tylko Ty możesz uzupełnić** (nie zmieniam bez Twoich danych)
- Curry z masłem orzechowym: krok 4 zapisany przez analogię.
- Marynata nocna: ilości oleju sezamowego i proszków.
- Szakszuka: ilość kurkumy, minuty pod przykryciem.
- Korean stir-fry: ilość bulionu.
- Ocet do ryżu: ilość.
- Tort: mała wersja nieprzetestowana – zostaje w książce?

## 2026-12-13 13:14 CET Brain: przyjęte reguły (1–9)

| Akcja | Wynik | Gdzie teraz |
|---|---|---|
| Format tabel (1) | przyjęty wariant Brain | `CLAUDE.md` Output style |
| Reguły 2–8 | dopisane | `CLAUDE.md` Output style, Knowledge files |
| Wiersze §0 | 10 nowych, 1 stary usunięty | `lesson-learnt.md` §0 |
| Środowisko | zegar CET, limit wyszukiwań | tabela środowiska §0 |
| Style do unikania | lista startowa | Part B |
| Odrzucone 10–11 | zapisane, bez ponownych propozycji | „Brain rules declined” |
| Brain | synced `ec0bcb1` → `f6171da` | tabela środowiska §0 |

Kopie zapasowe sprzed zmian: `/private/tmp/claude-501/s/116535986012/scratchpad/CLAUDE.md`, `/private/tmp/claude-501/s/116535986012/scratchpad/lesson-learnt.md`. Nie zatwierdzone (commit przy `/collapse` lub na prośbę).

## 2026-12-13 13:10 Brain: nowe reguły od ec0bcb1 (10 commitów, do f6171da)

**Konflikt (do Twojej decyzji):** format tabel propozycji.
- *Projekt (CLAUDE.md):* tabela 5 kolumn **akcja | pilność | jak jest | jak będzie | decyzja**.
- *Brain (nowy):* tabele max 4 kolumny, ~8 słów w komórce, bez zdań; propozycje **# | akcja | pilność | rekomendacja** + lista „Szczegóły” (*teraz:* / *będzie:*).
- Rekomendacja: wersja Brain (krótsze, czytelniejsze tabele). Poniżej użyty już format Brain jako podgląd.

| # | Akcja | Pilność | Rekomendacja |
|---|---|---|---|
| 1 | Format tabel (konflikt powyżej) | średnia | tak, wersja Brain |
| 2 | Język: terminy techniczne, bez retro-tłumaczenia | niska | tak |
| 3 | Strefa czasowa w nagłówkach `output.md` | niska | tak |
| 4 | Koniec tekstem ≠ zadanie skończone | średnia | tak |
| 5 | Budżety subagentów, czekać na wszystkie | niska | tak |
| 6 | Zakres lekcji: tylko praca Claude'a | niska | tak |
| 7 | Grafika: zoom, nazwane style do unikania | średnia | tak |
| 8 | Publikować tylko sprawdzony pojedynczy plik | niska | tak |
| 9 | Drobne wiersze §0 (eliminacja, paywall, limit wyszukiwań) | niska | tak |
| 10 | `TODO.md` w katalogu głównym | niska | nie |
| 11 | Leak guard, `changes.md`, VS Code parent repo | – | nie |

**Szczegóły**
1. *Teraz:* 5 kolumn ze zdaniami. *Będzie:* CLAUDE.md → Output style zastąpiony tekstem z Brain; wiersz §0 zaktualizowany.
2. *Teraz:* reguła „język: polski” (lokalna). *Będzie:* dopisek: kod, ścieżki i ugruntowane terminy (push, commit, build) bez tłumaczenia; zmiana języka dotyczy tylko nowych treści.
3. *Teraz:* `## YYYY-MM-DD HH:MM temat`. *Będzie:* `## YYYY-MM-DD HH:MM CET temat`. Sprawdzone: zegar maszyny = CET (lokalny), więc wystarczy `date`; zapis w tabeli środowiska §0.
4. *Teraz:* brak. *Będzie:* przed „gotowe” sprawdzić kroki zadania wg listy; otwarty krok bez blokady = kontynuuj.
5. *Teraz:* brak. *Będzie:* każdy brief subagenta z budżetem (kroki, wyszukiwania); raport dopiero po sprawdzeniu każdego szkicu. Wiersz środowiska „limit wyszukiwań wspólny”.
6. *Teraz:* brak. *Będzie:* lekcje kalibrują pracę Claude'a ze mną; zmiany w skryptach (`md2tex.py`) idą do open items, nie jako reguły.
7. *Teraz:* „oceniaj na wyrenderowanych stronach”. *Będzie:* + przycinanie/zoom gęstych stron skryptem; lista konkretnych stylów do unikania w Part B (uzupełniana po szkicach). Dotyczy motywu książki.
8. *Teraz:* materiał opublikowany zamrożony. *Będzie:* + przed udostępnieniem PDF sprawdzić, że ten jeden plik działa samodzielnie.
9. *Teraz:* brak. *Będzie:* 3 wiersze §0: nie przypisywać przez eliminację; nie iść za przekierowaniami do paywall-proxy; limit wyszukiwań wspólny dla subagentów. `.DS_Store`: już w globalnym ignore (sprawdzone `git check-ignore`), więc tylko wiersz informacyjny.
10. *Teraz:* zadania w „Open items” §0. *Będzie:* bez zmian; `TODO.md` dublowałby open items.
11. Nie dotyczy: brak wyników bazowych do pobicia, brak forka frameworka, repo nie jest podfolderem.
