---
x-title: "Cómo leer la tabla de crecimiento anual de CVE"
x-desc: "Cómo leer la tabla de volumen de CVE y estadísticas CVSS por año: acumulado anual, con y sin puntuación, y qué significan los totales."
x-sidebar: "Las estadísticas anuales, explicadas"
x-keywords: "estadísticas de CVE por año, datos acumulados a fecha, con y sin puntuación, cve.report.tsv, total"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Cómo leer la tabla de crecimiento anual de CVE"
      inLanguage: 'es'
      about: "cve.report.tsv"
---

# Cómo leer la tabla de crecimiento anual de CVE

La tercera tabla de [`README.md`](../../README.md) («How fast is CVE growing?») sale de `report/cve.report.{tsv,md}`. Muestra el volumen de CVE, el número de CVE puntuados y el CVSS medio y máximo de cada año desde 1999.

## Las columnas

| Campo | Qué es | Cómo usarlo |
|---|---|---|
| `Year` | El año con 4 dígitos, o `**Total**` | Las filas de un solo año se pueden ordenar; la fila Total es la suma de todos los años |
| `CVEs` | Número de filas CVE del año | El recuento real de vulnerabilidades nuevas publicadas ese año natural |
| `Scored` | De esas, cuántas tienen una puntuación CVSS no vacía | Puntuados / total = «% puntuado». Una puntuación en blanco significa que no se ha publicado CVSS, no que la gravedad sea baja |
| `Avg score` | CVSS medio de los puntuados | Un resumen en una sola cifra; engañoso con muestras pequeñas, útil para ver tendencias |
| `Max score` | CVSS más alto visto en el año | El indicador de «qué es lo peor que ha dado este año» |

La fila del año en curso lleva la anotación `YTD` (p. ej., `2026 (YTD as of 2026-09-12)`) porque el año aún no ha terminado: el recuento de `CVEs` es parcial, no definitivo. Tiene la misma forma que la cifra de fin de año, solo que más pequeña.

## La fila de totales

`Total` es la **suma de todos los años**, no el número de identificadores CVE únicos. Como el catálogo conserva los registros históricos (no eliminamos con carácter retroactivo los CVE retirados), el total es monótono no decreciente: solo crece o se mantiene igual a medida que se añaden años.

Existen dos totales relacionados, en archivos distintos:

- El `Total` de `report/cve.report.tsv`: la suma de `CVEs` de todos los años (tamaño bruto del catálogo). A 2026-09-12 ronda los 370.000.
- El `sum(r[2] for r in rows_since)` del ranking de CWE en `cwe_report.py`: los pares `(CVE, CWE)` distintos en la ventana `since 2024`. Es otra cifra; no aparece en el README.

## Por qué en algunos años Avg score es `—`

Los años sin ningún CVE puntuado (2000 en los datos actuales) muestran la celda `Avg score` como una raya (`—`) en lugar de `0.0` o `NaN`. El TSV lleva la misma raya. La fila Total calcula `avg = sum(scored_count × year_avg) / sum(scored_count)`, una media ponderada entre años, así que sigue dando un resultado razonable aunque algunos años no aporten ninguna puntuación.

## ¿A qué ritmo crece realmente el catálogo?

![CVE records per year, 1999 → 2026](./assets/cve-growth.svg)

Años recientes:

- 2018: 16.188 CVE
- 2020: 19.392
- 2022: 26.445
- 2024: 38.451
- 2026 YTD (13 de septiembre): 56.168; va camino de ~75.000 a final de año

El tiempo de duplicación se está acortando: de 2018 → 2023 (5 años) casi se duplicó (16k → 30k), y de 2023 → 2026 (3 años) va camino de multiplicarse por 2,5. De 2024 → 2026 se está duplicando en solo dos años. El crecimiento se acelera, no es estable.

Si escaneas tu seguridad una vez al año, llevas 6-12 meses de retraso respecto a las divulgaciones del último año. La actualización cada 4 horas del CI de este repositorio es una respuesta; la suscripción por fuente (RSS de NVD, avisos de los fabricantes) es otra.

## Por qué el rango de identificadores CVE es mayor que el número de filas

En cada año, el TSV anual contiene menos filas de lo que sugeriría el valor máximo de la secuencia NNNN. Muestra (calculada a partir de `data/cve-YYYY.tsv`):

| Año | Filas | NNNN máx. | Hueco | Hueco % |
|---|---|---|---|---|
| 2014 | 8426 | 125.128 | 116.702 | 93 % |
| 2015 | 8110 | 1.142.857 | 1.134.747 | 99 % |
| 2018 | 16.187 | 1.999.047 | 1.982.860 | 99 % |
| 2024 | 38.450 | 58.382 | 19.932 | 34 % |
| 2026 YTD | 56.167 | 90.679 | 34.512 | 38 % |

Los huecos del 98-99 % de 2014-2019 no son errores. En aquella época MITRE asignaba **grandes bloques de identificadores reservados** a las principales CNA: Microsoft, Apple, Adobe, Google y Oracle recibieron cada una rangos enteros de 10000 identificadores y solo llenaron una fracción. La forma concreta de 2014 (verificada contra el árbol JSON `cvelistV5` de origen):

| Rango NNNN de 2014 | Filas | Propietario probable |
|---|---|---|
| 1 – 9999 | 8162 | CNA generales / pequeñas |
| 10.000 – 19.999 | 102 | Microsoft (reservado) |
| 20.000 – 99.999 | 0 | (ninguna CNA llenó este rango) |
| 100.000 – 109.999 | 39 | Microsoft (rango intermedio) |
| 120.000 – 125.127 | 123 | Apple (bloque de finales de 2014) |

Es decir, el hueco del 93 % de 2014 se debe a dos grandes bloques reservados para Microsoft (100k) y Apple (120k), de los que cada una llenó un 1-2 %. El hueco del 99 % de 2015 sigue el mismo patrón. Cuando el sistema basado en CNA maduró, hacia 2020, el hueco se estabilizó en un 38-53 %, que es la combinación en régimen estacionario de:

- **Bloques reservados** que las CNA tienen pero aún no han asignado.
- Registros **REJECT**: MITRE marca un CVE como retirado; eliminamos la fila en la siguiente reconstrucción, pero el número de identificador nunca se reutiliza.
- **Fusiones de duplicados**: varios archivos JSON que describen el mismo CVE se deduplican en una sola fila mediante la clave `cve_id` de `tsv.py`.

Por eso importa el [issue #3](https://github.com/x-cmd/cve/issues/3): la antigua ordenación lexicográfica colocaba `CVE-2026-99999` **antes** que `CVE-2026-10000` (porque `'9' > '1'` al comparar cadenas), y ocultaba el verdadero identificador más alto bajo una montaña de huecos reservados pero vacíos. Ordenar por el entero NNNN hace visible el hueco y permite navegar por el archivo.

## Qué significa «puntuado»

Un CVE está «puntuado» cuando la CNA ha publicado al menos un vector CVSS: v2.0, v3.0, v3.1 o v4.0. Los CVE antiguos (1999-2016) y las CNA pequeñas suelen dejar el campo vacío; los CVE modernos casi siempre están puntuados (98 %+ desde 2024).

El pipeline almacena la puntuación **más alta** de las cuatro versiones, con el orden de prioridad v4 → v3.1 → v3.0 → v2. La columna `score` de `cve-YYYY.tsv` es esa única cifra; el JSON original en bruto (accesible con `x cve detail CVE-YYYY-NNNN`) incluye el vector completo.

## Cómo se construye el archivo

`.x-cmd/report.py` recorre todos los `data/cve-YYYY.tsv`, cuenta las filas y las filas puntuadas, suma las puntuaciones de cada año y después escribe tanto `cve.report.tsv` (5 columnas, legible por máquina) como `cve.report.md` (tabla Markdown para el README).

## Qué leer a continuación

- [`1-how-data-is-built.md`](./1-how-data-is-built.md): pipeline y scripts
- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md): las otras dos tablas
- [`5-using-the-data.md`](./5-using-the-data.md): consulta tú mismo el TSV anual
