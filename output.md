## 2026-12-16 19:55 CET Tajski ramen z woka: edamame i skrócenia

| akcja | wynik | jak jest teraz |
|---|---|---|
| Edamame | dodane | w „Warzywa” i w kroku 5 |
| Skrócenia | przepis znów na 1 stronie | 66 stron, s. 45 |

**Szczegóły:**
1. Edamame: „z puszki, 65 g po odsączeniu (może być i 200 g)”; krok 5: „Dodaj zawartość woka i edamame”.
2. Po dodaniu edamame przepis przelewał się na drugą stronę. Skróciłem tylko moje własne sformułowania:
   - krok 1: „w skrobi ziemniaczanej” → „w skrobi” (pełna nazwa jest w ramce),
   - krok 3: „usmaż marchew, kapustę pekińską i cukinię” → „usmaż warzywa”; zdanie o soku warzyw w nawiasie,
   - krok 5: „Dodaj wszystko z woka” → „Dodaj zawartość woka”,
   - wiersz „Makaron:” usunięty z ramki; makaron jest w kroku 6 („W misce z makaronem chow mein lub ramen”) i w linii „Sprawdzone”.

**Sprawdzone naprawdę:** build bez błędów, s. 45 wyrenderowana i obejrzana, brak prawie pustych stron.

## 2026-12-16 19:48 CET Tajski ramen z woka: ilości i krok 3

| akcja | wynik | jak jest teraz |
|---|---|---|
| Mięso | pierś z indyka | „1 kg piersi z indyka” |
| Aromaty | ilości dodane | cebula, czosnek, imbir, pasty |
| Warzywa | ilości i krojenie | marchew, kapusta (lub pak choi), cukinia |
| Sos | „uznaniowo, pod efekt” | bez ilości, celowo |
| Kroki 2–3 | doprecyzowane | baza-pasta → warzywa oblepione → sos |
| Rebuild PDF | 66 stron | s. 45, mieści się na jednej |

**Szczegóły:**
1. Krok 3 teraz mówi: warzywa smażone na bazie, aż się nią oblepią; sosy zamieniają pastę w gęstszy sos; tyle sosu, żeby warzywa się smażyły, a nie gotowały, i na końcu pływały w sosie (same puszczą trochę soku).
2. Zmiany w Twoim tekście: „pak choy” → „pak choi” (jak w reszcie książki); polskie znaki; reszta Twoimi słowami.

**Sprawdzone naprawdę:** build bez błędów, s. 45 wyrenderowana i obejrzana, brak przelewów.

**Nadal otwarte:** porcje · ilość makaronu · liczba liści limonki · kiedy konbu · czy „marynata azjatycka” = Marynata nocna.

## 2026-12-16 19:41 CET Tajski ramen z woka wstawiony; reguły Brain przyjęte

| akcja | wynik | jak jest teraz |
|---|---|---|
| Nowy przepis | „Tajski ramen z woka” | Sosy → Ramen, po „Tajskim ramenie” |
| Spis treści | link dodany | `przepisnik.md` l. 23 |
| Rebuild PDF | 66 stron (było 65) | przepis na s. 45, jedna strona |
| Brain 1, 2, 3, 5 | przyjęte | `CLAUDE.md`, `collapse`, §0 |
| Brain 4 | odrzucona | lista „declined” |
| Hash Brain | `29c139f` | §0 environment |

**Zmiany względem Twojego tekstu** (tylko te):
1. „pasty czerone carry” → „czerwona pasta curry”; „chou mien” → „chow mein”; „doprawidz” → „dopraw”.
2. „akurat light ale nie ma znaczenia” → „może być light”.
3. „glon konbu” zostaje jako „konbu” (w książce jest też „kombu” – otwarty punkt 6 przeglądu).
4. Kroki w trybie rozkazującym, jak w innych przepisach; uwaga o doprawianiu prawie dosłownie.
5. Bez ilości, których nie podałeś; bez linku do konkretnej marynaty („azjatycka” ≠ na pewno „nocna”).

**Sprawdzone naprawdę:** build bez błędów; s. 45 wyrenderowana i obejrzana; brak prawie pustych stron (poza tytułową). 4 ostrzeżenia Underfull – wszystkie w innych przepisach, istniały wcześniej.

**Otwarte (dopisane do Open items):** porcje, ilości (aromaty, pasty, warzywa, sosy, makaron), liczba liści limonki, kiedy konbu, która marynata.

## 2026-12-16 19:31 CET Tajski ramen: aktualizacja czy drugi wariant

**Porównanie z książką** (`przepisnik.md` l. 538–551, „Tajski ramen”):

| Element | Książka | Twoja wersja |
|---|---|---|
| Białko | 500 g kurczaka, na patelni | 1 kg indyka, marynata, skrobia |
| Bulion : kokos | 2 l drobiowy : 0,4 l | 1 l kaczy : 0,8 l |
| Metoda | garnek, 20–30 min gotowania | wok + garnek, bez wrzenia |
| Warzywa | dodatki w misce | julienne z woka w zupie |
| Aromaty | trawa cytrynowa, limonka, cukier | cebula, wino ryżowe, ostrygowy, sezam, kombu |

Schemat ten sam (bulion curry–kokos–miso + białko + makaron), więc wg §0 (2026-12-09) to **wariant**, nie nowy pomysł → `/rework`. Różnice są jednak duże (metoda, proporcje), więc krótka sekcja „Wariant” nie wystarczy.

**Propozycje:**

| # | akcja | pilność | rekomendacja |
|---|---|---|---|
| 1 | Drugi pełny przepis w „Ramen” | teraz | **tak** |
| 2 | Zastąpić obecny przepis | — | nie |
| 3 | Uzupełnić ilości przed wstawieniem | teraz | tak |
| 4 | Linia „Sprawdzone” i linki | przy wstawianiu | tak |

**Szczegóły:**
1. *teraz:* jeden „Tajski ramen”. *będzie:* „Tajski ramen” (obecny) + „Tajski ramen z woka” (nazwa robocza, do Twojej decyzji) – osobna strona, ten sam podrozdział. Uzasadnienie: obie wersje ugotowane, różnią się metodą i gęstością (Twoja ok. 2× bardziej kokosowa); zastąpienie skasowałoby sprawdzoną wersję kurczak/drobiowy.
2. Tylko jeśli obecna wersja jest dla Ciebie nieaktualna – wtedy `/rework tajski-ramen` i podmiana.
3. Brakuje: porcje · cebula/czosnek/imbir · ilość pasty curry i miso · ilości warzyw i sosów · liczba liści limonki · kombu kiedy (w bulionach książki: na końcu, po zgaszeniu – U2/U10) · ilość makaronu · czy „marynata azjatycka” = [Marynata nocna](#marynaty).
4. *Sprawdzone: indyk · [bulion z kaczki](#bulion-z-kaczki) · makaron chow mein lub ramen*. Twoja uwaga o doprawianiu („lekko za mało intensywne, bo smak się pogłębia”) idzie do kroku przyprawiania dosłownie. „Bez wrzenia” – moje rozumowanie, nie źródło: mleko kokosowe może się rozwarstwić; zostawiam tylko Twoje sformułowanie.

**Do odpowiedzi:** numery („tak: 1, 3…”), nazwa drugiego przepisu i brakujące ilości z p. 3 (lub „zostaw bez ilości”). Po decyzji: zapis w `workplace/idea/` lub od razu do książki + rebuild PDF.

