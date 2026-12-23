---
x-title: "Cómo se construyen los datos"
x-desc: "Cómo CVEProject/cvelistV5 se convierte en los TSV por año de este repo, cada 4 horas."
x-sidebar: "Cómo se construyen los datos"
x-keywords: "cvelistV5, tsv.py, cwe.py, cwe_zh.py, release.yml, pipeline de CI, xz"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Cómo se construyen los datos"
      inLanguage: 'es'
      about: "pipeline de x-cmd/cve"
---

# Cómo se construyen los datos

Cada 4 horas, una ejecución de CI en GitHub Actions clona [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5), recorre todos los registros JSON de CVE y genera un TSV de 9 columnas indexado por año. El catálogo CWE de MITRE se obtiene del mismo modo. Todo el pipeline consiste en seis scripts de Python y un único archivo de workflow, todos sin dependencias.

## Visión general del pipeline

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

## Los scripts (todos en Python 3.8+ con stdlib)

| Script | Lee | Escribe | Qué hace |
|---|---|---|---|
| `.x-cmd/tsv.py` | JSON de cvelistV5 | `data/cve-YYYY.tsv` | una fila por CVE, 9 columnas, orden numérico descendente por NNNN |
| `.x-cmd/cwe.py` | 2000.csv de MITRE | `data/cwe.tsv` + `data/cwe.slim.tsv` | catálogo completo de 21 columnas + tabla de 2 columnas id→nombre |
| `.x-cmd/cwe_zh.py` | HTML por id de cwe.org.cn | `data/cwe.zh.tsv` | el espejo oficial en chino de MITRE, ~91% de cobertura |
| `.x-cmd/cwe_report.py` | `data/cve-*.tsv` + `data/cwe.{slim,zh}.tsv` | `report/cwe.report.{tsv,md,zh.md}` | Top-N de CWE por número / por puntuación |
| `.x-cmd/latest.py` | `data/cve-*.tsv` (solo la cabecera) | `report/cve.latest-N.report.{tsv,md}` | los N CVE más recientes para la tabla de portada |
| `.x-cmd/report.py` | `data/cve-*.tsv` | `report/cve.report.{tsv,md}` | volumen de CVE por año + CVSS medio / máximo |

`_cve_index.py` es el parser compartido (json → fila de 9 celdas) junto con las utilidades de E/S que usan todos los anteriores.

## Programación

`.github/workflows/release.yml` se ejecuta cada 4 horas en `37 */4 * * *` UTC y, además, con cada push a `main`. Una ejecución típica:

1. **Clona** [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5) en modo shallow.
2. **tsv.py --rebuild** — recorre todos los JSON de CVE y escribe `data/cve-YYYY.tsv`.
3. **cwe.py** — descarga el catálogo CWE de MITRE → `data/cwe.{tsv,slim.tsv}`.
4. **cwe_zh.py** — descarga los nombres en chino de cwe.org.cn → `data/cwe.zh.tsv`.
5. **cwe_report.py** — rankings Top-N de CWE → `report/cwe.report.*`.
6. **latest.py** — los 10 CVE más recientes → `report/cve.latest-10.report.*`.
7. **report.py** — estadísticas por año → `report/cve.report.*`.
8. **Ensamblado inline** — inserta los informes en markdown en `README.md` y `README.cn.md` (marcadores BEGIN/END, idempotente).
9. **Hace commit** de los nuevos `data/`, `report/` y archivos README en `main`.
10. Aplica **xz -9** a cada TSV anual modificado y vuelve a empaquetar `cve-all.tar.xz`.
11. **Sube** a la release [`data`](https://github.com/x-cmd/cve/releases/tag/data) de GitHub únicamente los assets modificados (`cmp` byte a byte contra el tarball de la release anterior).

En un día sin novedades (ningún cambio upstream) se omiten por completo los pasos 9-11; los sha256 que tengan en caché los consumidores siguen siendo válidos.

## Dónde acaba cada cosa

- **`data/cve-*.tsv`** **no** está en git. Se reconstruye en cada ejecución de CI y solo se distribuye como asset `cve-YYYY.tsv.xz` de la release.
- **`report/*.{tsv,md}`** SÍ está en git. Los rankings preagregados y los markdown de portada son la fuente de verdad de las tablas del README.
- **`data/cwe.{tsv,slim.tsv,zh.tsv}`** SÍ está en git. Cambian muy poco (como mucho una vez por trimestre), así que incluirlos en los commits sale barato.

## Las 9 columnas (TL;DR — la referencia completa, más adelante)

`cve`, `year`, `no`, `vp`, `ghsa`, `score`, `patched`, `cwe`, `desc`. Consulta [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) para ver el significado de cada campo.

## Qué leer a continuación

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — cómo se calculan las tablas Top 10 de CWE
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — YTD, con y sin puntuación, totales
- [`5-using-the-data.md`](./5-using-the-data.md) — recetas concretas con curl / `x cve` / Python
