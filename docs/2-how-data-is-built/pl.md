---
x-title: "Jak powstają dane"
x-desc: "Jak CVEProject/cvelistV5 co 4 godziny zamienia się w tym repo w pliki TSV podzielone na lata."
x-sidebar: "Jak powstają dane"
x-keywords: "cvelistV5, tsv.py, cwe.py, cwe_zh.py, release.yml, pipeline CI, xz"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Jak powstają dane"
      inLanguage: 'pl'
      about: "pipeline x-cmd/cve"
---

# Jak powstają dane

Co 4 godziny przebieg CI w GitHub Actions klonuje [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5), przechodzi przez wszystkie rekordy CVE w formacie JSON i generuje pliki TSV o 9 kolumnach, z podziałem na lata. Katalog MITRE CWE jest pobierany w ten sam sposób. Cały pipeline to sześć skryptów w Pythonie i jeden plik workflow, wszystko bez żadnych zależności.

## Przegląd pipeline'u

```text
cvelistV5 JSON ─► tsv.py ─► data/cve-YYYY.tsv
                                  │
mitre.org 2000.csv ─► cwe.py ─► data/cwe.tsv + data/cwe.slim.tsv
                                  │
cwe.org.cn pages   ─► cwe_zh.py ─► data/cwe.zh.tsv
                                  │
                                  ├─► cwe_report.py ─► report/cwe.report.{tsv,md,zh.md}
                                  ├─► latest.py     ─► report/cve.latest-N.report.{tsv,md}
                                  └─► report.py     ─► report/cve.report.{tsv,md}

release.yml inline step ─► README.md + README.cn.md (front-of-page tables)
release.yml xz step      ─► release/data/*.xz (xz-compressed TSVs)
```

## Skrypty (wszystkie korzystają tylko ze stdlib Pythona 3.8+)

| Skrypt | Czyta | Zapisuje | Co robi |
|---|---|---|---|
| `.x-cmd/tsv.py` | JSON z cvelistV5 | `data/cve-YYYY.tsv` | jeden wiersz na CVE, 9 kolumn, sortowanie numeryczne po NNNN malejąco |
| `.x-cmd/cwe.py` | MITRE 2000.csv | `data/cwe.tsv` + `data/cwe.slim.tsv` | pełny katalog z 21 kolumnami + 2 kolumny id→nazwa |
| `.x-cmd/cwe_zh.py` | HTML z cwe.org.cn dla każdego id | `data/cwe.zh.tsv` | oficjalny chiński mirror MITRE, pokrycie ~91% |
| `.x-cmd/cwe_report.py` | `data/cve-*.tsv` + `data/cwe.{slim,zh}.tsv` | `report/cwe.report.{tsv,md,zh.md}` | Top-N CWE według liczby / według oceny |
| `.x-cmd/latest.py` | `data/cve-*.tsv` (tylko początek) | `report/cve.latest-N.report.{tsv,md}` | N najnowszych CVE do tabeli na stronie głównej |
| `.x-cmd/report.py` | `data/cve-*.tsv` | `report/cve.report.{tsv,md}` | liczba CVE w poszczególnych latach + średni / maksymalny CVSS |

`_cve_index.py` to wspólny parser (json → wiersz z 9 komórkami) i funkcje pomocnicze we/wy, z których korzystają wszystkie powyższe skrypty.

## Harmonogram

`.github/workflows/release.yml` uruchamia się co 4 godziny według `37 */4 * * *` UTC, a dodatkowo po każdym pushu do `main`. Typowy przebieg:

1. **Klonowanie** [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5) w trybie shallow.
2. **tsv.py --rebuild** — przejście przez wszystkie pliki JSON z CVE i zapis `data/cve-YYYY.tsv`.
3. **cwe.py** — pobranie katalogu MITRE CWE → `data/cwe.{tsv,slim.tsv}`.
4. **cwe_zh.py** — pobranie chińskich nazw z cwe.org.cn → `data/cwe.zh.tsv`.
5. **cwe_report.py** — rankingi Top-N CWE → `report/cwe.report.*`.
6. **latest.py** — 10 najnowszych CVE → `report/cve.latest-10.report.*`.
7. **report.py** — statystyki roczne → `report/cve.report.*`.
8. **Sklejanie inline** — wstawienie raportów w markdownie do `README.md` i `README.cn.md` (znaczniki BEGIN/END, operacja idempotentna).
9. **Commit** nowych plików `data/`, `report/` i README z powrotem do `main`.
10. **xz -9** na każdym zmienionym rocznym pliku TSV i ponowne spakowanie `cve-all.tar.xz`.
11. **Upload** do wydania [`data`](https://github.com/x-cmd/cve/releases/tag/data) na GitHubie — tylko zmienione assety (porównanie `cmp` bajt po bajcie z tarballem z poprzedniego wydania).

W dniu bez zmian (zero nowości z upstreamu) kroki 9-11 są całkowicie pomijane, więc sumy sha256 zapisane w cache u odbiorców pozostają aktualne.

## Co gdzie trafia

- **`data/cve-*.tsv`** **nie** trafia do gita. Pliki są budowane od nowa przy każdym przebiegu CI i publikowane wyłącznie jako assety wydania `cve-YYYY.tsv.xz`.
- **`report/*.{tsv,md}`** TRAFIA do gita. Wstępnie zagregowane rankingi i pliki markdown ze strony głównej są źródłem prawdy dla tabel w README.
- **`data/cwe.{tsv,slim.tsv,zh.tsv}`** TRAFIA do gita. Zmieniają się rzadko (najwyżej raz na kwartał), więc ich commitowanie niewiele kosztuje.

## 9 kolumn (TL;DR — pełny opis dalej)

`cve`, `year`, `no`, `vp`, `ghsa`, `score`, `patched`, `cwe`, `desc`. Znaczenie poszczególnych pól znajdziesz w [`2-latest-cves-explained.md`](./2-latest-cves-explained.md).

## Co czytać dalej

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — jak obliczane są tabele Top 10 CWE
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — YTD, CVE z oceną i bez oceny, sumy
- [`5-using-the-data.md`](./5-using-the-data.md) — konkretne przepisy z użyciem curl / `x cve` / Pythona
