---
x-title: "Como são construídos os dados"
x-desc: "Como o CVEProject/cvelistV5 se transforma em TSV por ano neste repositório, a cada 4 horas."
x-sidebar: "Como são construídos os dados"
x-keywords: "cvelistV5, tsv.py, cwe.py, cwe_zh.py, release.yml, pipeline de CI, xz"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Como são construídos os dados"
      inLanguage: 'pt-PT'
      about: "pipeline do x-cmd/cve"
---

# Como os dados são construídos

A cada 4 horas, uma execução de CI no GitHub Actions clona [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5), percorre todos os registos JSON de CVE e gera um TSV de 9 colunas indexado por ano. O catálogo CWE da MITRE é obtido da mesma forma. Todo o pipeline consiste em seis scripts Python e um ficheiro de workflow, tudo sem dependências.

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

## Os scripts (todos apenas com a stdlib de Python 3.8+)

| Script | Lê | Escreve | O que faz |
|---|---|---|---|
| `.x-cmd/tsv.py` | JSON do cvelistV5 | `data/cve-YYYY.tsv` | uma linha por CVE, 9 colunas, ordenação numérica decrescente por NNNN |
| `.x-cmd/cwe.py` | MITRE 2000.csv | `data/cwe.tsv` + `data/cwe.slim.tsv` | catálogo completo com 21 colunas + mapeamento id→nome com 2 colunas |
| `.x-cmd/cwe_zh.py` | HTML por id do cwe.org.cn | `data/cwe.zh.tsv` | espelho oficial chinês da MITRE, ~91% de cobertura |
| `.x-cmd/cwe_report.py` | `data/cve-*.tsv` + `data/cwe.{slim,zh}.tsv` | `report/cwe.report.{tsv,md,zh.md}` | Top-N de CWE por contagem / por score |
| `.x-cmd/latest.py` | `data/cve-*.tsv` (apenas o início) | `report/cve.latest-N.report.{tsv,md}` | os N CVE mais recentes para a tabela da página principal |
| `.x-cmd/report.py` | `data/cve-*.tsv` | `report/cve.report.{tsv,md}` | volume anual de CVE + CVSS médio / máximo |

`_cve_index.py` é o parser partilhado (json → linha de 9 células) e contém os auxiliares de E/S usados por todos os anteriores.

## Agendamento

`.github/workflows/release.yml` é executado a cada 4 horas, em `37 */4 * * *` UTC, e também a cada push para `main`. Uma execução típica:

1. **Clonar** [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5) em modo shallow.
2. **tsv.py --rebuild** — percorrer todos os JSON de CVE e escrever `data/cve-YYYY.tsv`.
3. **cwe.py** — obter o catálogo CWE da MITRE → `data/cwe.{tsv,slim.tsv}`.
4. **cwe_zh.py** — obter os nomes em chinês do cwe.org.cn → `data/cwe.zh.tsv`.
5. **cwe_report.py** — rankings Top-N de CWE → `report/cwe.report.*`.
6. **latest.py** — os 10 CVE mais recentes → `report/cve.latest-10.report.*`.
7. **report.py** — estatísticas anuais → `report/cve.report.*`.
8. **Inserção inline** — integrar os relatórios em markdown no `README.md` e no `README.cn.md` (marcadores BEGIN/END, idempotente).
9. **Fazer commit** dos novos ficheiros de `data/`, `report/` e README de volta para `main`.
10. **xz -9** em cada TSV anual alterado e voltar a empacotar o `cve-all.tar.xz`.
11. **Carregar** para a release [`data`](https://github.com/x-cmd/cve/releases/tag/data) do GitHub — apenas os assets alterados (`cmp` ao nível do byte contra o tarball da release anterior).

Num dia sem novidades (zero alterações a montante), os passos 9-11 são completamente ignorados; os sha256 que os consumidores têm em cache continuam válidos.

## Onde fica cada coisa

- **`data/cve-*.tsv`** **não** está no git. É reconstruído em cada execução de CI e distribuído apenas como asset de release `cve-YYYY.tsv.xz`.
- **`report/*.{tsv,md}`** ESTÁ no git. Os rankings pré-agregados e os markdowns da página principal são a fonte de verdade para as tabelas do README.
- **`data/cwe.{tsv,slim.tsv,zh.tsv}`** ESTÁ no git. Estes mudam raramente (uma vez por trimestre, no máximo), pelo que fazer commit deles sai barato.

## As 9 colunas (TL;DR — referência completa mais adiante)

`cve`, `year`, `no`, `vp`, `ghsa`, `score`, `patched`, `cwe`, `desc`. Consulta [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) para saber o significado de cada campo.

## O que ler a seguir

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — como são calculadas as tabelas Top 10 de CWE
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — YTD, com e sem score, totais
- [`5-using-the-data.md`](./5-using-the-data.md) — receitas concretas com curl / `x cve` / Python
