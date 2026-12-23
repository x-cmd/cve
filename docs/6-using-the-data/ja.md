---
x-title: "データの利用方法"
x-desc: "CVE / CWE データを利用する方法は 3 つあります。生の TSV を curl + xz で扱う方法、x cve シェルモジュール、DuckDB / pandas です。"
x-sidebar: "データの利用方法"
x-keywords: "curl CVE database, xz TSV, x cve shell module, DuckDB CVE, pandas CVE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "データの利用方法"
      inLanguage: 'ja'
      about: "データの利用"
---

# データの使い方

CVE / CWE データを利用する方法は 3 つあります。以下、導入コストの低い順に紹介します。

## 1. 生の TSV（`curl` + `xz`）

データは [github.com/x-cmd/cve/releases/tag/data](https://github.com/x-cmd/cve/releases/tag/data) に、xz 圧縮されたプレーンな TSV として置かれています。インストールもシェルモジュールも API key も不要です。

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

`cve-YYYY.tsv` の 9 つの列については [`3-latest-cves-explained`](./3-latest-cves-explained.en.md) で解説しています。実行例は次のとおりです。

```sh
# Top 10 CVEs by score in 2026
awk -F'\t' '$6!=""' cve-2026.tsv \
  | sort -t$'\t' -k6,6nr \
  | head -10 \
  | cut -f1,4,6
```

## 2. `x cve` シェルモジュール

[`x cve`](https://x-cmd.com/mod/cve) は TSV をラップし、1 件ずつ検索するためのコンパクトな CLI を提供します。[x-cmd](https://x-cmd.com/install) をインストールしてから、次のように実行します。

```sh
x cve                          # list all CVEs (newest first)
x cve fz                       # fzf picker
x cve info CVE-2024-0001        # one record by id (YYYY-NNNN shorthand works too)
x cve detail CVE-2024-0001      # full upstream JSON from CVEProject/cvelistV5
x shodan cve CVE-2024-0001      # EPSS + KEV + exploit-writeups enrichment
x cwe ls                        # every CWE in the catalog
x cwe 79                        # one CWE's full description
```

`x cve` は、このリポジトリのリリースアセットにある年別の TSV を読み込みます。そのため、一度アセットを取得しておけば、エアギャップ環境でも動作します。

## 3. Python — DuckDB / pandas / polars

TSV はプレーンテキストなので、この 3 つのいずれでも直接読み込めます。

### DuckDB（SQL 風のクエリにおすすめ）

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

DuckDB の `union_all_by_name` を使うと、年別の 28 ファイルすべてを 1 つの論理テーブルに結合できます。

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

## どれを選ぶか

- **1 件の検索、ブラウジング、Shodan のエンリッチメント** → `x cve`（方法 2）。
- **大量データの分析、Python/R/DuckDB での結合、スクリプトによる ETL** → 生の TSV（方法 1 または 3）。

どちらの方法でも、元になる生の TSV は同じです。`x cve` は、その上にかぶせた便利な薄いレイヤーにすぎません。

## 次に読むもの

- スキーマのリファレンス：[`3-latest-cves-explained`](./3-latest-cves-explained.en.md)。
- CWE の結合とランキングのロジック：[`4-top-cwes-explained`](./4-top-cwes-explained.en.md)。
- データの構築方法：[`2-how-data-is-built`](./2-how-data-is-built.en.md)。
- 最新の表は [README.md](../../README.md) をご覧ください。
