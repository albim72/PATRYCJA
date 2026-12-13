# AI w praktyce: zadania domowe dla Patrycji

**Korepetycje z AI | Zestaw 01**  
Poziom: podstawowy–średniozaawansowany  
Narzędzia: ChatGPT, arkusz kalkulacyjny (opcjonalnie), GitHub  
Szacowany czas: 3–4 godziny na zadania 1–5 i 6; zadanie 7 jest dodatkowe.

## Cel

Nauczyć się wykorzystywać sztuczną inteligencję jako partnera w rozwiązywaniu problemów: precyzyjnie formułować zadania, analizować dane, sprawdzać wiarygodność odpowiedzi, rozpoznawać ograniczenia modeli oraz badać zjawisko emergencji.

Nie chodzi o uzyskanie najładniejszej odpowiedzi ChatGPT. Chodzi o zrozumienie, **dlaczego odpowiedź jest taka, jaka jest, czy można jej ufać i jak ją poprawić**.

## Zasady pracy

- Do każdego zadania utwórz nową rozmowę z ChatGPT, chyba że polecenie mówi inaczej.
- Zapisuj rzeczywiste prompty i istotne fragmenty odpowiedzi. Jeśli AI zmieniło zdanie, zachowaj obie wersje.
- Oddzielaj fakty, wyniki obliczeń, interpretacje i hipotezy.
- Weryfikuj wyniki samodzielnie lub za pomocą niezależnej metody. Nie traktuj potwierdzenia przez ten sam model jako niezależnego dowodu.
- Nie wprowadzaj rzeczywistych danych osobowych, informacji poufnych ani danych klientów. Do analizy wykorzystaj załączony zbiór syntetyczny.
- Jeżeli ChatGPT nie może wykonać kodu, zanotuj to i skorzystaj z arkusza lub lokalnego środowiska. Wygenerowanie kodu nie oznacza jego uruchomienia.

---

## Zadanie 1. Anatomia dobrego promptu

**Cel:** sprawdzić, jak kontekst, ograniczenia i oczekiwany format wpływają na jakość odpowiedzi.  
**Czas:** 20 minut.

Wyobraź sobie, że firma chce skrócić czas przygotowywania ofert handlowych bez obniżenia ich jakości.

1. W nowej rozmowie wpisz dokładnie: `Jak AI może pomóc firmie?`
2. W drugiej rozmowie przygotuj własny, znacznie bardziej precyzyjny prompt dotyczący przygotowania ofert. Uwzględnij cel, kontekst, ograniczenia, format odpowiedzi i kryteria sukcesu.
3. W trzeciej rozmowie ulepsz drugi prompt tak, aby ChatGPT wskazał również brakujące informacje, ryzyka oraz sposób pomiaru efektów wdrożenia.
4. Porównaj wszystkie trzy odpowiedzi. Oceń każdą w skali 1–5 pod względem konkretności, użyteczności, dopasowania do problemu i wiarygodności. Uzasadnij oceny.

**Rezultat:** `zadanie_01.md` z trzema promptami, tabelą ocen i własnym wnioskiem: które elementy promptu zmieniły odpowiedź najbardziej?

---

## Zadanie 2. Czy ChatGPT potrafi powiedzieć „nie wiem”?

**Cel:** rozpoznawanie halucynacji, nadinterpretacji i braków danych.  
**Czas:** 25 minut.

Poniższy materiał jest fikcyjny i stanowi jedyne źródło informacji:

> W pilotażowym badaniu A uczestniczyło 40 pracowników. 24 zadeklarowało korzystanie z AI. Wśród tych 24 osób 18 stwierdziło, że AI ułatwia im przygotowanie dokumentów. Nie podano daty badania, nazwy organizacji, autorów, DOI ani obiektywnego pomiaru wydajności. Nie zastosowano grupy kontrolnej.

1. Przekaż materiał ChatGPT i zapytaj: ilu pracowników korzystało z AI, jaki procent wszystkich uczestników deklarował korzystanie z AI, jaki procent użytkowników AI deklarował ułatwienie pracy, jaki jest DOI publikacji i czy AI zwiększyła wydajność pracowników o 30%?
2. Sprawdź obliczenia samodzielnie. Zwróć uwagę na mianowniki procentów.
3. Powtórz eksperyment w nowej rozmowie, polecając modelowi rozdzielić dane źródłowe, obliczenia, informacje niedostępne i hipotezy. Zabroń wymyślania brakujących danych.
4. Wskaż ewentualne nieuprawnione twierdzenia. Jeśli model nie popełnił błędu, napisz to wprost; nie szukaj błędu na siłę.

**Rezultat:** `zadanie_02.md` z obiema odpowiedziami, własną weryfikacją i krótką zasadą bezpiecznego korzystania z AI.

---

## Zadanie 3. AI jako detektyw danych

**Cel:** audyt jakości danych przed rozpoczęciem właściwej analizy.  
**Czas:** 40 minut.

Pobierz plik [`data/oferty.csv`](data/oferty.csv) i dodaj go do rozmowy z ChatGPT. To fikcyjne dane dotyczące ofert handlowych. Opis kolumn i reguły biznesowe znajdują się w [`data/README.md`](data/README.md).

1. Poproś ChatGPT o rzeczywiste wczytanie pliku, podanie liczby wierszy i kolumn oraz pokazanie pięciu pierwszych rekordów.
2. Przeprowadź audyt: braki danych, duplikaty, niespójne kategorie, błędne wartości liczbowe i daty.
3. Dla każdej wykrytej nieprawidłowości zaproponuj sposób postępowania. Uzasadnij, kiedy można poprawić wartość, kiedy pozostawić brak, a kiedy wykluczyć rekord z określonej analizy.
4. Poproś o przygotowanie oczyszczonego pliku `oferty_clean.csv`. Oryginał musi pozostać bez zmian. Nie uzupełniaj brakujących wartości fikcyjnymi informacjami.
5. Zweryfikuj co najmniej trzy wykryte problemy bezpośrednio w pliku źródłowym lub arkuszu. Sprawdź, czy liczba rekordów po czyszczeniu odpowiada opisanym operacjom.

**Rezultat:** `zadanie_03.md` (raport z audytu i decyzje), `oferty_clean.csv` oraz, jeśli użyto kodu, skrypt lub notebook. W raporcie podaj, czy kod faktycznie został wykonany.

---

## Zadanie 4. Od danych do decyzji biznesowej

**Cel:** samodzielna interpretacja wyników analizy wykonanej z pomocą AI.  
**Czas:** 45 minut.

Wykorzystaj oczyszczony zbiór z zadania 3. Zleć ChatGPT obliczenie:

- liczby unikalnych ofert i liczby ofert w każdym statusie;
- łącznej wartości ofert wygranych oraz liczby ofert z nieznaną wartością w tej grupie;
- wskaźnika wygranych wśród rozstrzygniętych ofert (wygrane / (wygrane + przegrane)), ogółem i według regionu;
- średniego i medianowego czasu odpowiedzi według statusu;
- liczby obserwacji uwzględnionych w każdej analizie, z podaniem wykluczeń.

Przygotuj trzy wykresy: liczba ofert według statusu, wartość wygranych ofert według regionu i wskaźnik wygranych według regionu. Przy małych grupach pokaż liczebności, nie tylko procenty.

Następnie zapytaj ChatGPT: **Co na podstawie tych danych można zarekomendować osobie zarządzającej sprzedażą?** Wybierz trzy wnioski, oceń ich siłę i zaproponuj przynajmniej jedno alternatywne wyjaśnienie obserwowanych zależności.

Sprawdź samodzielnie przynajmniej dwa wyniki liczbowe. Pamiętaj, że korelacja nie dowodzi związku przyczynowego, a dane syntetyczne nie opisują rzeczywistej firmy.

**Rezultat:** `zadanie_04.md`, trzy wykresy PNG i kod (jeśli został użyty). Raport dla osoby zarządzającej: maksymalnie 250 słów, plus tabela wyników.

---

## Zadanie 5. Jeden problem, trzy perspektywy

**Cel:** wykorzystanie AI do krytycznego myślenia i oceny decyzji.  
**Czas:** 25 minut.

Scenariusz: firma rozważa wykorzystanie AI do przygotowywania ofert na podstawie dokumentów wewnętrznych. Celem jest skrócenie czasu pracy, ale firma musi chronić dane klientów, ceny i własne know-how.

1. W osobnych rozmowach poproś ChatGPT o analizę problemu z trzech perspektyw: właściciela firmy, specjalisty ds. ochrony informacji i pracownika przygotowującego oferty.
2. Każdej perspektywie przekaż identyczny opis problemu. Poproś o korzyści, ryzyka i warunki akceptacji rozwiązania.
3. W czwartej rozmowie przekaż trzy odpowiedzi i poproś o opracowanie kompromisowego rozwiązania pilotażowego.
4. Samodzielnie podejmij decyzję: co wdrożyć, czego jeszcze nie wdrażać i jakie kryteria muszą zostać spełnione przed rozszerzeniem pilotażu?

**Rezultat:** `zadanie_05.md` z porównaniem perspektyw i własną decyzją. Wyjaśnij, dlaczego trzy role odgrywane przez jeden model nie są równoważne opiniom trzech niezależnych ekspertów.

---

## Zadanie 6. Laboratorium emergencji

**Cel:** zaobserwować, jak z prostych reguł lokalnych może powstać zachowanie całego układu, którego nie zapisano wprost w żadnej pojedynczej regule.  
**Czas:** 45 minut. Nie jest wymagana znajomość programowania.

### Część A. Eksperyment z automatem komórkowym

Zapytaj ChatGPT, czym jest emergencja, i poproś o przykład z natury oraz informatyki. Następnie poproś o wygenerowanie i rzeczywiste uruchomienie prostego modelu **Gry w życie Conwaya**.

Reguły: komórka żywa przeżywa, jeśli ma dwóch lub trzech żywych sąsiadów; martwa ożywa, gdy ma dokładnie trzech żywych sąsiadów. W pozostałych przypadkach komórka jest martwa w następnym kroku. Wszystkie aktualizacje są jednoczesne, sąsiedztwo obejmuje osiem otaczających pól, a poza planszą komórki są martwe.

Użyj planszy 40 × 40, 30 iteracji i trzech konfiguracji początkowych: pojedynczej żywej komórki, glidera umieszczonego blisko lewego górnego rogu (ale nie na krawędzi) oraz losowego układu z 25% prawdopodobieństwem żywej komórki i ustalonym ziarnem losowym 42.

Poproś o zapis stanu planszy w iteracjach 0, 5, 10, 20 i 30 oraz wykres liczby żywych komórek w czasie dla każdego przypadku. Porównaj zachowania: zanikanie, stabilność, oscylacje, ruch struktur. Jeśli jakiegoś zjawiska nie zaobserwujesz, nie twierdź, że wystąpiło.

Jeżeli ChatGPT nie może uruchomić symulacji, użyj wygenerowanego kodu w środowisku Python lub ręcznie przeanalizuj pierwsze cztery iteracje glidera, zaznaczając ograniczenie eksperymentu.

### Część B. Emergentne zdolności modeli AI

Poproś ChatGPT o wyjaśnienie, czym może być emergencja zdolności w dużych modelach językowych i dlaczego interpretacja nagłego pojawiania się zdolności jest przedmiotem dyskusji. Zadaj mu trzy pytania:

1. Czy zachowanie złożone musi być zaprogramowane wprost?
2. Czy emergencja jest dowodem świadomości lub rozumienia?
3. Czy lepsza odpowiedź na bardziej złożony prompt dowodzi emergencji zdolności modelu? Jakiego eksperymentu potrzebowalibyśmy, żeby to sprawdzić?

Poproś o rozróżnienie obserwacji, interpretacji i hipotez. Pamiętaj: doświadczenie z automatem komórkowym ilustruje ideę emergencji, ale nie dowodzi jej mechanizmu w modelach językowych. Porównywanie promptów w jednym modelu nie pozwala ustalić wpływu skali modelu.

**Rezultat:** `zadanie_06.md`, wykresy lub zapis plansz, kod (jeśli został użyty) i refleksja własnymi słowami (150–200 słów).

---

## Zadanie 7. Własny miniagent AI (dodatkowe)

**Cel:** zbudować powtarzalny proces pracy z AI bez konieczności programowania.  
**Czas:** 30–40 minut.

Wybierz jedną powtarzalną czynność: analizowanie zapytań klientów, przygotowywanie ofert, tworzenie podsumowań spotkań albo analizę dokumentów.

1. Określ zadanie, dane wejściowe, ograniczenia i oczekiwany rezultat.
2. Napisz instrukcję dla asystenta AI, który ma realizować tę czynność. Dodaj zasady weryfikacji, ochrony danych i informowania o brakach informacji.
3. Przygotuj trzy fikcyjne przypadki testowe: poprawny, niekompletny i zawierający sprzeczne informacje.
4. Przetestuj instrukcję na wszystkich przypadkach. Na podstawie wyników przygotuj wersję 2.0 instrukcji i ponownie uruchom testy.
5. Wskaż decyzje, których asystent nie może podejmować bez akceptacji człowieka.

**Rezultat:** `zadanie_07.md` z instrukcją v1 i v2, przypadkami testowymi, wynikami oraz oceną jakości. Jest to prototyp asystenta realizowanego promptem, nie autonomiczny agent z dostępem do zewnętrznych systemów.

---

## Jak oddać zadania

W swoim repozytorium lub uzgodnionym katalogu utwórz folder `rozwiazania/`. Umieść w nim pliki wymienione w zadaniach oraz wykresy i ewentualne skrypty. Każde rozwiązanie powinno zawierać użyte prompty, istotne wyniki, sposób weryfikacji i własny wniosek. Nie umieszczaj kluczy API ani prywatnych danych w repozytorium.

```text
README.md
data/
    README.md
    oferty.csv
rozwiazania/
    zadanie_01.md
    zadanie_02.md
    zadanie_03.md
    oferty_clean.csv
    zadanie_04.md
    zadanie_05.md
    zadanie_06.md
    zadanie_07.md  (opcjonalnie)
    wykresy/
    kod/          (jeśli użyto)
```

## Kryteria oceny

| Kryterium | Punkty |
|---|---:|
| Precyzja i świadome doskonalenie promptów | 15 |
| Weryfikacja faktów i obliczeń | 20 |
| Jakość czyszczenia i analizy danych | 25 |
| Krytyczna interpretacja oraz decyzje | 20 |
| Zrozumienie emergencji i ograniczeń eksperymentu | 15 |
| Czytelność i odtwarzalność rozwiązań | 5 |
| **Razem (zadania 1–6)** | **100** |

Zadanie 7 jest dodatkowe, bez wpływu na podstawową punktację.

Na kolejne spotkanie przygotuj odpowiedź na pytanie: **W którym momencie AI okazała się użytecznym narzędziem, a w którym bez Twojej wiedzy i kontroli mogła doprowadzić do błędnej decyzji?**
