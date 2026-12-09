
## 2026-12-09 20:36 Obiad = wariant „Gulaszu meksykańskiego” – rework

**Poprawka przyjęta** (zapisana w §0): to nie nowy pomysł, tylko wariant przepisu z książki, więc trasa `/rework`. Poprzednia odpowiedź (20:32) jest nieaktualna w pkt 1 i 10.

### Zrobione

| Akcja | Wynik | Jak jest teraz |
|---|---|---|
| `/rework` start | `workplace/rework/gulasz-meksykanski.md` | kopia przepisu z książki, **zweryfikowana bajt w bajt** (1453 B); status `w trakcie` |
| Snapshot oryginału | `archive/rework/gulasz-meksykanski-2026-12-09-original.md` | baza do sprawdzenia konfliktów przy wstrzykiwaniu |
| Notatka z obiadu | wiersz w „Zmiany i notatki” | Twoje słowa, część przepisu **niezmieniona** |
| Książka, wiki, idea chili | bez zmian | – |

### Książka a obiad – różnice

| Element | Książka | Obiad |
|---|---|---|
| Mięso | 800 g wołowiny, kostka, oliwa | 1,2 kg indyka w marynacie nocnej + mąka ziemniaczana |
| Bulion | 500 ml wołowy / warzywny | 300 ml rosołu kaczego |
| Papryka i pomidory | 2 papryki, puszka pomidorów, koncentrat | słoik leczo (papryka, pomidory, cebula, cukinia) |
| Dodatkowe warzywa | – | cukinia, boczniaki |
| Przyprawy | kmin, papryka wędzona, ostra papryka, oregano, kakao (opcj.) | pasta paprykowa, kurkuma, kmin, czosnek granulowany, kakao, ciemny sos sojowy, ocet ryżowy, liście limonki |
| Czosnek | 3 ząbki | granulowany (+ z marynaty) |
| Fasola | czerwona, 1 puszka | czerwona, z puszki |
| Kolejność | mięso → cebula, papryki → przyprawy → pomidory, fasola, bulion, mięso → 60–90 min pod przykryciem | mięso → cebula z przyprawami → boczniaki + ocet → cukinia + fasola → bulion → kakao, sojowy → mięso po doprawieniu → kaffir, pod przykryciem |
| Podanie | ryż, tortille, komosa | ryż z goździkami i anyżem |

### Do decyzji

| # | Akcja | Pilność | Jak jest teraz | Jak będzie | Decyzja |
|---|---|---|---|---|---|
| 1 | Forma wariantu w przepisie | wysoka | jeden zestaw składników (wołowina) | przepis bez zmian + **„Wariant (indyk, leczo):”** z osobną listą składników i krótkimi krokami; linia „Sprawdzone:” uzupełniona o: indyk (marynata nocna) · bulion z kaczki · ryż z goździkami i anyżem | **tak** (zostaje sprawdzona wersja wołowa) |
| 2 | Pomysł `chili-indyk-azjatycka-marynata.md` | średnia | baza chili nieugotowana; marynata zużyta w tym obiedzie | idea do `archive/idea/` z dopiskiem „marynata użyta w gulaszu meksykańskim (rework)”; nieprzetestowana baza chili zostaje w archiwum | **tak** |
| 3 | Marynata a „Marynata nocna” | średnia | książka bez ilości oleju i przypraw | Twoje gramy jako ilości marynaty nocnej (osobny `/rework marynata`) | **tak**, jeśli czosnek i imbir były w proszku (pytanie A) |
| 4 | Ryż: ½ gwiazdki anyżu | niska | brak w „Ryż z goździkami” | dopisek w linii wariantów (osobny `/rework`) | **tak** |
| 5 | `/ingest` – krok dopasowania (dawne P1) | średnia | brak | jak w P1, plus: dopasowanie po **schemacie dania**, trasa → `/rework`, gdy pasuje przepis z książki | **tak**; czas: +1 przegląd spisu treści na ingest |

### Pytania (zostają z 20:32)
- **A.** Czosnek 13 g i imbir 8 g w marynacie – proszek czy świeże?
- **B.** Kiedy leczo? Czy „baza przypraw” do cebuli to pasta paprykowa + kurkuma + kmin, a „dodać bazę” to rosół?
- **C.** Ilości, które pamiętasz (reszta „na oko”).
- **D.** Jak wyszło i co zmienić? Ile czasu pod przykryciem?

## 2026-12-09 20:32 Ingest obiadu: indyk z cukinią, boczniakami i leczo – dopasowanie i konflikty

Nic jeszcze nie zapisane (ani idea, ani książka, ani wiki). Najpierw sprawdzenie, co już istnieje.

### 1. Co już jest (dopasowania)

| Element obiadu                                                                                                  | Gdzie już jest                                                           | Zgodność                                                                                                                                      |
| --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Marynata (1,2 kg indyka, 90 sojowy, 26 sezamowy, 8 rybny, 25 wino ryżowe, 13 czosnek, 8 imbir, 100 woda, 24 h) | `workplace/idea/chili-indyk-azjatycka-marynata.md`, sekcja „Co jest”  | **identyczna** co do grama – to ta sama marynata (zrobiona 2026-12-09)                                                                   |
| Ta sama marynata                                                                                                | Książka, rozdz. 4 → „Marynata nocna”                                 | **częściowo**: książka ~100 ml soi / 1,2 kg, czosnek i imbir w proszku, bez wina ryżowego, bez ilości oleju i proszków, „na noc” |
| Ryż 600 g, 4 goździki                                                                                         | Książka, rozdz. 6 → „Ryż z goździkami”                             | zgodny; **nowe**: ½ gwiazdki anyżu                                                                                                      |
| Rosół kaczy                                                                                                   | Książka, rozdz. 2 → „Bulion z kaczki”                                | jest                                                                                                                                            |
| Pasta paprykowa                                                                                                 | Książka, rozdz. 2 → „Pasta chili z czosnkiem” (U9: to ta sama pasta) | jest                                                                                                                                            |
| Fasola czerwona + kakao + kmin                                                                                  | Książka, „Gulasz meksykański”                                        | podobny profil, inne danie – tylko informacyjnie                                                                                               |
| Samo danie (indyk, cukinia, boczniaki, leczo, kakao, kaffir)                                                    | nigdzie                                                                   | **nowe**                                                                                                                                  |

### 2. Konflikty i luki – do decyzji

| #  | Sprawa                                    | Jak jest teraz                                                                                                                                       | Jak będzie                                                                                                                                    | Decyzja (rekomendacja)                                                                                   |
| -- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 1  | Do którego pliku idei                    | Idea „chili” ma bazę meksykańską (pomidory, wędzona papryka, oregano), nigdy nieugotowaną; ugotowane zostało inne danie z tej samej marynaty | Obiad = **próba 1** w tym samym pliku; plik przemianowany na nazwę faktycznego dania; baza chili przeniesiona do „Inne zastosowania” | **tak** (jedna marynata, jedna historia); nazwę podajesz Ty                                       |
| 2  | Marynata a „Marynata nocna” w książce | Książka: bez ilości oleju i przypraw, proszki, bez wina                                                                                           | Twoje gramy jako ustalone ilości marynaty nocnej (zamyka otwarty punkt „ilości oleju i proszków nie ustalone”) + wino ryżowe jako opcja  | **tak**, jeśli czosnek i imbir to **proszek**; jeśli świeże – osobny wariant. Pytanie A |
| 3  | Płyn z marynaty                          | W idei otwarte pytanie 2 (wylewać?)                                                                                                                 | Nie odlewać – skrobia wiąże całość                                                                                                      | **zamknąć** pytanie                                                                              |
| 4  | Ryż                                      | Książka: bez anyżu                                                                                                                                | Wariant „+ ½ gwiazdki anyżu” w linii wariantów (przy akceptacji)                                                                          | **tak**                                                                                            |
| 5  | Kolejność i baza w sosie                | Lista „bazy” (rosół, pasta, kurkuma, kmin, czosnek granulowany, ocet) nie pokrywa się z krokami                                                 | Do ustalenia: „baza przypraw” do cebuli = pasta + kurkuma + kmin? „dodać bazę” = rosół 300 ml? Gdzie leczo?                            | Pytanie B                                                                                                |
| 6  | Składniki tylko w krokach                | Fasola czerwona, kakao, ciemny sos sojowy, liście limonki nie ma na liście                                                                         | Dopisane do listy składników                                                                                                                 | **tak** (to Twoje słowa)                                                                          |
| 7  | Brak ilości                              | Warzywa, przyprawy, słoik leczo, fasola, kakao, ciemny sojowy, kaffir, ocet, skrobia („na płasko”), czas pod przykryciem                         | W idei: „na oko”; ilości tylko, jeśli podasz                                                                                               | Pytanie C                                                                                                |
| 8  | Wynik próby                              | Brak oceny smaku                                                                                                                                     | Wiersz „Próby” z wynikiem i „zmienić”                                                                                                    | Pytanie D                                                                                                |
| 9  | Sezam / kolendra / rozmaryn               | –                                                                                                                                                   | „Otwarte pytania” (nie testowane), nie do książki                                                                                          | **tak**                                                                                            |
| 10 | Akceptacja do książki                   | –                                                                                                                                                   | Teraz (`/accept`) czy po kolejnej próbie                                                                                                    | Pytanie E; rekomendacja: po uzupełnieniu B–D można akceptować, brakujące ilości jako „na oko”    |

### 3. Pytania

- **A.** Czosnek 13 g i imbir 8 g – proszek/granulat czy świeże?
- **B.** Kiedy idzie leczo, co to „baza przypraw” i „dodać bazę” (rosół?), i czy ocet idzie tylko na boczniaki?
- **C.** Podaj ilości, które pamiętasz (reszta zostanie „na oko”).
- **D.** Jak wyszło i co zmienić następnym razem?
- **E.** Akceptujemy do książki po tej próbie? Jeśli tak: podrozdział Sosów (rekomendacja: **Stir-fry**; „Gulasze”, jeśli traktujesz to jako duszone) i nazwa.

### 4. Obserwacja o procesie (test pipeline'u)

| #  | Akcja                           | Pilność | Jak jest teraz                                                                                                                                      | Jak będzie                                                                                                                                                                                                 | Decyzja                                                                        |
| -- | ------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| P1 | Trasa „przepis” w `/ingest` | średnia  | `/ingest` robi tylko strony wiki ze źródeł; nie sprawdza idei ani książki; ma `disable-model-invocation` (tę analizę zrobiłem ręcznie) | Krok 0 w `/ingest`: tekst przepisu → szukanie dopasowań w `workplace/idea/`, `workplace/rework/` i książce → tabela dopasowań i konfliktów → dalej `/idea` (próba / nowy) albo `/rework` | **tak**. Wpływ na czas: +1 grep i 1 tabela na ingest, mniej duplikatów |
