---
x-title: "Cómo leer la tabla de los últimos CVE"
x-desc: "Cómo leer la tabla de los «10 CVE más recientes» que encabeza el README: qué significa cada columna, nociones básicas de CVSS y qué quiere decir realmente «parcheado»."
x-sidebar: "Los últimos CVE, explicados"
x-keywords: "últimos CVE, cve.latest-10.report.md, puntuación base CVSS, señal patched, enlace a NVD"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Cómo leer la tabla de los últimos CVE"
      inLanguage: 'es'
      about: "cve.latest-10.report.md"
---

# Cómo leer la tabla de los CVE más recientes

La tabla que encabeza la página, generada por `.x-cmd/latest.py` a partir de las primeras filas de cada TSV anual, muestra los 10 CVE más nuevos del índice. Se regenera en cada ejecución de CI, así que un CVE recién publicado aparece en las 4 horas siguientes a que MITRE lo registre.

## Las columnas

Cada fila tiene 5 campos visibles. Dos de ellos son punteros (`CVE` → detalle en NVD, `CWE` → definición de MITRE), dos son señales (`Score`, `Description`) y uno es el producto (`Product`).

| Campo | Qué es | Cómo usarlo |
|---|---|---|
| `CVE` | Identificador CVE completo, como `CVE-2026-90616` | Haz clic para ver la página de detalle en NVD (versiones afectadas, referencias, cronología) |
| `Score` | Puntuación base CVSS más alta, con un decimal | La gravedad publicada; 9+ es crítica, 7-8.9 alta, 4-6.9 media |
| `Product` | `<vendor>/<product>`, unidos con `;` si hay varios | Dónde está el fallo: es probable que tu stack de IA dependa de alguno de estos |
| `CWE` | Solo el primer identificador CWE (con `+N` si hay más) | El *tipo* de fallo (XSS, path traversal, inyección en eval, ...) |
| `Description` | Primera frase de la descripción original en inglés, ≤ 80 caracteres | El «qué»; para el resto, sigue el enlace del CVE |

## CVSS en un minuto

CVSS (Common Vulnerability Scoring System) es una puntuación de gravedad de 0 a 10 que publica la CNA (CVE Numbering Authority, normalmente el fabricante o un coordinador como MITRE).

**Sí, hay cuatro versiones de CVSS en uso**, todas mantenidas por [FIRST.org](https://www.first.org/cvss/) (el Forum of Incident Response and Security Teams, el organismo de estandarización detrás de CVSS). Las CNA eligen qué versión publicar en cada registro; el resto del ecosistema se limita a consumir lo que haya elegido la CNA:

- **CVSS v4.0**: la especificación actual (2023+). Los registros nuevos a partir de 2024 suelen usar v4.
- **CVSS v3.1**: el estándar de facto actual, usado por la mayoría de las grandes CNA desde 2019. La inmensa mayoría de los registros de 2019–2024.
- **CVSS v3.0**: variante anterior de v3; sustituida por v3.1, pero todavía presente en algunos registros.
- **CVSS v2.0**: versión heredada; aparece en la mayoría de los registros anteriores a 2017.

**Por qué conviven varias versiones:** FIRST trata cada versión de CVSS como un estándar estable y mantenido de forma independiente; las versiones antiguas no se retiran cuando sale una nueva, porque las herramientas, los escáneres y los registros históricos dependen de un parseo estable. Las CNA eligen la versión que encaja con sus herramientas y su proceso de puntuación. El ecosistema tiene que manejarlas todas.

**En este repositorio:** `data/cve-YYYY.tsv` guarda una sola puntuación, la más alta entre v4 → v3.1 → v3.0 → v2 (en ese orden de prioridad). Una puntuación en blanco significa que la CNA nunca publicó ninguna, no que la «gravedad sea baja». Para las matemáticas subyacentes, consulta la [especificación de CVSS v4.0](https://www.first.org/cvss/v4.0/specification-document). Para una consulta rápida, la [calculadora CVSS de NVD](https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator) es la herramienta interactiva más sencilla.

## «Hay parche disponible» es una señal débil

La séptima columna del TSV subyacente (`patched`, que no aparece en la tabla de la portada) vale `1` si `containers.cna.solutions[]` de MITRE no está vacío. Dos advertencias:

- **Que no haya ninguna entrada en `solutions[]` no significa que no haya parche.** Muchas CNA (sobre todo proyectos pequeños de código abierto) publican una corrección sin rellenar el campo estructurado. El mantenedor lo ha corregido en `HEAD`, pero MITRE no tiene ninguna señal legible por máquina.
- **`patched: 1` no significa que esté en la versión que tienes instalada.** Significa que *existe una corrección upstream*. Que la versión de la dependencia que tienes fijada la incorpore es otra cuestión: eso es terreno de `dependabot` / Renovate / `npm audit fix`.

## Qué significa realmente «más nuevos»

La tabla se ordena por **identificador CVE**, no por `Date` ni por `Modified`. El segmento secuencial del identificador se ordena numéricamente, de modo que `CVE-2026-90616` va antes que `CVE-2026-90615`, pero `CVE-2026-10000` (cuando aparezca) no quedará relegado detrás de `CVE-2026-99999` (aún no se ha asignado por encima del rango natural de 4 dígitos).

El salto a secuencias de 5 dígitos se produjo a mediados de 2025; consulta la [incidencia #3](https://github.com/x-cmd/cve/issues/3) sobre el fallo que durante un breve periodo hizo que solo apareciera `CVE-YYYY-9999`.

## Cómo se construye la tabla

`report/cve.latest-10.report.{tsv,md}` lo genera `.x-cmd/latest.py`. Lee únicamente las primeras filas de cada TSV anual (que ya vienen en orden NNNN descendente dentro del año), toma filas hasta reunir N y emite una tabla en Markdown con enlaces a NVD y a las definiciones CWE de MITRE. Los marcadores BEGIN/END del README envuelven el cuerpo de este archivo.

## Ver la tabla en vivo

El top 10 actual está al principio de [`README.md`](../../README.md) y se regenera cada 4 horas.

## Qué leer a continuación

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md): qué codifica realmente la columna CWE
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md): la tabla «How fast is CVE growing?»
- [`5-using-the-data.md`](./5-using-the-data.md): extraer un identificador CVE concreto o filtrar por CWE
