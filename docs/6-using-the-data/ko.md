---
x-title: "데이터 사용하기"
x-desc: "CVE / CWE 데이터를 활용하는 세 가지 방법은 원본 TSV에 curl + xz 사용, x cve shell 모듈, DuckDB / pandas입니다."
x-sidebar: "데이터 사용하기"
x-keywords: "curl CVE database, xz TSV, x cve shell module, DuckDB CVE, pandas CVE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "데이터 사용하기"
      inLanguage: 'ko'
      about: "데이터 활용"
---

# 데이터 활용하기

CVE / CWE 데이터를 활용하는 방법은 세 가지이며, 통합 비용이 낮은 순서로 소개합니다.

## 1. 원본 TSV (`curl` + `xz`)

데이터는 [github.com/x-cmd/cve/releases/tag/data](https://github.com/x-cmd/cve/releases/tag/data)에 xz로 압축한 일반 TSV 파일로 올라와 있습니다. 설치도, 셸 모듈도, API key도 필요 없습니다.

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

`cve-YYYY.tsv`의 9개 열은 [`3-latest-cves-explained`](./3-latest-cves-explained.en.md)에 설명되어 있습니다. 실제 예시는 다음과 같습니다.

```sh
# Top 10 CVEs by score in 2026
awk -F'\t' '$6!=""' cve-2026.tsv \
  | sort -t$'\t' -k6,6nr \
  | head -10 \
  | cut -f1,4,6
```

## 2. `x cve` 셸 모듈

[`x cve`](https://x-cmd.com/mod/cve)는 TSV를 감싸 레코드 한 건을 조회할 수 있는 간단한 CLI를 제공합니다. [x-cmd](https://x-cmd.com/install)를 설치한 다음 아래와 같이 실행합니다.

```sh
x cve                          # list all CVEs (newest first)
x cve fz                       # fzf picker
x cve info CVE-2024-0001        # one record by id (YYYY-NNNN shorthand works too)
x cve detail CVE-2024-0001      # full upstream JSON from CVEProject/cvelistV5
x shodan cve CVE-2024-0001      # EPSS + KEV + exploit-writeups enrichment
x cwe ls                        # every CWE in the catalog
x cwe 79                        # one CWE's full description
```

`x cve`는 이 저장소의 release asset에서 연도별 TSV를 읽으므로, asset을 한 번 내려받고 나면 air-gapped 환경에서도 동작합니다.

## 3. Python — DuckDB / pandas / polars

TSV는 일반 텍스트이므로 세 가지 모두 바로 읽을 수 있습니다.

### DuckDB (SQL 스타일 쿼리에 권장)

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

DuckDB의 `union_all_by_name`을 사용하면 28개의 연도별 파일 전체를 하나의 논리 테이블로 합칠 수 있습니다.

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

## 상황별 선택 기준

- **레코드 한 건 조회, 둘러보기, Shodan 정보 보강** → `x cve` (방법 2).
- **대량 분석, Python/R/DuckDB로의 조인, 스크립트 기반 ETL** → 원본 TSV (방법 1 또는 3).

어느 쪽이든 원본 TSV 데이터는 동일합니다. `x cve`는 그 위에 얹은 작은 편의 계층일 뿐입니다.

## 다음 단계

- 스키마 레퍼런스: [`3-latest-cves-explained`](./3-latest-cves-explained.en.md).
- CWE 조인 + 순위 산정 로직: [`4-top-cwes-explained`](./4-top-cwes-explained.en.md).
- 데이터 구축 방식: [`2-how-data-is-built`](./2-how-data-is-built.en.md).
- 실시간 표는 [README.md](../../README.md)에서 확인할 수 있습니다.
