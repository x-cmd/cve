---
x-title: "Como são calculadas as tabelas dos principais CWE"
x-desc: "Como as linhas de CVE são cruzadas com os identificadores CWE, ordenadas por contagem e por CVSS médio, e porque existe a janela «desde 2024»."
x-sidebar: "Os principais CWE explicados"
x-keywords: "cruzamento CWE, CVSS médio, desde 2024, MIN_CVE_FOR_SCORE_RANK, top 100 CWE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Como são calculadas as tabelas dos principais CWE"
      inLanguage: 'pt-PT'
      about: "Classificação de CWE"
---

# Como são calculadas as tabelas Top CWE

As duas tabelas CWE do [`README.md`](../../README.md) resultam da mesma junção (join), ordenada de duas formas diferentes. Esta página explica o que faz a junção, o que significam os dois critérios de ordenação e porque é que os números mudam com o tempo.

## A junção: cada CVE × cada CWE que referencia

Cada linha de CVE em `data/cve-YYYY.tsv` tem uma coluna `cwe` com um ou mais ids CWE (sem o prefixo, unidos por `;`):

```text
CVE-2024-12345  cwe="79;352"     # XSS + CSRF
CVE-2024-67890  cwe="89"          # SQL Injection
CVE-2024-99999  cwe=""            # no weakness category assigned
```

Para a ordenação, **explodimos** as linhas com vários CWE num registo por par (CVE, CWE). Um CVE com `cwe="79;352"` soma +1 tanto ao CWE-79 como ao CWE-352. Um CVE com `cwe` vazio não soma a nenhum.

## Ordenação por número de CVE

`report/cwe.top100.by-cve-count.report.tsv` ordena todos os CWE por ordem decrescente dessa contagem explodida. Desempate estável: por pontuação CVSS média, por ordem decrescente, e depois por id CWE, por ordem crescente.

**Porque existe a vista «since 2024»:** sem uma janela temporal, a vista de todos os anos é dominada por CVE de 2008-2018 — aparecem todas as injeções SQL da era PHP de 2010, e as classes modernas (prompt injection em LLM, autorização de agentes, cadeia de fornecimento MCP) nunca chegam ao topo da lista. A vista `since 2024` descarta tudo o que é anterior a 2024, para que a ordenação reflita **aquilo em que os engenheiros estão a errar neste momento** — ver a constante SINCE_YEAR em [`.x-cmd/cwe_report.py`](https://github.com/x-cmd/cve/blob/main/.x-cmd/cwe_report.py).

## Ordenação por CVSS médio

`report/cwe.top100.by-cve-score.report.tsv` ordena os CWE pela **pontuação base CVSS média** dos CVE associados (com pelo menos 10 amostras por CWE — ver `MIN_CVE_FOR_SCORE_RANK`).

**Porquê a média e não a mediana:** as pontuações CVSS concentram-se em torno de valores discretos (4.0, 7.5, 9.8, etc.), e a mediana deixaria todos os CWE empatados em 7.5. A média reflete se uma classe pontua *sistematicamente* mais alto do que outra.

**Porquê o mínimo de «pelo menos 10 amostras»:** de outro modo, um único CVE-2020-1234 classificado como `Embedded Malicious Code` (CWE-506) com pontuação 9.8 dominaria a ordenação — trata-se de um incidente isolado, não de uma tendência da classe. O mínimo de 10 amostras elimina esses casos atípicos.

## O que não entra na ordenação

- **Vistas e categorias CWE** (CWE-699 "Software Development", CWE-1000 "Research Concepts"). O `cwe_report.py` ordena apenas CWE individuais; as categorias agregadas não são apresentadas aqui. Se precisares delas, obtém o catálogo MITRE diretamente ([cwe.mitre.org/data/csv/2000.csv.zip](https://cwe.mitre.org/data/csv/2000.csv.zip)).
- **CVE com CWE vazio.** Cerca de 15-20% dos CVE recentes têm um `problemTypes[]` vazio no JSON de origem. Aparecem nas estatísticas por ano, mas em nenhuma ordenação de CWE.
- **CVE retirados / rejeitados.** Assim que o MITRE marca um registo como `REJECT`, o nosso pipeline elimina-o na reconstrução seguinte do `tsv.py` — essas linhas desaparecem simplesmente do catálogo.

## Porque é que os números mudam entre execuções

A tabela muda a cada 4 horas por duas razões:

1. **Chegada de novos CVE.** Em 2026, o MITRE publica cerca de 50-200 CVE por dia; cada um pode referenciar novos ids CWE ou reforçar os existentes.
2. **Reclassificação por parte das CNA.** Uma CNA pode publicar uma atualização ao `problemTypes[]` de um CVE — por exemplo, acrescentando o CWE-862 a um CVE que originalmente só tinha o CWE-79. A nossa reconstrução deteta-o na execução seguinte; o número de linhas e a ordenação mudam em conformidade.

Os TSV pré-agregados são submetidos ao git em cada execução de CI, pelo que podes usar `git log -- report/cwe.top100.by-cve-count.since-2024.report.tsv` para ver a evolução histórica da ordenação.

## Como é construído o ficheiro

O `.x-cmd/cwe_report.py` faz a junção e a ordenação e gera os dois TSV (todos os anos + desde 2024) e dois ficheiros markdown (inglês + chinês). A versão chinesa só é gerada quando `data/cwe.zh.tsv` tem pelo menos uma linha — ver [`1-how-data-is-built.md`](./1-how-data-is-built.md) para saber como é preenchido esse ficheiro.

## O que ler a seguir

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — pipeline + scripts
- [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) — significado das colunas
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — a terceira tabela do README
- [`5-using-the-data.md`](./5-using-the-data.md) — obtém os TSV da ordenação e analisa-os à tua maneira
