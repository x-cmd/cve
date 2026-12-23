---
x-title: "Como ler a tabela de crescimento anual de CVEs"
x-desc: "Como ler a tabela anual de volume de CVEs + estatísticas CVSS — YTD, com e sem pontuação, o que os totais significam."
x-sidebar: "Estatísticas anuais explicadas"
x-keywords: "estatísticas de CVE por ano, YTD na data, com e sem pontuação, cve.report.tsv, total"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Como ler a tabela de crescimento anual de CVEs"
      inLanguage: 'pt-BR'
      about: "cve.report.tsv"
---

# Como ler a tabela de crescimento anual de CVEs

A terceira tabela do [`README.md`](../../README.md) — "How fast is CVE growing?" — vem de `report/cve.report.{tsv,md}`. Ela mostra o volume de CVEs + a contagem com score + o CVSS médio + o máximo para cada ano desde 1999.

## As colunas

| Campo | O que é | Como usar |
|---|---|---|
| `Year` | O ano com 4 dígitos, ou `**Total**` | As linhas de cada ano podem ser ordenadas; a linha Total é a soma de todos os anos |
| `CVEs` | Contagem de linhas de CVE no ano | O número efetivo de novas vulnerabilidades publicadas naquele ano civil |
| `Scored` | Dessas, quantas têm um score CVSS preenchido | Scored / total = "% com score". Um score em branco significa que nenhum CVSS foi publicado, não "severidade baixa" |
| `Avg score` | Média do CVSS entre as que têm score | Um resumo em um único número; engana em amostras pequenas, é útil para ver tendências |
| `Max score` | O maior CVSS visto no ano | O indicador de "qual foi a pior coisa que este ano produziu" |

A linha do ano corrente traz a anotação `YTD` (por exemplo, `2026 (YTD as of 2026-09-12)`) porque o ano ainda não acabou — a contagem de `CVEs` é parcial, não final. É o mesmo tipo de número do fechamento do ano, só que menor.

## A linha de total

`Total` é a **soma de todos os anos**, não a contagem de ids de CVE únicos. Como o catálogo mantém os registros históricos (não removemos retroativamente as CVEs retiradas), o total é monotonicamente não decrescente — ele só cresce ou fica estável à medida que novos anos são adicionados.

Existem dois totais relacionados, em arquivos diferentes:

- `Total` de `report/cve.report.tsv` — soma de `CVEs` ao longo dos anos (tamanho bruto do catálogo). Em 2026-09-12, é de ~370.000.
- O `sum(r[2] for r in rows_since)` do ranking de CWEs em `cwe_report.py` — pares `(CVE, CWE)` distintos na janela `since 2024`. É outro número; não está no README.

## Por que alguns anos têm Avg score `—`

Anos sem nenhuma CVE com score (2000, nos dados atuais) exibem a célula `Avg score` como um travessão (`—`), em vez de `0.0` ou `NaN`. O TSV traz o mesmo travessão. A linha Total calcula `avg = sum(scored_count × year_avg) / sum(scored_count)` — uma média ponderada entre os anos —, então continua fazendo sentido quando alguns anos não contribuem com nenhum score.

## Com que velocidade o catálogo está crescendo de fato?

![CVE records per year, 1999 → 2026](./assets/cve-growth.svg)

Anos recentes:

- 2018: 16.188 CVEs
- 2020: 19.392
- 2022: 26.445
- 2024: 38.451
- 2026 YTD (13 de set.): 56.168 — a caminho de ~75.000 até o fim do ano

O intervalo de duplicação está encolhendo: de 2018 → 2023 (5 anos) quase dobrou (16 mil → 30 mil), e de 2023 → 2026 (3 anos) está a caminho de 2,5×. De 2024 → 2026, está dobrando em apenas dois anos. O crescimento está acelerando, não estável.

Se a sua varredura de segurança é anual, você está de 6 a 12 meses atrasado em relação às divulgações do ano mais recente. A atualização a cada 4 horas no CI deste repositório é uma resposta; a assinatura por fonte (RSS do NVD, avisos dos fornecedores) é outra.

## Por que o intervalo de ids de CVE é maior que a contagem de linhas

Em todos os anos, o TSV anual contém menos linhas do que o maior valor da sequência NNNN faria supor. Amostra (calculada a partir de `data/cve-YYYY.tsv`):

| Ano | Linhas | NNNN máximo | Lacuna | Lacuna % |
|---|---|---|---|---|
| 2014 | 8.426 | 125.128 | 116.702 | 93% |
| 2015 | 8.110 | 1.142.857 | 1.134.747 | 99% |
| 2018 | 16.187 | 1.999.047 | 1.982.860 | 99% |
| 2024 | 38.450 | 58.382 | 19.932 | 34% |
| 2026 YTD | 56.167 | 90.679 | 34.512 | 38% |

As lacunas de 98-99% em 2014-2019 não são bugs. Naquela época, a MITRE atribuía **grandes blocos de ids reservados** às grandes CNAs — Microsoft, Apple, Adobe, Google e Oracle receberam, cada uma, faixas inteiras de 10000 ids e preencheram só uma fração. O retrato concreto de 2014 (verificado na árvore JSON `cvelistV5` do upstream):

| Faixa NNNN de 2014 | Linhas | Provável dono |
|---|---|---|
| 1 – 9.999 | 8.162 | uso geral / CNAs pequenas |
| 10.000 – 19.999 | 102 | Microsoft (reservada) |
| 20.000 – 99.999 | 0 | (nenhuma CNA preencheu esta faixa) |
| 100.000 – 109.999 | 39 | Microsoft (faixa intermediária) |
| 120.000 – 125.127 | 123 | Apple (bloco do fim de 2014) |

Ou seja, a lacuna de 93% em 2014 se deve a dois grandes blocos reservados para a Microsoft (100 mil) e a Apple (120 mil), cada um com 1-2% de preenchimento. A lacuna de 99% em 2015 segue o mesmo padrão. Quando o sistema baseado em CNAs amadureceu, por volta de 2020, a lacuna se estabilizou em 38-53%, que é a combinação em regime estável de:

- **Blocos reservados** que as CNAs detêm, mas ainda não atribuíram.
- Registros **REJECT** — a MITRE marca uma CVE como retirada; removemos a linha no próximo rebuild, mas o número do id nunca é reutilizado.
- **Mesclagem de duplicatas** — vários arquivos JSON que descrevem a mesma CVE são deduplicados em uma única linha pela chave `cve_id` do `tsv.py`.

É por isso que a [issue #3](https://github.com/x-cmd/cve/issues/3) importa: uma ordenação lexicográfica antiga colocaria `CVE-2026-99999` **antes** de `CVE-2026-10000` (porque `'9' > '1'` na comparação de strings), escondendo o verdadeiro maior id sob uma montanha de posições reservadas, mas vazias. Ordenar pelo inteiro NNNN deixa a lacuna visível e o arquivo navegável.

## O que significa "com score"

Uma CVE está "com score" quando a CNA publicou pelo menos um vetor CVSS — v2.0, v3.0, v3.1 ou v4.0. CVEs mais antigas (1999-2016) e CNAs menores tendem a deixar o campo vazio; CVEs modernas quase sempre têm score (mais de 98% de 2024 em diante).

O pipeline armazena o **maior** score entre as quatro versões, na ordem de prioridade v4 → v3.1 → v3.0 → v2. A coluna `score` em `cve-YYYY.tsv` é esse número único; o JSON bruto do upstream (acessível via `x cve detail CVE-YYYY-NNNN`) traz o vetor completo.

## Como o arquivo é gerado

O `.x-cmd/report.py` percorre cada `data/cve-YYYY.tsv`, conta as linhas + as linhas com score + soma os scores por ano e então grava tanto o `cve.report.tsv` (5 colunas, legível por máquina) quanto o `cve.report.md` (tabela Markdown para o README).

## O que ler em seguida

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — pipeline + scripts
- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — as outras duas tabelas
- [`5-using-the-data.md`](./5-using-the-data.md) — consulte você mesmo o TSV anual
