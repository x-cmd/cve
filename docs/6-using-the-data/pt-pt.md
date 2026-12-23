---
x-title: "Utilizar os dados"
x-desc: "Três formas de consumir os dados CVE / CWE — curl + xz sobre os TSV em bruto, o módulo de shell x cve e DuckDB / pandas."
x-sidebar: "Utilizar os dados"
x-keywords: "curl base de dados CVE, xz TSV, módulo de shell x cve, DuckDB CVE, pandas CVE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Utilizar os dados"
      inLanguage: 'pt-PT'
      about: "consumo de dados"
---

# Utilizar os dados

Três formas de consumir os dados CVE / CWE, por ordem crescente de custo de integração.

## 1. TSV em bruto (`curl` + `xz`)

Os dados estão em [github.com/x-cmd/cve/releases/tag/data](https://github.com/x-cmd/cve/releases/tag/data) como TSV simples comprimidos com xz. Sem instalação, sem módulo de shell, sem API key.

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

As 9 colunas de `cve-YYYY.tsv` estão documentadas em [`3-latest-cves-explained`](./3-latest-cves-explained.en.md). Um exemplo resolvido:

```sh
# Top 10 CVEs by score in 2026
awk -F'\t' '$6!=""' cve-2026.tsv \
  | sort -t$'\t' -k6,6nr \
  | head -10 \
  | cut -f1,4,6
```

## 2. Módulo de shell `x cve`

O [`x cve`](https://x-cmd.com/mod/cve) envolve os TSV e disponibiliza uma pequena CLI para consultar um registo de cada vez. Instala o [x-cmd](https://x-cmd.com/install) e, em seguida:

```sh
x cve                          # list all CVEs (newest first)
x cve fz                       # fzf picker
x cve info CVE-2024-0001        # one record by id (YYYY-NNNN shorthand works too)
x cve detail CVE-2024-0001      # full upstream JSON from CVEProject/cvelistV5
x shodan cve CVE-2024-0001      # EPSS + KEV + exploit-writeups enrichment
x cwe ls                        # every CWE in the catalog
x cwe 79                        # one CWE's full description
```

O `x cve` lê os TSV anuais a partir dos assets das releases deste repositório, pelo que funciona em ambientes air-gapped depois de os assets terem sido transferidos.

## 3. Python — DuckDB / pandas / polars

Os TSV são texto simples; qualquer um dos três os lê diretamente.

### DuckDB (recomendado para consultas ao estilo SQL)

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

O `union_all_by_name` do DuckDB junta os 28 ficheiros anuais numa única tabela lógica:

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

## Quando escolher cada um

- **Um único registo, navegação, enriquecimento de resultados do Shodan** → `x cve` (opção 2).
- **Análise em grande volume, joins em Python/R/DuckDB, ETL por script** → TSV em bruto (opção 1 ou 3).

Os TSV em bruto contêm os mesmos dados em qualquer dos casos — o `x cve` é apenas uma pequena camada de conveniência por cima.

## O que vem a seguir

- A referência do esquema: [`3-latest-cves-explained`](./3-latest-cves-explained.en.md).
- A lógica de join e classificação das CWE: [`4-top-cwes-explained`](./4-top-cwes-explained.en.md).
- Como os dados são construídos: [`2-how-data-is-built`](./2-how-data-is-built.en.md).
- [README.md](../../README.md) para as tabelas atualizadas.
