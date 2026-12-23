---
x-title: "Jak powstają tabele najczęstszych CWE"
x-desc: "Jak wiersze CVE są łączone z identyfikatorami CWE, jak działa ranking według liczby i średniej CVSS oraz po co istnieje okno „od 2024 roku”."
x-sidebar: "Czołówka CWE bez tajemnic"
x-keywords: "złączenie CWE, średnia CVSS, od 2024 roku, MIN_CVE_FOR_SCORE_RANK, top 100 CWE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Jak powstają tabele najczęstszych CWE"
      inLanguage: 'pl'
      about: "Ranking CWE"
---

# Jak powstają tabele Top CWE

Obie tabele CWE w [`README.md`](../../README.md) powstają z tego samego złączenia, tylko posortowanego na dwa różne sposoby. Ta strona wyjaśnia, co robi złączenie, co oznaczają obie osie rankingu i dlaczego liczby zmieniają się w czasie.

## Złączenie: każde CVE × każde CWE, do którego się odwołuje

Każdy wiersz CVE w `data/cve-YYYY.tsv` ma kolumnę `cwe` z jednym lub większą liczbą identyfikatorów CWE (bez prefiksu, rozdzielonych znakiem `;`):

```text
CVE-2024-12345  cwe="79;352"     # XSS + CSRF
CVE-2024-67890  cwe="89"          # SQL Injection
CVE-2024-99999  cwe=""            # no weakness category assigned
```

Na potrzeby rankingu **rozbijamy** wiersze z wieloma CWE na osobne rekordy, po jednym dla każdej pary (CVE, CWE). CVE z `cwe="79;352"` daje +1 zarówno do CWE-79, jak i do CWE-352. CVE z pustym `cwe` nie dolicza się do niczego.

## Ranking według liczby CVE

`report/cwe.top100.by-cve-count.report.tsv` sortuje wszystkie CWE malejąco według tej rozbitej liczby. Przy remisach kolejność jest stabilna: najpierw według średniego wyniku CVSS malejąco, potem według identyfikatora CWE rosnąco.

**Skąd widok „since 2024”:** bez ograniczenia czasowego zestawienie ze wszystkich lat zdominowałyby CVE z lat 2008-2018 — wypływa każdy SQL injection z ery PHP około 2010 roku, a nowoczesne klasy błędów (prompt injection w LLM, autoryzacja agentów, łańcuch dostaw MCP) nigdy nie przebijają się na szczyt listy. Widok `since 2024` odrzuca wszystko sprzed 2024 roku, więc ranking pokazuje, **co inżynierowie psują właśnie teraz** — zobacz stałą SINCE_YEAR w [`.x-cmd/cwe_report.py`](https://github.com/x-cmd/cve/blob/main/.x-cmd/cwe_report.py).

## Ranking według średniego CVSS

`report/cwe.top100.by-cve-score.report.tsv` sortuje CWE według **średniego bazowego wyniku CVSS** powiązanych z nimi CVE (przy co najmniej 10 próbkach na CWE — zobacz `MIN_CVE_FOR_SCORE_RANK`).

**Dlaczego średnia, a nie mediana:** wyniki CVSS skupiają się wokół dyskretnych wartości (4.0, 7.5, 9.8 itd.), a przy medianie wszystkie CWE remisowałyby na poziomie 7.5. Średnia pokazuje, czy dana klasa *systematycznie* uzyskuje wyższe wyniki niż inna.

**Dlaczego próg „co najmniej 10 próbek”:** w przeciwnym razie pojedyncze CVE-2020-1234 sklasyfikowane jako `Embedded Malicious Code` (CWE-506) z wynikiem 9.8 zdominowałoby ranking — a to jeden incydent, nie trend w całej klasie. Próg 10 próbek tłumi takie wartości odstające.

## Czego nie ma w rankingu

- **Widoków i kategorii CWE** (CWE-699 „Software Development”, CWE-1000 „Research Concepts”). `cwe_report.py` szereguje tylko pojedyncze CWE; zagregowanych kategorii tu nie pokazujemy. Jeśli ich potrzebujesz, pobierz katalog bezpośrednio od MITRE ([cwe.mitre.org/data/csv/2000.csv.zip](https://cwe.mitre.org/data/csv/2000.csv.zip)).
- **CVE z pustym CWE.** ~15-20% niedawnych CVE ma w źródłowym JSON-ie pustą tablicę `problemTypes[]`. Pojawiają się w statystykach rocznych, ale w żadnym rankingu CWE.
- **Wycofanych / odrzuconych CVE.** Gdy MITRE oznaczy rekord jako `REJECT`, nasz pipeline usuwa go przy następnym przebudowaniu przez `tsv.py` — takie wiersze po prostu znikają z katalogu.

## Dlaczego liczby zmieniają się między uruchomieniami

Tabela zmienia się co 4 godziny z dwóch powodów:

1. **Napływają nowe CVE.** W 2026 roku MITRE publikuje ~50-200 CVE dziennie; każde może odwoływać się do nowych identyfikatorów CWE albo wzmacniać już istniejące.
2. **CNA zmieniają klasyfikację.** CNA może opublikować aktualizację `problemTypes[]` danego CVE — np. dodać CWE-862 do CVE, które pierwotnie miało tylko CWE-79. Nasze przebudowanie wychwytuje to przy kolejnym uruchomieniu, a liczba wierszy i ranking odpowiednio się zmieniają.

Wstępnie zagregowane pliki TSV są commitowane do gita przy każdym przebiegu CI, więc poleceniem `git log -- report/cwe.top100.by-cve-count.since-2024.report.tsv` możesz sprawdzić, jak ranking wyglądał w przeszłości.

## Jak budowany jest plik

`.x-cmd/cwe_report.py` wykonuje złączenie i ranking, po czym generuje oba pliki TSV (wszystkie lata + od 2024) oraz dwa pliki markdown (angielski i chiński). Wersja chińska powstaje tylko wtedy, gdy `data/cwe.zh.tsv` ma co najmniej jeden wiersz — w [`1-how-data-is-built.md`](./1-how-data-is-built.md) przeczytasz, jak ten plik jest wypełniany.

## Co czytać dalej

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — pipeline i skrypty
- [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) — znaczenie kolumn
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — trzecia tabela w README
- [`5-using-the-data.md`](./5-using-the-data.md) — pobierz pliki TSV z rankingami i pokrój je po swojemu
