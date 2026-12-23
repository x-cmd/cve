---
x-title: "Korzystanie z danych"
x-desc: "Trzy sposoby korzystania z danych CVE / CWE — curl + xz na surowych plikach TSV, moduł powłoki x cve oraz DuckDB / pandas."
x-sidebar: "Korzystanie z danych"
x-keywords: "curl baza CVE, xz TSV, moduł powłoki x cve, DuckDB CVE, pandas CVE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Korzystanie z danych"
      inLanguage: 'pl'
      about: "korzystanie z danych"
---

# Korzystanie z danych

Trzy sposoby korzystania z danych CVE / CWE, od najprostszego w integracji do najbardziej wymagającego.

## 1. Surowe pliki TSV (`curl` + `xz`)

Dane znajdują się pod adresem [github.com/x-cmd/cve/releases/tag/data](https://github.com/x-cmd/cve/releases/tag/data) jako zwykłe pliki TSV skompresowane xz. Bez instalacji, bez modułu powłoki, bez klucza API.

```sh
# One year of CVEs (~5 MB xz)
curl -fsSL https://github.com/x-cmd/cve/releases/download/data/cve-2026.tsv.xz \
  | xz -dc > cve-2026.tsv

# Whole catalog (~21 MB xz)
curl -fsSL https://github.com/x-cmd/cve/releases/download/data/cve-all.tar.xz \
  | tar -xJ

# Just the CWE catalog (~150 KB xz)
curl -fsSL https://github.com/x-cmd/cve/releases/download/data/cwe.tsv.xz \
  | xz -dc > cwe.tsv
```

9 kolumn pliku `cve-YYYY.tsv` opisano w [`3-latest-cves-explained`](./3-latest-cves-explained.en.md). Przykład krok po kroku:

```sh
# Top 10 CVEs by score in 2026
awk -F'\t' '$6!=""' cve-2026.tsv \
  | sort -t$'\t' -k6,6nr \
  | head -10 \
  | cut -f1,4,6
```

## 2. Moduł powłoki `x cve`

[`x cve`](https://x-cmd.com/mod/cve) opakowuje pliki TSV i udostępnia niewielkie CLI do wyszukiwania pojedynczych rekordów. Zainstaluj [x-cmd](https://x-cmd.com/install), a potem:

```sh
x cve                          # list all CVEs (newest first)
x cve fz                       # fzf picker
x cve info CVE-2024-0001        # one record by id (YYYY-NNNN shorthand works too)
x cve detail CVE-2024-0001      # full upstream JSON from CVEProject/cvelistV5
x shodan cve CVE-2024-0001      # EPSS + KEV + exploit-writeups enrichment
x cwe ls                        # every CWE in the catalog
x cwe 79                        # one CWE's full description
```

`x cve` czyta roczne pliki TSV z zasobów wydania tego repozytorium, więc po ich pobraniu działa w środowisku air-gapped.

## 3. Python — DuckDB / pandas / polars

Pliki TSV to czysty tekst; wszystkie trzy biblioteki czytają je bezpośrednio.

### DuckDB (zalecany do zapytań w stylu SQL)

```python
import duckdb
con = duckdb.connect()
con.execute("INSTALL httpfs; LOAD httpfs;")

# One year via HTTP
df = con.execute("""
  SELECT * FROM read_csv(
    'https://github.com/x-cmd/cve/releases/download/data/cve-2026.tsv.xz',
    delim='\t', header=true, compression='gzip'
  )
""").df()
```

Opcja `union_all_by_name` w DuckDB łączy wszystkie 28 rocznych plików w jedną logiczną tabelę:

```python
years = list(range(2024, 2027))
tables = [
    f"read_csv('https://github.com/x-cmd/cve/releases/download/data/cve-{y}.tsv.xz', delim='\\t', header=true, compression='gzip')"
    for y in years
]
df_all = con.execute(" UNION ALL ".join(tables)).df()

# Every XSS CVE scored >= 7 since 2024
xss = df_all.filter(
    (df_all["cwe"].fillna("").str.contains(r"(^|;)79(;|$)")) &
    (df_all["score"].astype(float) >= 7)
).sort("score", descending=True)
```

### pandas

```python
import pandas as pd
df = pd.read_csv("cve-2026.tsv", sep="\t", dtype=str, keep_default_na=False)
df["score"] = pd.to_numeric(df["score"], errors="coerce")
df["patched"] = df["patched"].astype(int)

# Top vendors for CWE-79 (XSS) since 2024
mask = df["cwe"].str.contains(r"(^|;)79(;|$)", regex=True, na=False)
vendors = (
    df[mask].assign(v=df["vp"].str.split(";"))
            .explode("v")["v"]
            .value_counts()
            .head(20)
)
```

### polars

```python
import polars as pl
df = pl.read_csv("cve-2026.tsv", separator="\t", infer_schema_length=10000)
xss = df.filter(
    pl.col("cwe").str.contains(r"(^|;)79(;|$)"),
    pl.col("score").cast(pl.Float64, strict=False) >= 7,
).sort("score", descending=True)
```

## Kiedy co wybrać

- **Pojedynczy rekord, przeglądanie, wzbogacanie danych z Shodan** → `x cve` (opcja 2).
- **Analizy masowe, łączenie z danymi w Pythonie/R/DuckDB, skryptowe ETL** → surowe TSV (opcja 1 lub 3).

Tak czy inaczej, to te same surowe dane TSV — `x cve` to tylko mała, wygodna nakładka.

## Co dalej

- Dokumentacja schematu: [`3-latest-cves-explained`](./3-latest-cves-explained.en.md).
- Logika łączenia z CWE i tworzenia rankingu: [`4-top-cwes-explained`](./4-top-cwes-explained.en.md).
- Jak powstają dane: [`2-how-data-is-built`](./2-how-data-is-built.en.md).
- [README.md](../../README.md) z aktualizowanymi na bieżąco tabelami.
