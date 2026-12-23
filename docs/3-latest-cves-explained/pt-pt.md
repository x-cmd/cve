---
x-title: "Ler a tabela dos CVEs mais recentes"
x-desc: "Como ler a tabela «newest 10 CVEs» no topo do README — significado das colunas, noções básicas de CVSS e o que «patched» realmente quer dizer."
x-sidebar: "Os CVEs mais recentes explicados"
x-keywords: "CVEs mais recentes, cve.latest-10.report.md, pontuação base CVSS, indicador patched, ligação NVD"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Ler a tabela dos CVEs mais recentes"
      inLanguage: 'pt-PT'
      about: "cve.latest-10.report.md"
---

# Ler a tabela das CVE mais recentes

A tabela no topo da página — gerada por `.x-cmd/latest.py` a partir do início de cada TSV anual — mostra as 10 CVE mais recentes do índice. É regenerada a cada execução da CI, pelo que uma CVE acabada de publicar aparece no prazo de 4 horas após o seu registo pela MITRE.

## As colunas

Cada linha tem 5 campos visíveis. Dois deles são apontadores (`CVE` → detalhe no NVD, `CWE` → definição da MITRE), dois são indicadores (`Score`, `Description`) e um é o produto (`Product`).

| Campo | O que é | Como usar |
|---|---|---|
| `CVE` | ID completo da CVE, como `CVE-2026-90616` | Clica para abrir a página de detalhes completa no NVD (versões afetadas, referências, cronologia) |
| `Score` | Pontuação base CVSS mais alta, com uma casa decimal | A classificação de gravidade publicada; 9+ é crítica, 7-8.9 alta, 4-6.9 média |
| `Product` | `<vendor>/<product>`, unidos por `;` se forem vários | Onde está a falha — é provável que a tua stack de IA dependa de um destes |
| `CWE` | Apenas o primeiro ID CWE (com `+N` se houver mais) | O *tipo* de falha (XSS, path traversal, injeção em eval, ...) |
| `Description` | Primeira frase da descrição original em inglês, ≤ 80 caracteres | O «quê» — para o resto, segue a ligação da CVE |

## O CVSS num minuto

O CVSS (Common Vulnerability Scoring System) é uma pontuação de gravidade de 0 a 10 publicada pela CNA (CVE Numbering Authority, normalmente o fornecedor ou um coordenador como a MITRE).

**Sim — há quatro versões do CVSS em uso ativo**, todas mantidas pela [FIRST.org](https://www.first.org/cvss/) (o Forum of Incident Response and Security Teams, o organismo de normalização por detrás do CVSS). As CNA escolhem a versão a publicar em cada registo; o resto do ecossistema limita-se a consumir o que a CNA escolheu:

- **CVSS v4.0** — especificação atual (2023+). Os novos registos a partir de 2024 usam tipicamente a v4.
- **CVSS v3.1** — a norma de facto atual, usada pela maioria das grandes CNA desde 2019. A grande maioria dos registos de 2019–2024.
- **CVSS v3.0** — variante mais antiga da v3; substituída pela v3.1, mas ainda presente em alguns registos.
- **CVSS v2.0** — legado; aparece na maioria dos registos anteriores a 2017.

**Porque coexistem várias versões:** a FIRST trata cada versão do CVSS como uma norma estável e mantida de forma independente — as versões antigas não são retiradas quando sai uma nova, porque as ferramentas, os scanners e os registos históricos dependem todos de uma interpretação estável. As CNA escolhem a versão que corresponde às suas ferramentas e ao seu processo de pontuação. O ecossistema tem de lidar com todas.

**Neste repositório:** `data/cve-YYYY.tsv` guarda uma única pontuação, a mais alta entre v4 → v3.1 → v3.0 → v2 (por essa ordem de prioridade). Uma pontuação em branco significa que a CNA nunca publicou nenhuma — não que a «gravidade é baixa». Para a matemática subjacente, consulta a [especificação CVSS v4.0](https://www.first.org/cvss/v4.0/specification-document). Para uma consulta rápida, a [calculadora CVSS do NVD](https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator) é a ferramenta interativa mais fácil.

## «Patch disponível» é um indicador fraco

A 7.ª coluna do TSV subjacente (`patched`, não apresentada na tabela da página inicial) é `1` se o campo `containers.cna.solutions[]` da MITRE não estiver vazio. Duas ressalvas:

- **A ausência de uma entrada em `solutions[]` não significa que não haja patch.** Muitas CNA (sobretudo projetos open source mais pequenos) publicam uma correção sem preencher o campo estruturado. O responsável pela manutenção corrigiu o problema em `HEAD`, mas a MITRE não tem nenhum sinal legível por máquina.
- **`patched: 1` não significa que a correção esteja na tua versão instalada.** Significa que *existe uma correção a montante*. Se a versão da dependência que fixaste a inclui é outra questão — isso já é território do `dependabot` / Renovate / `npm audit fix`.

## O que significa realmente «mais recentes»

A tabela está ordenada por **ID da CVE**, não por `Date` nem por `Modified`. O segmento sequencial do ID é ordenado numericamente — por isso `CVE-2026-90616` aparece antes de `CVE-2026-90615`, mas `CVE-2026-10000` (quando aparecer) não será colocada depois de `CVE-2026-99999` (ainda não há atribuições acima do intervalo natural de 4 dígitos).

O salto para sequências de 5 dígitos aconteceu em meados de 2025 — consulta a [issue #3](https://github.com/x-cmd/cve/issues/3) sobre o bug que, durante algum tempo, só fazia aparecer `CVE-YYYY-9999`.

## Como é construída a tabela

`report/cve.latest-10.report.{tsv,md}` é produzido por `.x-cmd/latest.py`. Lê apenas o início de cada TSV anual (já ordenado por NNNN decrescente dentro do ano), recolhe linhas até ter N e gera uma tabela markdown com ligações para o NVD e para as CWE da MITRE. Os marcadores BEGIN/END do README envolvem o corpo deste ficheiro.

## Ver a tabela em direto

O top 10 atual está no topo do [`README.md`](../../README.md) e é regenerado a cada 4 horas.

## O que ler a seguir

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — o que a coluna CWE codifica realmente
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — a tabela «A que ritmo crescem as CVE?»
- [`5-using-the-data.md`](./5-using-the-data.md) — obter um ID de CVE específico ou filtrar por CWE
