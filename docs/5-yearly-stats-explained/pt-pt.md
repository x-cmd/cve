---
x-title: "Ler a tabela de crescimento anual de CVEs"
x-desc: "Como ler a tabela anual de volume de CVEs e estatísticas CVSS — YTD, com e sem pontuação, o que significam os totais."
x-sidebar: "Estatísticas anuais explicadas"
x-keywords: "estatísticas anuais de CVE, YTD à data de, com e sem pontuação, cve.report.tsv, total"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Ler a tabela de crescimento anual de CVEs"
      inLanguage: 'pt-PT'
      about: "cve.report.tsv"
---

# Como ler a tabela de crescimento anual de CVE

A terceira tabela do [`README.md`](../../README.md) — "How fast is CVE growing?" — provém de `report/cve.report.{tsv,md}`. Mostra o volume de CVE, o número de CVE com pontuação e o CVSS médio e máximo de cada ano desde 1999.

## As colunas

| Campo | O que é | Como o usar |
|---|---|---|
| `Year` | O ano com 4 dígitos, ou `**Total**` | As linhas de cada ano são ordenáveis; a linha Total é a soma de todos os anos |
| `CVEs` | Número de linhas CVE do ano | A contagem efetiva de novas vulnerabilidades publicadas nesse ano civil |
| `Scored` | Dessas, quantas têm uma pontuação CVSS não vazia | Scored / total = "% com pontuação". Uma pontuação em branco significa que não foi publicado nenhum CVSS, não "gravidade baixa" |
| `Avg score` | CVSS médio das que têm pontuação | Um resumo num só número; engana em amostras pequenas, é útil para ver tendências |
| `Max score` | CVSS mais alto registado no ano | O indicador de "qual foi o pior que este ano produziu" |

A linha do ano em curso tem uma anotação `YTD` (por exemplo, `2026 (YTD as of 2026-09-12)`) porque o ano ainda não terminou — a contagem `CVEs` é parcial, não é final. Tem a mesma forma que o número de fim de ano, só que é menor.

## A linha do total

`Total` é a **soma de todos os anos**, não o número de identificadores CVE únicos. Como o catálogo conserva os registos históricos (não eliminamos retroativamente as CVE retiradas), o total é monotonicamente não decrescente — só aumenta ou se mantém à medida que se acrescentam novos anos.

Existem dois totais relacionados, em ficheiros diferentes:

- `Total` em `report/cve.report.tsv` — soma de `CVEs` ao longo dos anos (tamanho bruto do catálogo). Em 2026-09-12, é de ~370 000.
- O `sum(r[2] for r in rows_since)` da classificação de CWE em `cwe_report.py` — pares `(CVE, CWE)` distintos na janela `since 2024`. É um número diferente; não está no README.

## Porque é que alguns anos têm `—` em Avg score

Os anos sem nenhuma CVE com pontuação (2000, nos dados atuais) apresentam a célula `Avg score` com um travessão (`—`) em vez de `0.0` ou `NaN`. O TSV contém o mesmo travessão. A linha Total calcula `avg = sum(scored_count × year_avg) / sum(scored_count)` — uma média ponderada dos anos —, pelo que continua a fazer sentido quando alguns anos não contribuem com nenhuma pontuação.

## A que ritmo está realmente a crescer o catálogo?

![CVE records per year, 1999 → 2026](./assets/cve-growth.svg)

Anos recentes:

- 2018: 16 188 CVE
- 2020: 19 392
- 2022: 26 445
- 2024: 38 451
- 2026 YTD (13 de setembro): 56 168 — a caminho de ~75 000 no final do ano

O intervalo de duplicação está a encurtar: de 2018 → 2023 (5 anos) quase duplicou (16 mil → 30 mil), de 2023 → 2026 (3 anos) está a caminho de 2,5×. De 2024 → 2026, está a duplicar em apenas dois anos. O crescimento está a acelerar, não está estável.

Se a sua análise de segurança for anual, tem um atraso de 6 a 12 meses em relação às divulgações do ano mais recente. A atualização de 4 em 4 horas na CI deste repositório é uma resposta; a subscrição por fonte (RSS da NVD, avisos dos fornecedores) é outra.

## Porque é que o intervalo de identificadores CVE é maior do que o número de linhas

Em cada ano, o TSV anual contém menos linhas do que o valor máximo da sequência NNNN faria supor. Amostra (calculada a partir de `data/cve-YYYY.tsv`):

| Ano | Linhas | NNNN máx. | Lacuna | Lacuna % |
|---|---|---|---|---|
| 2014 | 8426 | 125 128 | 116 702 | 93% |
| 2015 | 8110 | 1 142 857 | 1 134 747 | 99% |
| 2018 | 16 187 | 1 999 047 | 1 982 860 | 99% |
| 2024 | 38 450 | 58 382 | 19 932 | 34% |
| 2026 YTD | 56 167 | 90 679 | 34 512 | 38% |

As lacunas de 98-99% em 2014-2019 não são erros. Nessa época, a MITRE atribuía **grandes blocos de identificadores reservados** às principais CNA — a Microsoft, a Apple, a Adobe, a Google e a Oracle receberam, cada uma, intervalos inteiros de 10 000 identificadores e preencheram apenas uma fração. Eis o aspeto concreto de 2014 (verificado na árvore JSON de origem `cvelistV5`):

| Intervalo NNNN de 2014 | Linhas | Titular provável |
|---|---|---|
| 1 – 9999 | 8162 | geral / CNA pequenas |
| 10 000 – 19 999 | 102 | Microsoft (reservado) |
| 20 000 – 99 999 | 0 | (nenhuma CNA preencheu este intervalo) |
| 100 000 – 109 999 | 39 | Microsoft (gama média) |
| 120 000 – 125 127 | 123 | Apple (bloco do final de 2014) |

Assim, a lacuna de 93% em 2014 corresponde a dois grandes blocos reservados para a Microsoft (100 mil) e a Apple (120 mil), cada um preenchido em apenas 1-2%. A lacuna de 99% em 2015 segue o mesmo padrão. Quando o sistema baseado em CNA amadureceu, por volta de 2020, a lacuna estabilizou nos 38-53%, que é a combinação, em regime estacionário, de:

- **Blocos reservados** que as CNA detêm, mas ainda não atribuíram.
- Registos **REJECT** — a MITRE marca uma CVE como retirada; eliminamos a linha na reconstrução seguinte, mas o número do identificador nunca é reutilizado.
- **Fusões de duplicados** — vários ficheiros JSON que descrevem a mesma CVE são reduzidos a uma única linha através da chave `cve_id` do `tsv.py`.

É por isso que a [issue #3](https://github.com/x-cmd/cve/issues/3) é importante: uma ordenação lexicográfica antiga colocaria `CVE-2026-99999` **antes** de `CVE-2026-10000` (porque `'9' > '1'` na comparação de cadeias de carateres), escondendo o verdadeiro identificador mais alto debaixo de uma montanha de posições reservadas, mas vazias. Ordenar pelo inteiro NNNN torna a lacuna visível e permite navegar no ficheiro.

## O que significa "com pontuação"

Uma CVE está "com pontuação" quando a CNA publicou pelo menos um vetor CVSS — v2.0, v3.0, v3.1 ou v4.0. As CVE mais antigas (1999-2016) e as CNA mais pequenas tendem a deixar o campo vazio; as CVE modernas têm quase sempre pontuação (98%+ a partir de 2024).

O pipeline guarda a pontuação **mais alta** das quatro versões, pela ordem de prioridade v4 → v3.1 → v3.0 → v2. A coluna `score` em `cve-YYYY.tsv` contém esse único número; o JSON de origem em bruto (acessível através de `x cve detail CVE-YYYY-NNNN`) inclui o vetor completo.

## Como é construído o ficheiro

O `.x-cmd/report.py` percorre todos os `data/cve-YYYY.tsv`, conta as linhas e as linhas com pontuação, soma as pontuações por ano e escreve depois o `cve.report.tsv` (5 colunas, legível por máquina) e o `cve.report.md` (tabela Markdown para o README).

## O que ler a seguir

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — pipeline + scripts
- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — as outras duas tabelas
- [`5-using-the-data.md`](./5-using-the-data.md) — consulte você mesmo o TSV anual
