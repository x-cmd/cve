---
x-title: "Como as tabelas de Top CWE são calculadas"
x-desc: "Como as linhas de CVE são cruzadas com os IDs de CWE, ranqueadas por contagem e por CVSS médio, e por que existe a janela \"desde 2024\"."
x-sidebar: "Top CWEs explicados"
x-keywords: "join de CWE, CVSS médio, desde 2024, MIN_CVE_FOR_SCORE_RANK, top 100 CWE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Como as tabelas de Top CWE são calculadas"
      inLanguage: 'pt-BR'
      about: "Ranking de CWE"
---

# Como as tabelas de Top CWE são calculadas

As duas tabelas de CWE no [`README.md`](../../README.md) vêm do mesmo join, ordenado de duas formas diferentes. Esta página explica o que o join faz, o que significam os dois eixos de ranqueamento e por que os números mudam com o tempo.

## O join: cada CVE × cada CWE que ele referencia

Cada linha de CVE em `data/cve-YYYY.tsv` tem uma coluna `cwe` com um ou mais ids de CWE (sem o prefixo, unidos por `;`):

```text
CVE-2024-12345  cwe="79;352"     # XSS + CSRF
CVE-2024-67890  cwe="89"          # SQL Injection
CVE-2024-99999  cwe=""            # no weakness category assigned
```

Para o ranking, fazemos o **explode** das linhas com vários CWEs em um registro por par (CVE, CWE). Um CVE com `cwe="79;352"` soma +1 tanto para o CWE-79 quanto para o CWE-352. Um CVE com `cwe` vazio não soma para nenhum.

## Ranking por contagem de CVEs

`report/cwe.top100.by-cve-count.report.tsv` ordena todos os CWEs em ordem decrescente por essa contagem após o explode. Desempate estável: pela média do score CVSS em ordem decrescente e depois pelo id do CWE em ordem crescente.

**Por que existe o "since 2024":** sem uma janela de tempo, a visão de todos os anos é dominada por CVEs de 2008-2018 — todo SQL injection da era PHP de 2010 aparece, e as classes modernas (prompt injection em LLM, autorização de agentes, supply chain de MCP) nunca chegam ao topo da lista. A visão `since 2024` descarta tudo o que é anterior a 2024, para que o ranking reflita **o que os engenheiros estão errando agora mesmo** — veja a constante SINCE_YEAR em [`.x-cmd/cwe_report.py`](https://github.com/x-cmd/cve/blob/main/.x-cmd/cwe_report.py).

## Ranking por média de CVSS

`report/cwe.top100.by-cve-score.report.tsv` ordena os CWEs pela **média do score base CVSS** dos CVEs associados (com pelo menos 10 amostras por CWE — veja `MIN_CVE_FOR_SCORE_RANK`).

**Por que a média e não a mediana:** os scores CVSS se concentram em torno de valores discretos (4.0, 7.5, 9.8 etc.), e a mediana deixaria todos os CWEs empatados em 7.5. A média reflete se uma classe pontua *sistematicamente* mais alto que outra.

**Por que o piso de "pelo menos 10 amostras":** um único CVE-2020-1234 classificado como `Embedded Malicious Code` (CWE-506) com score 9.8 dominaria o ranking — e isso é um incidente isolado, não uma tendência da classe. O piso de 10 amostras elimina esses outliers.

## O que fica de fora do ranking

- **Views e categorias de CWE** (CWE-699 "Software Development", CWE-1000 "Research Concepts"). O `cwe_report.py` ranqueia apenas CWEs individuais; categorias agregadas não aparecem aqui. Se precisar disso, baixe o catálogo da MITRE diretamente ([cwe.mitre.org/data/csv/2000.csv.zip](https://cwe.mitre.org/data/csv/2000.csv.zip)).
- **CVEs com CWE vazio.** Cerca de 15-20% dos CVEs recentes têm um `problemTypes[]` vazio no JSON de origem. Eles aparecem nas estatísticas por ano, mas em nenhum ranking de CWE.
- **CVEs retirados / rejeitados.** Assim que a MITRE marca um registro como `REJECT`, nosso pipeline o descarta no próximo rebuild do `tsv.py` — essas linhas simplesmente somem do catálogo.

## Por que os números mudam de uma execução para outra

A tabela muda a cada 4 horas por dois motivos:

1. **Novos CVEs chegando.** A MITRE publica cerca de 50-200 CVEs por dia em 2026; cada um pode referenciar novos ids de CWE ou reforçar os existentes.
2. **CNAs reclassificando.** Uma CNA pode publicar uma atualização no `problemTypes[]` de um CVE — por exemplo, adicionando o CWE-862 a um CVE que originalmente só tinha o CWE-79. Nosso rebuild captura isso na execução seguinte; a contagem de linhas e o ranking mudam de acordo.

Os TSVs pré-agregados são commitados no git a cada execução do CI, então você pode rodar `git log -- report/cwe.top100.by-cve-count.since-2024.report.tsv` para ver a evolução histórica do ranking.

## Como o arquivo é gerado

`.x-cmd/cwe_report.py` faz o join + ranqueamento e gera os dois TSVs (todos os anos + desde 2024) e dois arquivos markdown (inglês + chinês). A versão em chinês só é gerada quando `data/cwe.zh.tsv` tem pelo menos uma linha — veja [`1-how-data-is-built.md`](./1-how-data-is-built.md) para saber como esse arquivo é preenchido.

## O que ler em seguida

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — pipeline + scripts
- [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) — significado das colunas
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — a terceira tabela do README
- [`5-using-the-data.md`](./5-using-the-data.md) — baixe os TSVs de ranking e faça seus próprios recortes
