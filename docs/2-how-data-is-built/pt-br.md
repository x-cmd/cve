---
x-title: "Como os dados são gerados"
x-desc: "Como o CVEProject/cvelistV5 vira TSVs por ano neste repositório, a cada 4 horas."
x-sidebar: "Como os dados são gerados"
x-keywords: "cvelistV5, tsv.py, cwe.py, cwe_zh.py, release.yml, pipeline de CI, xz"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Como os dados são gerados"
      inLanguage: 'pt-BR'
      about: "pipeline x-cmd/cve"
---

# Como os dados são gerados

A cada 4 horas, uma execução de CI no GitHub Actions clona o [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5), percorre todos os registros CVE em JSON e gera um TSV de 9 colunas indexado por ano. O catálogo CWE da MITRE é obtido da mesma forma. O pipeline inteiro são seis scripts Python e um arquivo de workflow, tudo sem dependências.

## Visão geral do pipeline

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

## Os scripts (todos em Python 3.8+ stdlib)

| Script | Lê | Grava | O que faz |
|---|---|---|---|
| `.x-cmd/tsv.py` | JSON do cvelistV5 | `data/cve-YYYY.tsv` | uma linha por CVE, 9 colunas, ordenação numérica decrescente por NNNN |
| `.x-cmd/cwe.py` | 2000.csv da MITRE | `data/cwe.tsv` + `data/cwe.slim.tsv` | catálogo completo de 21 colunas + 2 colunas id→nome |
| `.x-cmd/cwe_zh.py` | HTML por id do cwe.org.cn | `data/cwe.zh.tsv` | o espelho oficial da MITRE em chinês, ~91% de cobertura |
| `.x-cmd/cwe_report.py` | `data/cve-*.tsv` + `data/cwe.{slim,zh}.tsv` | `report/cwe.report.{tsv,md,zh.md}` | Top-N de CWE por contagem / por score |
| `.x-cmd/latest.py` | `data/cve-*.tsv` (só o início) | `report/cve.latest-N.report.{tsv,md}` | os N CVEs mais recentes para a tabela da página inicial |
| `.x-cmd/report.py` | `data/cve-*.tsv` | `report/cve.report.{tsv,md}` | volume de CVEs por ano + CVSS médio / máximo |

`_cve_index.py` é o parser compartilhado (json → linha de 9 células) e reúne os helpers de E/S usados por todos os itens acima.

## Agendamento

O `.github/workflows/release.yml` roda a cada 4 horas em `37 */4 * * *` UTC e também a cada push na `main`. Uma execução típica:

1. **Clone** raso (shallow) do [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5).
2. **tsv.py --rebuild** — percorre todos os JSONs de CVE e grava `data/cve-YYYY.tsv`.
3. **cwe.py** — baixa o catálogo CWE da MITRE → `data/cwe.{tsv,slim.tsv}`.
4. **cwe_zh.py** — baixa os nomes em chinês do cwe.org.cn → `data/cwe.zh.tsv`.
5. **cwe_report.py** — rankings Top-N de CWE → `report/cwe.report.*`.
6. **latest.py** — os 10 CVEs mais recentes → `report/cve.latest-10.report.*`.
7. **report.py** — estatísticas por ano → `report/cve.report.*`.
8. **Costura inline** — insere os relatórios em markdown no `README.md` e no `README.cn.md` (marcadores BEGIN/END, idempotente).
9. **Commit** dos novos arquivos de `data/`, `report/` e README de volta na `main`.
10. **xz -9** em cada TSV anual alterado e reempacotamento do `cve-all.tar.xz`.
11. **Upload** para a release [`data`](https://github.com/x-cmd/cve/releases/tag/data) no GitHub — apenas dos assets alterados (`cmp` byte a byte contra o tarball da release anterior).

Um dia sem novidades (nenhuma mudança no upstream) pula por completo os passos 9-11; os sha256 que os consumidores têm em cache continuam válidos.

## Onde cada coisa vai parar

- **`data/cve-*.tsv`** **não** está no git. É reconstruído a cada execução do CI e distribuído somente como o asset de release `cve-YYYY.tsv.xz`.
- **`report/*.{tsv,md}`** ESTÁ no git. Os rankings pré-agregados e os markdowns da página inicial são a fonte da verdade para as tabelas do README.
- **`data/cwe.{tsv,slim.tsv,zh.tsv}`** ESTÁ no git. Eles mudam raramente (no máximo uma vez por trimestre), então fazer commit deles sai barato.

## As 9 colunas (TL;DR — referência completa mais adiante)

`cve`, `year`, `no`, `vp`, `ghsa`, `score`, `patched`, `cwe`, `desc`. Veja [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) para o significado de cada campo.

## O que ler em seguida

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — como as tabelas Top 10 de CWE são calculadas
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — YTD, com score vs. sem score, totais
- [`5-using-the-data.md`](./5-using-the-data.md) — receitas práticas com curl / `x cve` / Python
