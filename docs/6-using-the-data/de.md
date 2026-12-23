---
x-title: "Die Daten verwenden"
x-desc: "Drei Wege, die CVE-/CWE-Daten zu nutzen – curl + xz auf den rohen TSV-Dateien, das Shell-Modul x cve und DuckDB / pandas."
x-sidebar: "Die Daten verwenden"
x-keywords: "curl CVE database, xz TSV, x cve shell module, DuckDB CVE, pandas CVE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Die Daten verwenden"
      inLanguage: 'de'
      about: "Datennutzung"
---

# Daten verwenden

Drei Wege, die CVE-/CWE-Daten zu nutzen, geordnet nach steigendem Integrationsaufwand.

## 1. Rohe TSVs (`curl` + `xz`)

Die Daten liegen unter [github.com/x-cmd/cve/releases/tag/data](https://github.com/x-cmd/cve/releases/tag/data) als einfache, xz-komprimierte TSVs. Keine Installation, kein Shell-Modul, kein API-Key.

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

Die 9 Spalten von `cve-YYYY.tsv` sind in [`3-latest-cves-explained`](./3-latest-cves-explained.en.md) dokumentiert. Ein Beispiel:

```sh
# Top 10 CVEs by score in 2026
awk -F'\t' '$6!=""' cve-2026.tsv \
  | sort -t$'\t' -k6,6nr \
  | head -10 \
  | cut -f1,4,6
```

## 2. Shell-Modul `x cve`

[`x cve`](https://x-cmd.com/mod/cve) kapselt die TSVs und bietet eine kleine CLI zum Nachschlagen einzelner Datensätze. Installieren Sie [x-cmd](https://x-cmd.com/install) und dann:

```sh
x cve                          # list all CVEs (newest first)
x cve fz                       # fzf picker
x cve info CVE-2024-0001        # one record by id (YYYY-NNNN shorthand works too)
x cve detail CVE-2024-0001      # full upstream JSON from CVEProject/cvelistV5
x shodan cve CVE-2024-0001      # EPSS + KEV + exploit-writeups enrichment
x cwe ls                        # every CWE in the catalog
x cwe 79                        # one CWE's full description
```

`x cve` liest die nach Jahren getrennten TSVs aus den Release-Assets dieses Repositorys und funktioniert daher auch air-gapped, sobald die Assets heruntergeladen sind.

## 3. Python — DuckDB / pandas / polars

Die TSVs sind reiner Text; alle drei lesen sie direkt ein.

### DuckDB (empfohlen für SQL-artige Abfragen)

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

Mit `union_all_by_name` fasst DuckDB alle 28 Jahresdateien zu einer logischen Tabelle zusammen:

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

## Wann welche Variante?

- **Einzelner Datensatz, Stöbern, Anreicherung von Shodan-Daten** → `x cve` (Option 2).
- **Massenanalysen, Joins in Python/R/DuckDB, geskriptetes ETL** → rohe TSVs (Option 1 oder 3).

Die Daten in den rohen TSVs sind in beiden Fällen dieselben — `x cve` ist nur eine kleine Komfortschicht obendrauf.

## Wie geht es weiter?

- Die Schema-Referenz: [`3-latest-cves-explained`](./3-latest-cves-explained.en.md).
- Die CWE-Join- und Ranking-Logik: [`4-top-cwes-explained`](./4-top-cwes-explained.en.md).
- Wie die Daten erzeugt werden: [`2-how-data-is-built`](./2-how-data-is-built.en.md).
- [README.md](../../README.md) mit den Live-Tabellen.
