---
x-title: "Wie die Daten entstehen"
x-desc: "Wie aus CVEProject/cvelistV5 alle 4 Stunden die nach Jahren aufgeteilten TSVs in diesem Repo werden."
x-sidebar: "Wie die Daten entstehen"
x-keywords: "cvelistV5, tsv.py, cwe.py, cwe_zh.py, release.yml, CI-Pipeline, xz"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Wie die Daten entstehen"
      inLanguage: 'de'
      about: "x-cmd/cve-Pipeline"
---

# Wie die Daten aufgebaut werden

Alle 4 Stunden klont ein CI-Lauf auf GitHub Actions [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5), durchläuft jeden CVE-JSON-Datensatz und erzeugt eine nach Jahren indizierte TSV mit 9 Spalten. Der CWE-Katalog von MITRE wird auf dieselbe Weise abgerufen. Die gesamte Pipeline besteht aus sechs Python-Skripten und einer Workflow-Datei, alle ohne Abhängigkeiten.

## Überblick über die Pipeline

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

## Die Skripte (alle nur mit der Standardbibliothek von Python 3.8+)

| Skript | Liest | Schreibt | Aufgabe |
|---|---|---|---|
| `.x-cmd/tsv.py` | cvelistV5 JSON | `data/cve-YYYY.tsv` | eine Zeile pro CVE, 9 Spalten, numerisch absteigend nach NNNN sortiert |
| `.x-cmd/cwe.py` | MITRE 2000.csv | `data/cwe.tsv` + `data/cwe.slim.tsv` | vollständiger Katalog mit 21 Spalten + Zuordnung id→Name mit 2 Spalten |
| `.x-cmd/cwe_zh.py` | cwe.org.cn HTML pro ID | `data/cwe.zh.tsv` | offizieller chinesischer Mirror von MITRE, ~91% Abdeckung |
| `.x-cmd/cwe_report.py` | `data/cve-*.tsv` + `data/cwe.{slim,zh}.tsv` | `report/cwe.report.{tsv,md,zh.md}` | Top-N CWE nach Anzahl / nach Score |
| `.x-cmd/latest.py` | `data/cve-*.tsv` (nur Kopf) | `report/cve.latest-N.report.{tsv,md}` | die neuesten N CVEs für die Tabelle auf der Startseite |
| `.x-cmd/report.py` | `data/cve-*.tsv` | `report/cve.report.{tsv,md}` | CVE-Volumen pro Jahr + durchschnittlicher / maximaler CVSS |

`_cve_index.py` enthält den gemeinsamen Parser (json → Zeile mit 9 Zellen) und die IO-Hilfsfunktionen, die alle oben genannten Skripte verwenden.

## Zeitplan

`.github/workflows/release.yml` läuft alle 4 Stunden nach dem Muster `37 */4 * * *` UTC sowie bei jedem Push auf `main`. Ein typischer Lauf:

1. **Klonen** von [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5) als Shallow Clone.
2. **tsv.py --rebuild** — jedes CVE-JSON durchlaufen, `data/cve-YYYY.tsv` schreiben.
3. **cwe.py** — CWE-Katalog von MITRE abrufen → `data/cwe.{tsv,slim.tsv}`.
4. **cwe_zh.py** — chinesische Namen von cwe.org.cn abrufen → `data/cwe.zh.tsv`.
5. **cwe_report.py** — Top-N-CWE-Ranglisten → `report/cwe.report.*`.
6. **latest.py** — die 10 neuesten CVEs → `report/cve.latest-10.report.*`.
7. **report.py** — Statistiken pro Jahr → `report/cve.report.*`.
8. **Inline-Stitching** — die Markdown-Reports in `README.md` und `README.cn.md` einfügen (BEGIN/END-Marker, idempotent).
9. **Commit** der neuen Dateien unter `data/`, `report/` und der README-Dateien zurück nach `main`.
10. **xz -9** auf jede geänderte Jahres-TSV anwenden und `cve-all.tar.xz` neu packen.
11. **Upload** in das GitHub-Release [`data`](https://github.com/x-cmd/cve/releases/tag/data) — nur geänderte Assets (byteweiser `cmp` gegen das Tarball des vorherigen Releases).

An einem Tag ohne Änderungen (keinerlei Bewegung upstream) entfallen die Schritte 9-11 vollständig; die von Konsumenten gecachten sha256-Werte bleiben gültig.

## Was wo landet

- **`data/cve-*.tsv`** liegt **nicht** in git. Die Dateien werden bei jedem CI-Lauf neu erzeugt und nur als Release-Asset `cve-YYYY.tsv.xz` ausgeliefert.
- **`report/*.{tsv,md}`** liegt IN git. Die voraggregierten Ranglisten und die Markdown-Dateien für die Startseite sind die maßgebliche Quelle für die README-Tabellen.
- **`data/cwe.{tsv,slim.tsv,zh.tsv}`** liegt IN git. Diese Dateien ändern sich selten (höchstens einmal pro Quartal), sie zu committen kostet also wenig.

## Die 9 Spalten (TL;DR — vollständige Referenz weiter hinten)

`cve`, `year`, `no`, `vp`, `ghsa`, `score`, `patched`, `cwe`, `desc`. Die Bedeutung der einzelnen Felder steht in [`2-latest-cves-explained.md`](./2-latest-cves-explained.md).

## Weiterlesen

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — wie die Top-10-CWE-Tabellen berechnet werden
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — YTD, mit und ohne Score, Gesamtsummen
- [`5-using-the-data.md`](./5-using-the-data.md) — konkrete Rezepte für curl / `x cve` / Python
