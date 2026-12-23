---
x-title: "Wie die Top-CWE-Tabellen berechnet werden"
x-desc: "Wie CVE-Zeilen mit CWE-IDs verknüpft und nach Anzahl sowie nach mittlerem CVSS gerankt werden und warum es das Zeitfenster „seit 2024“ gibt."
x-sidebar: "Top-CWEs erklärt"
x-keywords: "CWE-Join, mittlerer CVSS, seit 2024, MIN_CVE_FOR_SCORE_RANK, Top 100 CWE"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Wie die Top-CWE-Tabellen berechnet werden"
      inLanguage: 'de'
      about: "CWE-Ranking"
---

# Wie die Top-CWE-Tabellen berechnet werden

Die beiden CWE-Tabellen in [`README.md`](../../README.md) beruhen auf demselben Join, sind aber nach zwei verschiedenen Kriterien sortiert. Diese Seite erklärt, was der Join tut, was die beiden Ranking-Achsen bedeuten und warum sich die Zahlen im Lauf der Zeit verschieben.

## Der Join: jede CVE × jede CWE, die sie referenziert

Jede CVE-Zeile in `data/cve-YYYY.tsv` hat eine Spalte `cwe` mit einer oder mehreren CWE-IDs (ohne Präfix, durch `;` verbunden):

```text
CVE-2024-12345  cwe="79;352"     # XSS + CSRF
CVE-2024-67890  cwe="89"          # SQL Injection
CVE-2024-99999  cwe=""            # no weakness category assigned
```

Für das Ranking **zerlegen** wir die Zeilen mit mehreren CWEs in je einen Datensatz pro (CVE, CWE)-Paar. Eine CVE mit `cwe="79;352"` zählt jeweils +1 für CWE-79 und für CWE-352. Eine CVE mit leerem `cwe` zählt nirgends mit.

## Ranking nach Anzahl der CVEs

`report/cwe.top100.by-cve-count.report.tsv` sortiert alle CWEs absteigend nach dieser Anzahl aus den zerlegten Datensätzen. Stabiler Tiebreak: zuerst nach mittlerem CVSS-Score absteigend, dann nach CWE-ID aufsteigend.

**Warum es „since 2024“ gibt:** Ohne Zeitfenster wird die Gesamtansicht über alle Jahre von CVEs aus 2008-2018 dominiert – jede SQL-Injection aus der PHP-Ära um 2010 taucht auf, und die modernen Klassen (LLM-Prompt-Injection, Autorisierung von Agenten, MCP-Supply-Chain) schaffen es nie an die Spitze der Liste. Die Ansicht `since 2024` verwirft alles vor 2024, sodass das Ranking zeigt, **was Entwickler derzeit falsch machen** – siehe die Konstante SINCE_YEAR in [`.x-cmd/cwe_report.py`](https://github.com/x-cmd/cve/blob/main/.x-cmd/cwe_report.py).

## Ranking nach mittlerem CVSS

`report/cwe.top100.by-cve-score.report.tsv` sortiert CWEs nach dem **arithmetischen Mittel des CVSS Base Score** der zugehörigen CVEs (bei mindestens 10 Stichproben pro CWE – siehe `MIN_CVE_FOR_SCORE_RANK`).

**Warum Mittelwert und nicht Median:** CVSS-Scores häufen sich bei diskreten Werten (4.0, 7.5, 9.8 usw.), und beim Median lägen alle CWEs gleichauf bei 7.5. Der Mittelwert zeigt, ob eine Klasse *systematisch* höher bewertet wird als eine andere.

**Warum die Untergrenze von „mindestens 10 Stichproben“:** Eine einzelne CVE-2020-1234, klassifiziert als `Embedded Malicious Code` (CWE-506) mit Score 9.8, würde sonst das Ranking anführen – dabei ist das ein einzelner Vorfall und kein Trend einer Klasse. Die Untergrenze von 10 Stichproben unterdrückt solche Ausreißer.

## Was nicht im Ranking steht

- **CWE-Views und -Kategorien** (CWE-699 „Software Development“, CWE-1000 „Research Concepts“). `cwe_report.py` bewertet nur einzelne CWEs; aggregierte Kategorien werden hier nicht ausgewiesen. Wenn Sie diese benötigen, laden Sie den MITRE-Katalog direkt herunter ([cwe.mitre.org/data/csv/2000.csv.zip](https://cwe.mitre.org/data/csv/2000.csv.zip)).
- **CVEs ohne CWE.** ~15-20 % der neueren CVEs haben im Upstream-JSON ein leeres `problemTypes[]`. Sie erscheinen in den Jahresstatistiken, aber in keinem CWE-Ranking.
- **Zurückgezogene / abgelehnte CVEs.** Sobald MITRE einen Eintrag als `REJECT` markiert, entfernt unsere Pipeline ihn beim nächsten Neuaufbau durch `tsv.py` – diese Zeilen verschwinden einfach aus dem Katalog.

## Warum sich die Zahlen von Lauf zu Lauf verschieben

Zwei Gründe, weshalb sich die Tabelle alle 4 Stunden ändert:

1. **Neue CVEs kommen hinzu.** MITRE veröffentlicht 2026 etwa 50-200 CVEs pro Tag; jede kann neue CWE-IDs referenzieren oder bestehende verstärken.
2. **CNAs klassifizieren neu.** Eine CNA kann ein Update zum `problemTypes[]` einer CVE veröffentlichen – z. B. CWE-862 zu einer CVE hinzufügen, die ursprünglich nur CWE-79 hatte. Unser Neuaufbau übernimmt das beim nächsten Lauf; Zeilenzahl und Ranking verschieben sich entsprechend.

Die voraggregierten TSVs werden bei jedem CI-Lauf in git committet, sodass Sie mit `git log -- report/cwe.top100.by-cve-count.since-2024.report.tsv` den historischen Verlauf des Rankings nachvollziehen können.

## Wie die Datei erzeugt wird

`.x-cmd/cwe_report.py` führt Join und Ranking durch und gibt beide TSVs (alle Jahre + seit 2024) sowie zwei Markdown-Dateien (Englisch + Chinesisch) aus. Die chinesische Version wird nur erzeugt, wenn `data/cwe.zh.tsv` mindestens eine Zeile enthält – wie diese Datei befüllt wird, steht in [`1-how-data-is-built.md`](./1-how-data-is-built.md).

## Weiterführende Lektüre

- [`1-how-data-is-built.md`](./1-how-data-is-built.md) — Pipeline + Skripte
- [`2-latest-cves-explained.md`](./2-latest-cves-explained.md) — Bedeutung der Spalten
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — die dritte Tabelle im README
- [`5-using-the-data.md`](./5-using-the-data.md) — die Ranking-TSVs abrufen und selbst auswerten
