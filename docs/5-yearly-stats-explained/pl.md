---
x-title: "Jak czytać tabelę rocznego przyrostu CVE"
x-desc: "Jak czytać tabelę z liczbą CVE i statystykami CVSS dla poszczególnych lat: YTD, rekordy z oceną i bez oceny, znaczenie sum."
x-sidebar: "Statystyki roczne bez tajemnic"
x-keywords: "roczne statystyki CVE, YTD na dzień, z oceną i bez oceny, cve.report.tsv, suma"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Jak czytać tabelę rocznego przyrostu CVE"
      inLanguage: 'pl'
      about: "cve.report.tsv"
---

# Jak czytać tabelę rocznego przyrostu CVE

Trzecia tabela w [`README.md`](../../README.md) — „How fast is CVE growing?” — pochodzi z `report/cve.report.{tsv,md}`. Pokazuje dla każdego roku od 1999 liczbę CVE, liczbę ocenionych oraz średni i maksymalny wynik CVSS.

## Kolumny

| Pole | Co to jest | Jak z tego korzystać |
|---|---|---|
| `Year` | Czterocyfrowy rok lub `**Total**` | Wiersze pojedynczych lat można sortować; wiersz Total to suma ze wszystkich lat |
| `CVEs` | Liczba wierszy CVE dla danego roku | Faktyczna liczba nowych podatności opublikowanych w tym roku kalendarzowym |
| `Scored` | Ile z nich ma niepusty wynik CVSS | Scored / total = „% ocenionych”. Pusty wynik oznacza brak opublikowanego CVSS, a nie „niską istotność” |
| `Avg score` | Średni CVSS ocenionych CVE | Podsumowanie w jednej liczbie; mylące przy małych próbach, przydatne do śledzenia trendów |
| `Max score` | Najwyższy CVSS odnotowany w danym roku | Wskaźnik „co najgorszego przyniósł ten rok” |

Wiersz bieżącego roku ma dopisek `YTD` (np. `2026 (YTD as of 2026-09-12)`), ponieważ rok jeszcze się nie skończył — liczba w kolumnie `CVEs` jest częściowa, nie ostateczna. Ma taką samą postać jak liczba na koniec roku, tylko jest mniejsza.

## Wiersz Total

`Total` to **suma ze wszystkich lat**, a nie liczba unikalnych identyfikatorów CVE. Katalog przechowuje rekordy historyczne (nie usuwamy wstecznie wycofanych CVE), więc suma jest monotonicznie niemalejąca — wraz z dodawaniem kolejnych lat może tylko rosnąć lub stać w miejscu.

Istnieją dwie powiązane sumy, w różnych plikach:

- `report/cve.report.tsv` `Total` — suma `CVEs` ze wszystkich lat (surowy rozmiar katalogu). Na dzień 2026-09-12 to około 370 000.
- `sum(r[2] for r in rows_since)` z rankingu CWE w `cwe_report.py` — unikalne pary `(CVE, CWE)` w oknie `since 2024`. To inna liczba; nie ma jej w README.

## Dlaczego w niektórych latach Avg score to `—`

W latach bez ani jednego ocenionego CVE (w obecnych danych to rok 2000) komórka `Avg score` zawiera pauzę (`—`), a nie `0.0` czy `NaN`. W pliku TSV jest ta sama pauza. Wiersz Total oblicza `avg = sum(scored_count × year_avg) / sum(scored_count)` — średnią ważoną z poszczególnych lat — dzięki czemu wynik pozostaje sensowny, gdy niektóre lata nie wnoszą żadnych ocen.

## Jak szybko naprawdę rośnie katalog?

![CVE records per year, 1999 → 2026](./assets/cve-growth.svg)

Ostatnie lata:

- 2018: 16 188 CVE
- 2020: 19 392
- 2022: 26 445
- 2024: 38 451
- 2026 YTD (13 września): 56 168 — na dobrej drodze do ~75 000 na koniec roku

Czas podwojenia się skraca: w okresie 2018 → 2023 (5 lat) liczba prawie się podwoiła (16 tys. → 30 tys.), a w okresie 2023 → 2026 (3 lata) zmierza ku wzrostowi 2,5×. Od 2024 do 2026 podwaja się w zaledwie dwa lata. Wzrost przyspiesza, nie jest stały.

Jeśli skanujesz bezpieczeństwo raz w roku, masz 6-12 miesięcy zaległości względem ujawnień z ostatniego roku. Jedną z odpowiedzi jest odświeżanie co 4 godziny w CI tego repozytorium; inną — subskrypcja poszczególnych strumieni (NVD RSS, biuletyny producentów).

## Dlaczego zakres identyfikatorów CVE jest większy niż liczba wierszy

Dla każdego roku roczny plik TSV zawiera mniej wierszy, niż sugerowałaby maksymalna wartość sekwencji NNNN. Próbka (obliczona na podstawie `data/cve-YYYY.tsv`):

| Rok | Wiersze | Maks. NNNN | Luka | Luka % |
|---|---|---|---|---|
| 2014 | 8426 | 125 128 | 116 702 | 93% |
| 2015 | 8110 | 1 142 857 | 1 134 747 | 99% |
| 2018 | 16 187 | 1 999 047 | 1 982 860 | 99% |
| 2024 | 38 450 | 58 382 | 19 932 | 34% |
| 2026 YTD | 56 167 | 90 679 | 34 512 | 38% |

Luki rzędu 98-99% w latach 2014-2019 to nie błędy. W tamtym okresie MITRE przydzielało dużym CNA **wielkie bloki zarezerwowanych identyfikatorów** — Microsoft, Apple, Adobe, Google i Oracle dostawały całe zakresy po 10000 identyfikatorów, a wykorzystywały tylko ułamek. Konkretny rozkład dla 2014 roku (zweryfikowany z drzewem JSON w źródłowym `cvelistV5`):

| Zakres NNNN w 2014 | Wiersze | Prawdopodobny właściciel |
|---|---|---|
| 1 – 9999 | 8162 | ogólna pula / małe CNA |
| 10 000 – 19 999 | 102 | Microsoft (rezerwacja) |
| 20 000 – 99 999 | 0 | (żaden CNA nie wypełnił tego zakresu) |
| 100 000 – 109 999 | 39 | Microsoft (środek zakresu) |
| 120 000 – 125 127 | 123 | Apple (blok z końca 2014) |

Luka 93% w 2014 roku to więc dwa duże bloki zarezerwowane dla Microsoftu (od 100 tys.) i Apple (od 120 tys.), z których każdy wypełniono w 1-2%. Luka 99% w 2015 roku ma taki sam charakter. Gdy około 2020 roku system oparty na CNA okrzepł, luka ustabilizowała się na poziomie 38-53%, a w tym stanie ustalonym składają się na nią:

- **Zarezerwowane bloki**, które CNA trzymają, ale jeszcze nie przydzieliły.
- Rekordy **REJECT** — MITRE oznacza CVE jako wycofane; usuwamy wiersz przy następnej przebudowie, ale numer identyfikatora nigdy nie jest używany ponownie.
- **Scalanie duplikatów** — wiele plików JSON opisujących to samo CVE jest deduplikowanych do jednego wiersza według klucza `cve_id` w `tsv.py`.

Dlatego [issue #3](https://github.com/x-cmd/cve/issues/3) ma znaczenie: dawne sortowanie leksykograficzne umieściłoby `CVE-2026-99999` **przed** `CVE-2026-10000` (bo przy porównywaniu ciągów znaków `'9' > '1'`), ukrywając rzeczywisty najwyższy identyfikator pod górą zarezerwowanych, lecz pustych miejsc. Sortowanie według liczby całkowitej NNNN sprawia, że luka staje się widoczna, a plik da się przeglądać.

## Co oznacza „oceniony”

CVE jest „ocenione”, gdy CNA opublikował co najmniej jeden wektor CVSS — v2.0, v3.0, v3.1 lub v4.0. Starsze CVE (1999-2016) i mniejsze CNA zwykle zostawiają to pole puste; nowe CVE są ocenione prawie zawsze (98%+ od 2024 roku).

Pipeline zapisuje **najwyższy** wynik spośród czterech wersji, w kolejności priorytetu v4 → v3.1 → v3.0 → v2. Kolumna `score` w `cve-YYYY.tsv` to właśnie ta jedna liczba; surowy źródłowy JSON (dostępny przez `x cve detail CVE-YYYY-NNNN`) zawiera pełny wektor.

## Jak powstaje plik

`.x-cmd/report.py` przechodzi przez wszystkie pliki `data/cve-YYYY.tsv`, liczy dla każdego roku wiersze i ocenione wiersze oraz sumuje wyniki, a następnie zapisuje `cve.report.tsv` (5 kolumn, do odczytu maszynowego) i `cve.report.md` (tabela Markdown do README).

## Co czytać dalej

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — pipeline i skrypty
- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — dwie pozostałe tabele
- [`5-using-the-data.md`](./5-using-the-data.md) — samodzielne odpytywanie rocznych plików TSV
