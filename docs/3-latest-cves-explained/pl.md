---
x-title: "Jak czytać tabelę najnowszych CVE"
x-desc: "Jak czytać tabelę „10 najnowszych CVE” na początku README: znaczenie kolumn, krótkie wprowadzenie do CVSS i co tak naprawdę znaczy „patched”."
x-sidebar: "Najnowsze CVE bez tajemnic"
x-keywords: "najnowsze CVE, cve.latest-10.report.md, bazowa ocena CVSS, sygnał patched, link do NVD"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Jak czytać tabelę najnowszych CVE"
      inLanguage: 'pl'
      about: "cve.latest-10.report.md"
---

# Jak czytać tabelę najnowszych CVE

Tabela na górze strony, generowana przez `.x-cmd/latest.py` z początkowych wierszy każdego rocznego pliku TSV, pokazuje 10 najnowszych CVE w indeksie. Jest odświeżana przy każdym przebiegu CI, więc świeżo opublikowane CVE pojawia się w ciągu 4 godzin od zarejestrowania go przez MITRE.

## Kolumny

Każdy wiersz ma 5 widocznych pól. Dwa z nich to odsyłacze (`CVE` → szczegóły w NVD, `CWE` → definicja MITRE), dwa to sygnały (`Score`, `Description`), a jedno wskazuje produkt (`Product`).

| Pole | Co to jest | Jak z niego korzystać |
|---|---|---|
| `CVE` | Pełny identyfikator CVE, np. `CVE-2026-90616` | Kliknij, aby otworzyć pełną stronę ze szczegółami w NVD (podatne wersje, odnośniki, oś czasu) |
| `Score` | Najwyższy bazowy wynik CVSS, jedna cyfra po przecinku | Opublikowana ocena powagi; 9+ to krytyczna, 7-8.9 wysoka, 4-6.9 średnia |
| `Product` | `<vendor>/<product>`, przy kilku połączone znakiem `;` | Gdzie siedzi błąd — twój stos AI prawdopodobnie zależy od któregoś z nich |
| `CWE` | Tylko pierwszy identyfikator CWE (z `+N`, jeśli jest ich więcej) | *Rodzaj* błędu (XSS, path traversal, eval injection, ...) |
| `Description` | Pierwsze zdanie oryginalnego angielskiego opisu, ≤ 80 znaków | Czyli „co się stało” — po resztę idź pod link CVE |

## CVSS w minutę

CVSS (Common Vulnerability Scoring System) to ocena powagi w skali 0–10 publikowana przez CNA (CVE Numbering Authority, zwykle producenta lub koordynatora takiego jak MITRE).

**Tak — w aktywnym użyciu są cztery wersje CVSS**, wszystkie utrzymywane przez [FIRST.org](https://www.first.org/cvss/) (Forum of Incident Response and Security Teams, organizację standaryzacyjną stojącą za CVSS). CNA same wybierają, którą wersję opublikować w danym rekordzie; reszta ekosystemu po prostu korzysta z tego, co wybrała CNA:

- **CVSS v4.0** — aktualna specyfikacja (2023+). Nowe rekordy od 2024 roku zwykle używają v4.
- **CVSS v3.1** — obecny standard de facto, używany przez większość dużych CNA od 2019 roku. Zdecydowana większość rekordów z lat 2019–2024.
- **CVSS v3.0** — starszy wariant v3; zastąpiony przez v3.1, ale wciąż obecny w części rekordów.
- **CVSS v2.0** — wersja historyczna; występuje w większości rekordów sprzed 2017 roku.

**Dlaczego kilka wersji współistnieje:** FIRST traktuje każdą wersję CVSS jako stabilny, niezależnie utrzymywany standard — starsze wersje nie są wycofywane po wydaniu nowej, bo narzędzia, skanery i historyczne rekordy wymagają stabilnego parsowania. CNA wybierają wersję pasującą do ich narzędzi i procesu oceniania. Ekosystem musi obsłużyć je wszystkie.

**W tym repozytorium:** `data/cve-YYYY.tsv` przechowuje jeden, najwyższy wynik spośród v4 → v3.1 → v3.0 → v2 (w tej kolejności priorytetu). Pusty wynik oznacza, że CNA nigdy go nie opublikowała, a nie „niską powagę”. Matematykę stojącą za oceną znajdziesz w [specyfikacji CVSS v4.0](https://www.first.org/cvss/v4.0/specification-document). Do szybkiego sprawdzenia najwygodniejszym interaktywnym narzędziem jest [kalkulator CVSS w NVD](https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator).

## „Łatka dostępna” to słaby sygnał

Siódma kolumna bazowego pliku TSV (`patched`, niewidoczna w tabeli na stronie głównej) ma wartość `1`, jeśli `containers.cna.solutions[]` w rekordzie MITRE nie jest puste. Dwa zastrzeżenia:

- **Brak wpisu w `solutions[]` nie oznacza braku łatki.** Wiele CNA (zwłaszcza mniejsze projekty open source) publikuje poprawkę bez wypełniania tego ustrukturyzowanego pola. Maintainer naprawił błąd w `HEAD`, ale MITRE nie ma żadnego sygnału w formie do odczytu maszynowego.
- **`patched: 1` nie oznacza, że poprawka jest w zainstalowanej u ciebie wersji.** Oznacza, że *poprawka istnieje w upstreamie*. To, czy przypięta przez ciebie wersja zależności ją zawiera, to osobne pytanie — i działka `dependabot` / Renovate / `npm audit fix`.

## Co właściwie znaczy „najnowsze”

Tabela jest sortowana według **identyfikatora CVE**, a nie według `Date` ani `Modified`. Numer sekwencyjny w identyfikatorze jest sortowany liczbowo — dlatego `CVE-2026-90616` znajduje się przed `CVE-2026-90615`, ale `CVE-2026-10000` (gdy się pojawi) nie zostanie zepchnięte za `CVE-2026-99999` (ten nie został jeszcze przydzielony powyżej naturalnego zakresu 4-cyfrowego).

Przeskok na 5-cyfrowe numery sekwencyjne nastąpił w połowie 2025 roku — w [issue #3](https://github.com/x-cmd/cve/issues/3) opisano błąd, przez który na chwilę wyświetlało się tylko `CVE-YYYY-9999`.

## Jak powstaje tabela

`report/cve.latest-10.report.{tsv,md}` jest generowany przez `.x-cmd/latest.py`. Skrypt czyta tylko początek każdego rocznego pliku TSV (w obrębie roku posortowanego już malejąco po NNNN), pobiera wiersze, aż zbierze ich N, i tworzy tabelę w markdownie z linkami do NVD i CWE w MITRE. Treść tego pliku w README jest ujęta między znaczniki BEGIN/END.

## Zobacz tabelę na żywo

Aktualna pierwsza dziesiątka jest na górze [`README.md`](../../README.md) i jest odświeżana co 4 godziny.

## Co czytać dalej

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — co tak naprawdę koduje kolumna CWE
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — tabela „How fast is CVE growing?”
- [`5-using-the-data.md`](./5-using-the-data.md) — jak pobrać konkretny identyfikator CVE albo filtrować po CWE
