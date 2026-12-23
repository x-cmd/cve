---
x-title: "Die Tabelle der neuesten CVEs lesen"
x-desc: "So lesen Sie die Tabelle „newest 10 CVEs“ am Anfang der README — Bedeutung der Spalten, CVSS-Grundlagen und was „patched“ wirklich heißt."
x-sidebar: "Neueste CVEs erklärt"
x-keywords: "neueste CVEs, cve.latest-10.report.md, CVSS Base Score, Patch-Signal, NVD-Link"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Die Tabelle der neuesten CVEs lesen"
      inLanguage: 'de'
      about: "cve.latest-10.report.md"
---

# Die Tabelle der neuesten CVEs lesen

Die Tabelle am Seitenanfang – erzeugt von `.x-cmd/latest.py` aus dem Kopf der einzelnen Jahres-TSVs – zeigt die 10 neuesten CVEs im Index. Sie wird bei jedem CI-Lauf neu generiert, sodass eine frisch veröffentlichte CVE innerhalb von 4 Stunden nach ihrer Erfassung durch MITRE erscheint.

## Die Spalten

Jede Zeile hat 5 sichtbare Felder. Zwei davon sind Verweise (`CVE` → NVD-Detailseite, `CWE` → MITRE-Definition), zwei sind Signale (`Score`, `Description`) und eines ist das Produkt (`Product`).

| Feld | Was es ist | Wie man es nutzt |
|---|---|---|
| `CVE` | Vollständige CVE-ID wie `CVE-2026-90616` | Anklicken für die vollständige NVD-Detailseite (betroffene Versionen, Referenzen, Zeitverlauf) |
| `Score` | Höchster CVSS Base Score, eine Dezimalstelle | Die veröffentlichte Schweregradbewertung; 9+ ist kritisch, 7-8.9 hoch, 4-6.9 mittel |
| `Product` | `<vendor>/<product>`, bei mehreren durch `;` verbunden | Wo der Bug steckt – Ihr AI-Stack hängt wahrscheinlich von einem davon ab |
| `CWE` | Nur die erste CWE-ID (mit `+N`, falls es weitere gibt) | Die *Art* des Bugs (XSS, Path Traversal, Eval Injection, ...) |
| `Description` | Erster Satz der englischen Upstream-Beschreibung, ≤ 80 Zeichen | Das „Was“ – für den Rest dem CVE-Link folgen |

## CVSS in einer Minute

CVSS (Common Vulnerability Scoring System) ist ein Schweregrad-Score von 0 bis 10, veröffentlicht von der CNA (CVE Numbering Authority, in der Regel der Hersteller oder ein Koordinator wie MITRE).

**Ja – es sind vier CVSS-Versionen aktiv im Einsatz**, alle gepflegt von [FIRST.org](https://www.first.org/cvss/) (dem Forum of Incident Response and Security Teams, dem Standardisierungsgremium hinter CVSS). Die CNAs entscheiden für jeden Eintrag, welche Version sie veröffentlichen; der Rest des Ökosystems übernimmt einfach, was die CNA gewählt hat:

- **CVSS v4.0** — aktuelle Spezifikation (2023+). Neue Einträge ab 2024+ verwenden typischerweise v4.
- **CVSS v3.1** — aktueller De-facto-Standard, seit 2019 von den meisten großen CNAs verwendet. Die große Mehrheit der Einträge von 2019–2024.
- **CVSS v3.0** — ältere v3-Variante; durch v3.1 abgelöst, aber noch in einigen Einträgen zu finden.
- **CVSS v2.0** — Legacy; findet sich in den meisten Einträgen von vor 2017.

**Warum mehrere Versionen nebeneinander existieren:** FIRST behandelt jede CVSS-Version als stabilen, unabhängig gepflegten Standard – ältere Versionen werden nicht ausgemustert, wenn eine neue erscheint, denn Tooling, Scanner und historische Einträge sind alle auf stabiles Parsing angewiesen. Die CNAs wählen die Version, die zu ihrem Scoring-Tooling und ihrem Prozess passt. Das Ökosystem muss mit allen umgehen können.

**In diesem Repo:** `data/cve-YYYY.tsv` speichert den einen höchsten Score über v4 → v3.1 → v3.0 → v2 (in dieser Prioritätsreihenfolge). Ein leerer Score bedeutet, dass die CNA nie einen veröffentlicht hat – nicht „niedriger Schweregrad“. Zur zugrunde liegenden Mathematik siehe die [CVSS-v4.0-Spezifikation](https://www.first.org/cvss/v4.0/specification-document). Zum schnellen Nachrechnen ist der [CVSS-Rechner der NVD](https://nvd.nist.gov/vuln-metrics/cvss/v4-calculator) das einfachste interaktive Tool.

## „Patch verfügbar“ ist ein schwaches Signal

Die 7. Spalte der zugrunde liegenden TSV (`patched`, in der Tabelle auf der Startseite nicht angezeigt) ist `1`, wenn MITREs `containers.cna.solutions[]` nicht leer ist. Zwei Einschränkungen:

- **Kein `solutions[]`-Eintrag bedeutet nicht ungepatcht.** Viele CNAs (vor allem kleinere Open-Source-Projekte) veröffentlichen einen Fix, ohne das strukturierte Feld auszufüllen. Der Maintainer hat den Fehler in `HEAD` behoben, aber MITRE hat kein maschinenlesbares Signal.
- **`patched: 1` bedeutet nicht, dass der Fix in Ihrer installierten Version steckt.** Es bedeutet, *dass upstream ein Fix existiert*. Ob die von Ihnen gepinnte Version der Abhängigkeit den Fix enthält, ist eine andere Frage – das ist das Revier von `dependabot` / Renovate / `npm audit fix`.

## Was „neueste“ eigentlich bedeutet

Die Tabelle ist nach der **CVE-ID** sortiert, nicht nach `Date` oder `Modified`. Der Sequenzteil der ID wird numerisch sortiert – also steht `CVE-2026-90616` vor `CVE-2026-90615`, aber `CVE-2026-10000` (wenn sie erscheint) wird nicht hinter `CVE-2026-99999` geschoben (sie ist noch nicht oberhalb des natürlichen 4-stelligen Bereichs vergeben).

Der Sprung auf 5-stellige Sequenznummern erfolgte Mitte 2025 – siehe [Issue #3](https://github.com/x-cmd/cve/issues/3) zu dem Bug, durch den kurzzeitig nur `CVE-YYYY-9999` angezeigt wurde.

## Wie die Tabelle gebaut wird

`report/cve.latest-10.report.{tsv,md}` wird von `.x-cmd/latest.py` erzeugt. Das Skript liest nur den Kopf jeder Jahres-TSV (innerhalb des Jahres bereits absteigend nach NNNN sortiert), übernimmt Zeilen, bis es N hat, und gibt eine Markdown-Tabelle mit Links zu NVD und MITRE CWE aus. Die BEGIN/END-Marker der README umschließen den Inhalt dieser Datei.

## Die Tabelle live ansehen

Die aktuellen Top 10 stehen oben in der [`README.md`](../../README.md) und werden alle 4 Stunden neu generiert.

## Wo Sie als Nächstes weiterlesen können

- [`3-top-cwes-explained.md`](./3-top-cwes-explained.md) — was die CWE-Spalte tatsächlich codiert
- [`4-yearly-stats-explained.md`](./4-yearly-stats-explained.md) — die Tabelle „How fast is CVE growing?“
- [`5-using-the-data.md`](./5-using-the-data.md) — eine bestimmte CVE-ID abrufen oder nach CWE filtern
