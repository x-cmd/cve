---
x-title: "Cómo se calculan las tablas de principales CWE"
x-desc: "Cómo se cruzan las filas de CVE con los identificadores CWE, cómo se ordenan por número y por CVSS medio, y por qué existe la ventana «desde 2024»."
x-sidebar: "Los principales CWE, explicados"
x-keywords: "cruce por CWE, CVSS medio, desde 2024, MIN_CVE_FOR_SCORE_RANK, top 100 CWE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Cómo se calculan las tablas de principales CWE"
      inLanguage: 'es'
      about: "Clasificación de CWE"
---

# Cómo se calculan las tablas Top CWE

Las dos tablas de CWE de [`README.md`](../../README.md) salen del mismo join, ordenado de dos formas distintas. Esta página explica qué hace el join, qué significan los dos ejes de clasificación y por qué las cifras cambian con el tiempo.

## El join: cada CVE × cada CWE que referencia

Cada fila de CVE en `data/cve-YYYY.tsv` tiene una columna `cwe` que contiene uno o más identificadores CWE (sin el prefijo, unidos con `;`):

```text
CVE-2024-12345  cwe="79;352"     # XSS + CSRF
CVE-2024-67890  cwe="89"          # SQL Injection
CVE-2024-99999  cwe=""            # no weakness category assigned
```

Para la clasificación, hacemos un **explode** de las filas con varios CWE en un registro por cada par (CVE, CWE). Un CVE con `cwe="79;352"` suma +1 tanto a CWE-79 como a CWE-352. Un CVE con `cwe` vacío no suma a ninguno.

## Clasificación por número de CVE

`report/cwe.top100.by-cve-count.report.tsv` ordena todos los CWE de forma descendente según ese recuento tras el explode. Desempate estable: por puntuación CVSS media descendente y, después, por identificador CWE ascendente.

**Por qué existe «since 2024»:** sin una ventana temporal, la vista de todos los años está dominada por los CVE de 2008-2018: aparece hasta la última inyección SQL de la era PHP de 2010, y las clases modernas (inyección de prompts en LLM, autorización de agentes, cadena de suministro de MCP) nunca llegan a lo alto de la lista. La vista `since 2024` descarta todo lo anterior a 2024 para que la clasificación refleje **en qué se están equivocando los ingenieros ahora mismo**; consulta la constante SINCE_YEAR en [`.x-cmd/cwe_report.py`](https://github.com/x-cmd/cve/blob/main/.x-cmd/cwe_report.py).

## Clasificación por CVSS medio

`report/cwe.top100.by-cve-score.report.tsv` ordena los CWE por la **puntuación base CVSS media** de sus CVE asociados (con al menos 10 muestras por CWE; consulta `MIN_CVE_FOR_SCORE_RANK`).

**Por qué la media y no la mediana:** las puntuaciones CVSS se agrupan en torno a valores discretos (4.0, 7.5, 9.8, etc.), y con la mediana todos los CWE quedarían empatados en 7.5. La media refleja si una clase puntúa *sistemáticamente* más alto que otra.

**Por qué el mínimo de «al menos 10 muestras»:** de lo contrario, un único CVE-2020-1234 clasificado como `Embedded Malicious Code` (CWE-506) con una puntuación de 9.8 dominaría la clasificación, cuando se trata de un incidente aislado y no de una tendencia de la clase. El umbral de 10 muestras elimina esos valores atípicos.

## Qué no entra en la clasificación

- **Vistas y categorías de CWE** (CWE-699 «Software Development», CWE-1000 «Research Concepts»). `cwe_report.py` solo clasifica CWE individuales; las categorías agregadas no se muestran aquí. Si las necesitas, descarga directamente el catálogo de MITRE ([cwe.mitre.org/data/csv/2000.csv.zip](https://cwe.mitre.org/data/csv/2000.csv.zip)).
- **CVE sin CWE.** Alrededor del 15-20 % de los CVE recientes tienen un `problemTypes[]` vacío en el JSON upstream. Aparecen en las estadísticas anuales, pero en ninguna clasificación de CWE.
- **CVE retirados o rechazados.** Cuando MITRE marca un registro como `REJECT`, nuestro pipeline lo descarta en la siguiente reconstrucción de `tsv.py`: esas filas simplemente desaparecen del catálogo.

## Por qué las cifras cambian de una ejecución a otra

Hay dos motivos por los que la tabla cambia cada 4 horas:

1. **Llegan nuevos CVE.** En 2026, MITRE publica unos 50-200 CVE al día; cada uno puede referenciar identificadores CWE nuevos o reforzar los existentes.
2. **Las CNA reclasifican.** Una CNA puede publicar una actualización del `problemTypes[]` de un CVE; por ejemplo, añadir CWE-862 a un CVE que originalmente solo tenía CWE-79. Nuestra reconstrucción lo recoge en la siguiente ejecución, y el número de filas y la clasificación cambian en consecuencia.

Los TSV preagregados se confirman en git en cada ejecución de CI, así que puedes usar `git log -- report/cwe.top100.by-cve-count.since-2024.report.tsv` para ver la evolución histórica de la clasificación.

## Cómo se genera el archivo

`.x-cmd/cwe_report.py` hace el join y la clasificación, y genera los dos TSV (todos los años y desde 2024) y dos archivos markdown (en inglés y en chino). La versión en chino solo se genera cuando `data/cwe.zh.tsv` tiene al menos una fila; consulta [`1-how-data-is-built.md`](./1-how-data-is-built.md) para saber cómo se rellena ese archivo.

## Qué leer a continuación

- [`1-how-data-is-built.md`](./1-how-data-is-built.md): pipeline y scripts
- [`2-latest-cves-explained.md`](./2-latest-cves-explained.md): significado de las columnas
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md): la tercera tabla del README
- [`5-using-the-data.md`](./5-using-the-data.md): descarga los TSV de clasificación y analízalos por tu cuenta
