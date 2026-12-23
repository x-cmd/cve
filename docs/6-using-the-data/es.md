---
x-title: "Uso de los datos"
x-desc: "Tres formas de consumir los datos de CVE / CWE: curl + xz sobre los TSV en bruto, el módulo de shell x cve y DuckDB / pandas."
x-sidebar: "Uso de los datos"
x-keywords: "base de datos CVE con curl, TSV con xz, módulo de shell x cve, CVE en DuckDB, CVE en pandas"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Uso de los datos"
      inLanguage: 'es'
      about: "consumo de datos"
---

# Uso de los datos

Tres formas de consumir los datos de CVE / CWE, de menor a mayor coste de integración.

## 1. TSV sin procesar (`curl` + `xz`)

Los datos están en [github.com/x-cmd/cve/releases/tag/data](https://github.com/x-cmd/cve/releases/tag/data) como simples TSV comprimidos con xz. Sin instalación, sin módulo de shell, sin API key.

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

Las 9 columnas de `cve-YYYY.tsv` están documentadas en [`3-latest-cves-explained`](./3-latest-cves-explained.en.md). Un ejemplo práctico:

```sh
# Top 10 CVEs by score in 2026
awk -F'\t' '$6!=""' cve-2026.tsv \
  | sort -t$'\t' -k6,6nr \
  | head -10 \
  | cut -f1,4,6
```

## 2. Módulo de shell `x cve`

[`x cve`](https://x-cmd.com/mod/cve) envuelve los TSV y ofrece una pequeña CLI para consultar registros uno a uno. Instala [x-cmd](https://x-cmd.com/install) y después:

```sh
x cve                          # list all CVEs (newest first)
x cve fz                       # fzf picker
x cve info CVE-2024-0001        # one record by id (YYYY-NNNN shorthand works too)
x cve detail CVE-2024-0001      # full upstream JSON from CVEProject/cvelistV5
x shodan cve CVE-2024-0001      # EPSS + KEV + exploit-writeups enrichment
x cwe ls                        # every CWE in the catalog
x cwe 79                        # one CWE's full description
```

`x cve` lee los TSV anuales de los assets de las releases de este repositorio, así que funciona en entornos air-gapped una vez descargados los assets.

## 3. Python — DuckDB / pandas / polars

Los TSV son texto plano; las tres herramientas los leen directamente.

### DuckDB (recomendado para consultas tipo SQL)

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

La opción `union_all_by_name` de DuckDB une los 28 archivos anuales en una sola tabla lógica:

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

## Cuándo elegir cada opción

- **Un solo registro, exploración, enriquecimiento de Shodan** → `x cve` (opción 2).
- **Análisis masivo, joins en Python/R/DuckDB, ETL mediante scripts** → TSV sin procesar (opción 1 o 3).

Los TSV sin procesar contienen los mismos datos en ambos casos: `x cve` es solo una pequeña capa de comodidad por encima.

## Siguientes pasos

- La referencia del esquema: [`3-latest-cves-explained`](./3-latest-cves-explained.en.md).
- El join con CWE y la lógica de clasificación: [`4-top-cwes-explained`](./4-top-cwes-explained.en.md).
- Cómo se generan los datos: [`2-how-data-is-built`](./2-how-data-is-built.en.md).
- [README.md](../../README.md) para las tablas actualizadas.
