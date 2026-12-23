---
x-title: "Die Tabelle zum jährlichen CVE-Wachstum lesen"
x-desc: "So lesen Sie die Tabelle mit CVE-Volumen und CVSS-Statistik pro Jahr — YTD, bewertet vs. unbewertet, was die Summen bedeuten."
x-sidebar: "Jahresstatistik erklärt"
x-keywords: "CVE-Statistik pro Jahr, Stand YTD, bewertet vs. unbewertet, cve.report.tsv, Summe"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Die Tabelle zum jährlichen CVE-Wachstum lesen"
      inLanguage: 'de'
      about: "cve.report.tsv"
---

# Die jährliche CVE-Wachstumstabelle lesen

Die dritte Tabelle in [`README.md`](../../README.md) – „How fast is CVE growing?“ – stammt aus `report/cve.report.{tsv,md}`. Sie zeigt für jedes Jahr seit 1999 das CVE-Aufkommen sowie die Anzahl der bewerteten CVEs und den durchschnittlichen und maximalen CVSS-Score.

## Die Spalten

| Feld | Bedeutung | Verwendung |
|---|---|---|
| `Year` | Die vierstellige Jahreszahl oder `**Total**` | Zeilen für einzelne Jahre sind sortierbar; die Total-Zeile ist die Summe über alle Jahre |
| `CVEs` | Anzahl der CVE-Zeilen für das Jahr | Die tatsächliche Zahl der in diesem Kalenderjahr neu veröffentlichten Schwachstellen |
| `Scored` | Wie viele davon einen nicht leeren CVSS-Score haben | Scored / Gesamtzahl = „% bewertet“. Ein leerer Score bedeutet, dass kein CVSS veröffentlicht wurde, nicht „geringer Schweregrad“ |
| `Avg score` | Mittlerer CVSS-Wert über die bewerteten CVEs | Zusammenfassung in einer Zahl; bei kleinen Stichproben irreführend, für Trends nützlich |
| `Max score` | Höchster CVSS-Wert des Jahres | Der Indikator für „Was war das Schlimmste, das dieses Jahr hervorgebracht hat?“ |

Die Zeile des laufenden Jahres trägt den Zusatz `YTD` (z. B. `2026 (YTD as of 2026-09-12)`), weil das Jahr noch nicht vorbei ist – der Wert unter `CVEs` ist ein Zwischenstand, kein Endwert. Er hat dieselbe Form wie die Zahl zum Jahresende, ist nur kleiner.

## Die Total-Zeile

`Total` ist die **Summe über alle Jahre**, nicht die Anzahl eindeutiger CVE-IDs. Da der Katalog historische Einträge behält (zurückgezogene CVEs werden nicht rückwirkend entfernt), ist die Summe monoton nicht fallend – mit neu hinzukommenden Jahren wächst sie nur oder bleibt gleich.

Es gibt zwei verwandte Summen in verschiedenen Dateien:

- `Total` in `report/cve.report.tsv` – Summe der `CVEs` über alle Jahre (Rohgröße des Katalogs). Am 2026-09-12 sind das ~370.000.
- `sum(r[2] for r in rows_since)` des CWE-Rankings in `cwe_report.py` – eindeutige `(CVE, CWE)`-Paare im Zeitfenster `since 2024`. Eine andere Zahl; steht nicht in der README.

## Warum bei manchen Jahren unter Avg score `—` steht

Bei Jahren ohne einziges bewertetes CVE (in den aktuellen Daten 2000) wird die Zelle `Avg score` als Geviertstrich (`—`) dargestellt statt als `0.0` oder `NaN`. Das TSV enthält denselben Geviertstrich. Die Total-Zeile berechnet `avg = sum(scored_count × year_avg) / sum(scored_count)` – einen gewichteten Durchschnitt über die Jahre –, sodass der Wert auch dann plausibel bleibt, wenn manche Jahre keine Scores beisteuern.

## Wie schnell wächst der Katalog wirklich?

![CVE records per year, 1999 → 2026](./assets/cve-growth.svg)

Die letzten Jahre:

- 2018: 16.188 CVEs
- 2020: 19.392
- 2022: 26.445
- 2024: 38.451
- 2026 YTD (13. Sep.): 56.168 – auf Kurs zu ~75.000 bis Jahresende

Das Verdopplungsintervall schrumpft: Von 2018 → 2023 (5 Jahre) hat sich die Zahl fast verdoppelt (16k → 30k), 2023 → 2026 (3 Jahre) läuft es auf das 2,5-Fache hinaus. Von 2024 → 2026 verdoppelt sie sich in nur zwei Jahren. Das Wachstum ist nicht stabil, es beschleunigt sich.

Wer nur einmal im Jahr auf Sicherheitslücken scannt, hinkt bei den Veröffentlichungen des jüngsten Jahres 6-12 Monate hinterher. Der 4-Stunden-Aktualisierungstakt in der CI dieses Repos ist eine Antwort darauf; Abonnements je Quelle (NVD-RSS, Herstellerhinweise) sind eine weitere.

## Warum der CVE-ID-Bereich größer ist als die Zeilenzahl

Für jedes Jahr enthält das jeweilige Jahres-TSV weniger Zeilen, als der höchste NNNN-Sequenzwert vermuten ließe. Stichprobe (berechnet aus `data/cve-YYYY.tsv`):

| Jahr | Zeilen | Max. NNNN | Lücke | Lücke % |
|---|---|---|---|---|
| 2014 | 8.426 | 125.128 | 116.702 | 93% |
| 2015 | 8.110 | 1.142.857 | 1.134.747 | 99% |
| 2018 | 16.187 | 1.999.047 | 1.982.860 | 99% |
| 2024 | 38.450 | 58.382 | 19.932 | 34% |
| 2026 YTD | 56.167 | 90.679 | 34.512 | 38% |

Die Lücken von 98-99% für 2014-2019 sind keine Bugs. Damals hat MITRE den großen CNAs **große reservierte ID-Blöcke** zugewiesen – Microsoft, Apple, Adobe, Google und Oracle bekamen jeweils ganze Bereiche mit 10000 IDs und haben nur einen Bruchteil davon belegt. So sieht 2014 konkret aus (verifiziert anhand des Upstream-JSON-Baums `cvelistV5`):

| NNNN-Bereich 2014 | Zeilen | Wahrscheinlicher Inhaber |
|---|---|---|
| 1 – 9.999 | 8.162 | allgemein / kleine CNAs |
| 10.000 – 19.999 | 102 | Microsoft (reserviert) |
| 20.000 – 99.999 | 0 | (keine CNA hat diesen Bereich belegt) |
| 100.000 – 109.999 | 39 | Microsoft (mittlerer Bereich) |
| 120.000 – 125.127 | 123 | Apple (Block von Ende 2014) |

Die Lücke von 93% im Jahr 2014 besteht also aus zwei großen, für Microsoft (100k) und Apple (120k) reservierten Blöcken, die jeweils nur zu 1-2% gefüllt wurden. Die Lücke von 99% im Jahr 2015 folgt demselben Muster. Nachdem das CNA-basierte System um 2020 ausgereift war, hat sich die Lücke bei 38-53% eingependelt. Dieser Dauerzustand ergibt sich aus der Kombination von:

- **Reservierten Blöcken**, die die CNAs halten, aber noch nicht zugewiesen haben.
- **REJECT**-Einträgen – MITRE markiert ein CVE als zurückgezogen; wir entfernen die Zeile beim nächsten Rebuild, die ID-Nummer wird aber nie wiederverwendet.
- **Zusammengeführten Duplikaten** – mehrere JSON-Dateien, die dasselbe CVE beschreiben, werden über den Schlüssel `cve_id` in `tsv.py` zu einer einzigen Zeile dedupliziert.

Deshalb ist [Issue #3](https://github.com/x-cmd/cve/issues/3) wichtig: Eine ältere, lexikografische Sortierung würde `CVE-2026-99999` **vor** `CVE-2026-10000` einordnen (weil beim String-Vergleich `'9' > '1'` gilt) und so die tatsächlich höchste ID unter einem Berg reservierter, aber leerer Plätze verstecken. Die Sortierung nach der NNNN-Ganzzahl macht die Lücke sichtbar und die Datei durchsuchbar.

## Was „scored“ bedeutet

Ein CVE gilt als „scored“, wenn die CNA mindestens einen CVSS-Vektor veröffentlicht hat – v2.0, v3.0, v3.1 oder v4.0. Ältere CVEs (1999-2016) und kleinere CNAs lassen das Feld oft leer; moderne CVEs sind fast immer bewertet (98%+ ab 2024).

Die Pipeline speichert den **höchsten** Score aus den vier Versionen, in der Prioritätsreihenfolge v4 → v3.1 → v3.0 → v2. Die Spalte `score` in `cve-YYYY.tsv` ist genau diese eine Zahl; das rohe Upstream-JSON (abrufbar über `x cve detail CVE-YYYY-NNNN`) enthält den vollständigen Vektor.

## Wie die Datei erzeugt wird

`.x-cmd/report.py` durchläuft alle `data/cve-YYYY.tsv`, zählt pro Jahr die Zeilen und die bewerteten Zeilen, summiert die Scores und schreibt dann sowohl `cve.report.tsv` (5 Spalten, maschinenlesbar) als auch `cve.report.md` (Markdown-Tabelle für die README).

## Weiterführende Dokumente

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) – Pipeline und Skripte
- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) – die anderen beiden Tabellen
- [`5-using-the-data.md`](./5-using-the-data.md) – die Jahres-TSVs selbst abfragen
