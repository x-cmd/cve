---
x-title: "Usando os dados"
x-desc: "Três formas de consumir os dados de CVE / CWE: curl + xz nos TSVs brutos, módulo de shell x cve e DuckDB / pandas."
x-sidebar: "Usando os dados"
x-keywords: "banco de dados CVE com curl, TSV xz, módulo de shell x cve, DuckDB CVE, pandas CVE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Usando os dados"
      inLanguage: 'pt-BR'
      about: "consumo de dados"
---

# Como usar os dados

Três maneiras de consumir os dados de CVE / CWE, em ordem crescente de custo de integração.

## 1. TSVs brutos (`curl` + `xz`)

Os dados ficam em [github.com/x-cmd/cve/releases/tag/data](https://github.com/x-cmd/cve/releases/tag/data) como TSVs simples compactados com xz. Sem instalação, sem módulo de shell, sem API key.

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

As 9 colunas de `cve-YYYY.tsv` estão documentadas em [`3-latest-cves-explained`](./3-latest-cves-explained.en.md). Um exemplo prático:

```sh
# Top 10 CVEs by score in 2026
awk -F'\t' '$6!=""' cve-2026.tsv \
  | sort -t$'\t' -k6,6nr \
  | head -10 \
  | cut -f1,4,6
```

## 2. Módulo de shell `x cve`

O [`x cve`](https://x-cmd.com/mod/cve) encapsula os TSVs e oferece uma pequena CLI para consultas de um único registro. Instale o [x-cmd](https://x-cmd.com/install) e depois:

```sh
x cve                          # list all CVEs (newest first)
x cve fz                       # fzf picker
x cve info CVE-2024-0001        # one record by id (YYYY-NNNN shorthand works too)
x cve detail CVE-2024-0001      # full upstream JSON from CVEProject/cvelistV5
x shodan cve CVE-2024-0001      # EPSS + KEV + exploit-writeups enrichment
x cwe ls                        # every CWE in the catalog
x cwe 79                        # one CWE's full description
```

O `x cve` lê os TSVs anuais a partir dos assets de release deste repositório, portanto funciona em ambientes air-gapped depois que os assets tiverem sido baixados.

## 3. Python — DuckDB / pandas / polars

Os TSVs são texto puro; os três os leem diretamente.

### DuckDB (recomendado para consultas em estilo SQL)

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

O `union_all_by_name` do DuckDB une todos os 28 arquivos anuais em uma única tabela lógica:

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

- **Um único registro, navegação, enriquecimento de dados do Shodan** → `x cve` (opção 2).
- **Análises em massa, joins no Python/R/DuckDB, ETL via script** → TSV bruto (opção 1 ou 3).

Os TSVs brutos são os mesmos dados de qualquer forma — o `x cve` é apenas uma pequena camada de conveniência por cima.

## Próximos passos

- A referência do schema: [`3-latest-cves-explained`](./3-latest-cves-explained.en.md).
- A lógica de join com CWE + ranqueamento: [`4-top-cwes-explained`](./4-top-cwes-explained.en.md).
- Como os dados são gerados: [`2-how-data-is-built`](./2-how-data-is-built.en.md).
- [README.md](../../README.md) para as tabelas atualizadas.
