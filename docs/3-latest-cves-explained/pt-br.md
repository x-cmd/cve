---
x-title: "Como ler a tabela de CVEs mais recentes"
x-desc: "Como ler a tabela \"newest 10 CVEs\" no topo do README — significado das colunas, noções básicas de CVSS e o que \"patched\" quer dizer de verdade."
x-sidebar: "CVEs mais recentes explicados"
x-keywords: "CVEs mais recentes, cve.latest-10.report.md, pontuação base CVSS, indicador de correção, link do NVD"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Como ler a tabela de CVEs mais recentes"
      inLanguage: 'pt-BR'
      about: "cve.latest-10.report.md"
---

# Como ler a tabela de CVEs mais recentes

A tabela no topo da página, gerada por `.x-cmd/latest.py` a partir do início de cada TSV anual, mostra os 10 CVEs mais novos do índice. Ela é regenerada a cada execução do CI, então um CVE recém-publicado aparece em até 4 horas depois de registrado pela MITRE.

## As colunas

Cada linha tem 5 campos visíveis. Dois deles são ponteiros (`CVE` → detalhe no NVD, `CWE` → definição da MITRE), dois são sinais (`Score`, `Description`) e um é o produto (`Product`).

| Campo | O que é | Como usar |
|---|---|---|
| `CVE` | ID completo do CVE, como `CVE-2026-90616` | Clique para abrir a página completa no NVD (versões afetadas, referências, linha do tempo) |
| `Score` | Maior pontuação base do CVSS, com uma casa decimal | A classificação de severidade publicada; 9+ é crítica, 7-8.9 alta, 4-6.9 média |
| `Product` | `<vendor>/<product>`, unidos por `;` se houver vários | Onde o bug está: sua stack de IA provavelmente depende de um destes |
| `CWE` | Apenas o primeiro ID de CWE (com `+N` se houver mais) | O *tipo* de bug (XSS, path traversal, injeção de eval, ...) |
| `Description` | Primeira frase da descrição original em inglês, ≤ 80 caracteres | O "quê"; para o resto, siga o link do CVE |

## CVSS em um minuto

O CVSS (Common Vulnerability Scoring System) é uma pontuação de severidade de 0 a 10 publicada pela CNA (CVE Numbering Authority, normalmente o fornecedor ou um coordenador como a MITRE).

**Sim, há quatro versões do CVSS em uso ativo**, todas mantidas pela [FIRST.org](https://www.first.org/cvss/) (o Forum of Incident Response and Security Teams, a entidade de padronização por trás do CVSS). As CNAs escolhem qual versão publicar em cada registro; o resto do ecossistema apenas consome o que a CNA escolheu:

- **CVSS v4.0**: especificação atual (2023+). Registros novos de 2024+ normalmente usam v4.
- **CVSS v3.1**: o padrão de facto atual, usado pela maioria das grandes CNAs desde 2019. É a grande maioria dos registros de 2019–2024.
- **CVSS v3.0**: variante mais antiga da v3; substituída pela v3.1, mas ainda presente em alguns registros.
- **CVSS v2.0**: legada; aparece na maioria dos registros anteriores a 2017.

**Por que várias versões coexistem:** a FIRST trata cada versão do CVSS como um padrão estável e mantido de forma independente. Versões antigas não são aposentadas quando uma nova é lançada, porque ferramentas, scanners e registros históricos dependem de um parsing estável. As CNAs escolhem a versão que se encaixa em suas ferramentas e processos de pontuação. O ecossistema precisa lidar com todas elas.

**Neste repositório:** `data/cve-YYYY.tsv` armazena uma única pontuação, a mais alta entre v4 → v3.1 → v3.0 → v2 (nessa ordem de prioridade). Uma pontuação em branco significa que a CNA nunca publicou uma, e não "baixa severidade". Para a matemática por trás, veja a [especificação do CVSS v4.0](https://www.first.org/cvss/v4.0/specification-document). Para uma consulta rápida, a [calculadora de CVSS do NVD](https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator) é a ferramenta interativa mais fácil.

## "Patch disponível" é um sinal fraco

A 7ª coluna do TSV de origem (`patched`, não exibida na tabela da página inicial) é `1` se o `containers.cna.solutions[]` da MITRE não estiver vazio. Duas ressalvas:

- **Não ter entrada em `solutions[]` não significa que não há correção.** Muitas CNAs (especialmente projetos open source menores) publicam uma correção sem preencher o campo estruturado. O mantenedor corrigiu no `HEAD`, mas a MITRE não tem nenhum sinal legível por máquina.
- **`patched: 1` não significa que a correção está na versão que você tem instalada.** Significa que *existe uma correção upstream*. Se a versão fixada da sua dependência incorpora a correção é outra questão: aí é território de `dependabot` / Renovate / `npm audit fix`.

## O que "mais novo" realmente significa

A tabela é ordenada pelo **ID do CVE**, não por `Date` nem por `Modified`. O segmento sequencial do ID é ordenado numericamente: assim, `CVE-2026-90616` vem antes de `CVE-2026-90615`, mas `CVE-2026-10000` (quando aparecer) não será jogado para depois de `CVE-2026-99999` (ele ainda não foi atribuído acima da faixa natural de 4 dígitos).

O salto para sequências de 5 dígitos aconteceu em meados de 2025. Veja a [issue #3](https://github.com/x-cmd/cve/issues/3) sobre o bug que por um breve período exibiu apenas `CVE-YYYY-9999`.

## Como a tabela é montada

`report/cve.latest-10.report.{tsv,md}` é produzido por `.x-cmd/latest.py`. Ele lê apenas o início de cada TSV anual (já em ordem decrescente de NNNN dentro do ano), pega linhas até chegar a N e gera uma tabela em markdown com links para o NVD e para os CWEs da MITRE. Os marcadores BEGIN/END do README envolvem o corpo deste arquivo.

## Veja a tabela ao vivo

O top 10 atual fica no topo do [`README.md`](../../README.md) e é regenerado a cada 4 horas.

## O que ler em seguida

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md): o que a coluna CWE de fato codifica
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md): a tabela "Com que velocidade os CVEs estão crescendo?"
- [`5-using-the-data.md`](./5-using-the-data.md): busque um ID de CVE específico ou filtre por CWE
