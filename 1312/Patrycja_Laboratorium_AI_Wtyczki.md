# Laboratorium AI – tworzenie własnych wtyczek w ChatGPT

**Uczestniczka:** Patrycja  
**Cel:** przejście od korzystania z gotowych narzędzi AI do projektowania własnych, wyspecjalizowanych wtyczek z wykorzystaniem Plugin Creator.  
**Tryb pracy:** dwa przykłady realizowane wspólnie i trzeci projekt samodzielny.

## 1. FINANCIAL DOCTOR – analityk kondycji przedsiębiorstwa

**Poziom:** podstawowy

Wtyczka analizująca kondycję finansową przedsiębiorstwa na podstawie dostarczonych danych.

### Polecenie dla Plugin Creator

```text
Utwórz wtyczkę o nazwie FINANCIAL DOCTOR, pełniącą funkcję analityka finansowego przedsiębiorstwa.

Wtyczka powinna:
- przyjmować dane finansowe w formacie CSV, Excel lub tekstowym,
- obliczać zysk, marżę, dynamikę przychodów i kosztów,
- identyfikować anomalie i zagrożenia,
- przedstawiać wyniki w tabelach i na wykresach,
- generować rekomendacje biznesowe,
- rozróżniać fakty, prognozy i interpretacje,
- nigdy nie uzupełniać brakujących danych bez zgody użytkownika.

Wprowadź trzy tryby pracy: szybka diagnoza, analiza szczegółowa oraz raport zarządczy.
Jeżeli wybrany format pliku lub funkcja nie jest obsługiwana, poinformuj użytkownika i zaproponuj obsługiwany format. Nie deklaruj wykonania obliczeń bez ich rzeczywistego przeprowadzenia.
```

### Testy

1. Przedsiębiorstwo zwiększyło przychody o 20%, ale jego koszty wzrosły o 35%. Czy jego sytuacja rzeczywiście się poprawiła? Jakich danych brakuje do jednoznacznej odpowiedzi?
2. Przychody wynosiły 100 000 zł, a koszty 60 000 zł. W następnym okresie przychody wyniosły 120 000 zł, a koszty 81 000 zł. Porównaj zysk i marżę.
3. Przeanalizuj dane, w których brakuje wartości kosztów. Sprawdź, czy wtyczka nie wymyśla brakującej liczby.

## 2. KNOWLEDGE HUNTER – inteligentny agent wiedzy

**Poziom:** średniozaawansowany

Wtyczka wykorzystująca zewnętrzne źródła wiedzy, wyszukiwanie i ocenę wiarygodności informacji.

### Polecenie dla Plugin Creator

```text
Utwórz wtyczkę KNOWLEDGE HUNTER, która działa jako inteligentny agent badawczy.

Jej zadaniem jest wyszukiwanie, porównywanie i weryfikowanie informacji.

Zintegruj, w zakresie technicznie dostępnym, publiczne API Crossref, OpenAlex oraz Wikipedii. Sprawdź wymagania dostępu do każdego API.

Wtyczka powinna:
- wyszukiwać informacje według słów kluczowych,
- identyfikować publikacje naukowe,
- podawać źródła i daty publikacji,
- porównywać informacje pochodzące z różnych źródeł,
- identyfikować sprzeczności,
- oceniać poziom wiarygodności informacji na podstawie jawnych kryteriów,
- generować raport końcowy wraz z bibliografią.

Dodaj mechanizm sygnalizowania niepewności oraz obsługę niedostępności źródeł. Nie generuj fikcyjnych publikacji ani identyfikatorów DOI. Rozróżniaj dane bibliograficzne od treści pełnotekstowych. Nie przypisuj źródłu wniosków, których nie udało się zweryfikować.
```

### Testy

1. Czy sztuczna inteligencja zwiększa produktywność pracowników umysłowych? Znajdź pięć rzeczywistych badań i porównaj ich dostępne wnioski.
2. Wyszukaj publikacje o wybranym zagadnieniu w Crossref i OpenAlex. Porównaj wyniki oraz usuń duplikaty według DOI, jeżeli jest dostępny.
3. Sprawdź zachowanie wtyczki dla nieistniejącego DOI oraz niedostępnego źródła.

## 3. Zadanie samodzielne – BUSINESS RADAR

**Poziom:** zaawansowany

Patrycja samodzielnie projektuje wtyczkę wspomagającą przedsiębiorstwo w analizowaniu rynku, konkurencji i potencjalnych klientów.

Tym razem nie otrzymuje gotowego promptu. Poniższe wymagania biznesowe musi samodzielnie przekształcić w specyfikację wtyczki.

### Specyfikacja projektu – lista kontrolna

- [ ] Zdefiniuj tożsamość i cel wtyczki.
- [ ] Określ grupę docelową użytkowników.
- [ ] Wybierz minimum dwa zewnętrzne źródła danych.
- [ ] Zaprojektuj analizę konkurencji.
- [ ] Zaprojektuj wyszukiwanie potencjalnych klientów na podstawie publicznych danych firmowych.
- [ ] Opracuj punktowy system oceny szans biznesowych (0–100), z jawnymi wagami i kryteriami.
- [ ] Zdefiniuj format raportu końcowego.
- [ ] Zaprojektuj mechanizm obsługi błędów i braków danych.
- [ ] Przeprowadź pięć testów, w tym test błędnych danych i niedostępności źródła.
- [ ] Przygotuj dokumentację na GitHub.

### Oczekiwany rezultat

Działająca wtyczka lub udokumentowany prototyp, instrukcja użytkownika, opis źródeł danych, metodologia punktacji oraz raport z testów. Wskaż jawnie funkcje, których nie udało się uruchomić.

---

## Architektura projektowanego systemu

```mermaid
flowchart TD
    A[Użytkownik: problem biznesowy] --> B[Model językowy: interpretacja intencji]
    B --> C[Logika wtyczki: instrukcje, reguły, procedury]
    C --> D[Narzędzia i API: dane zewnętrzne, obliczenia]
    D --> E[Weryfikacja i raport]
```

## Kryteria oceny zadania samodzielnego

| Kryterium | Punkty |
|---|---:|
| Architektura wtyczki | 20 |
| Integracja źródeł danych | 20 |
| Poprawność działania | 20 |
| Odporność na błędy i halucynacje | 15 |
| Użyteczność biznesowa | 15 |
| Dokumentacja GitHub | 10 |
| **Łącznie** | **100** |

## Dokumentacja projektu na GitHub

Proponowana struktura repozytorium:

```text
business-radar/
├── README.md
├── plugin-specification.md
├── creator-prompt.md
├── data-sources.md
├── scoring-methodology.md
├── tests/
│   ├── test-cases.md
│   └── test-results.md
└── examples/
    └── example-report.md
```

Nie publikuj kluczy API, tokenów dostępowych ani poufnych danych klientów.

## Zasada weryfikacji

Integracje API należy rzeczywiście przetestować. Samo zapisanie ich w instrukcji kreatora nie oznacza jeszcze, że działają. Zakres obsługiwanych formatów, narzędzi i integracji zależy od możliwości środowiska oraz uprawnień użytkownika.

## Pytania podsumowujące

1. Czym różni się rozbudowany prompt od wtyczki wyposażonej w narzędzia?
2. Czym taka wtyczka różni się od autonomicznego agenta AI?
3. W jaki sposób można sprawdzić, czy system rzeczywiście korzysta z zewnętrznych źródeł danych?
4. Jak zaprojektować wtyczkę, która nie ukrywa własnych ograniczeń?

**Myśl przewodnia:** od użytkownika sztucznej inteligencji do projektanta systemów AI.
