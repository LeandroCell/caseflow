# Plan

**Ziel:** Event-Log hochladen, den tatsächlichen Prozess sehen und die Cases animiert durch den Prozessgraphen fließen lassen. Der Miner ist selbst implementiert und gegen PM4Py validiert.

**Rahmen:** Start am 4. Januar 2027, rund 6 Wochen mit 10 bis 15 Stunden pro Woche, danach laufende Verbesserung.

## Phasen und Meilensteine

| Woche | Inhalt | Meilenstein |
|---|---|---|
| 1 (ab 4.1.) | Spezifikation, Gerüst, Import von CSV/XES, einfacher Directly-Follows-Graph | Ein kleines Log erscheint als Graph im Browser |
| 2 (ab 11.1.) | Varianten, Häufigkeitsfilter, Engpässe, simuliertes Wartungs-Log (SimPy) | Ein absichtlich eingebauter Engpass wird gefunden |
| 3 (ab 18.1.) | Animation der Cases mit Zeitleiste und Tempo | Animation vorführbar |
| 4 (ab 25.1.) | Eigener Miner, automatischer Vergleich mit PM4Py | Ergebnisse stimmen auf den Testlogs überein, Abweichungen sind erklärt |
| 5 (ab 1.2.) | Conformance Checking in einer Grundversion | Abweichungen vom Modell sind im Graphen sichtbar |
| 6 (ab 8.2.) | Größere Logs, Feinschliff, Dokumentation, Veröffentlichung | Version 1.0 mit öffentlicher Online-Demo |
| danach (ab 15.2.) | Flugdaten (OpenSky), weitere Verbesserungen | Eigener Datensatz ausgewertet |

Die Flugdatensammlung beginnt 2 bis 3 Wochen vor der Flugdaten-Phase, also etwa Ende Januar.

Wird die Zeit knapp, wird zuerst beim Conformance Checking gekürzt, nicht bei Animation oder Miner.

## Tech-Stack (Vorschlag)

- **Backend:** Python, FastAPI, Polars
- **Frontend:** TypeScript, React, Vite, ELK.js für die Graph-Anordnung
- **Animation:** Canvas
- **Miner:** Inductive Miner, weil er immer ein formal korrektes Modell liefert, auf dem das Conformance Checking aufbauen kann
- **Speicherung:** anfangs keine Datenbank
- **Tests:** pytest, Playwright
- **PM4Py:** nur zur Validierung in den Tests, nicht in der Anwendung

## Datenquellen

- BPI-Challenge-Logs (nicht im Repo abgelegt)
- Selbst simuliertes Wartungsprozess-Log (SimPy)
- Später selbst gesammelte Flugdaten (OpenSky)

## Risiken

- **Große Logs:** mit einem kleinen Log beginnen, bei großen nur eine Stichprobe animieren.
- **Unlesbare Graphen:** Häufigkeitsfilter schon in Woche 2.
- **Flugdaten:** Positionsdaten sind noch kein Event-Log. Aktivitäten wie Start, Steigflug und Landung müssen erst abgeleitet werden.
- **Öffentliche Demo:** Hochgeladene Dateien sind nicht vertrauenswürdig und brauchen Größen- und Zeitlimits.

## Offene Fragen

- Erlaubt die Online-Demo eigene Uploads oder nur Beispiel-Logs?
- Wo wird die Demo gehostet, und was darf sie kosten?
- Welche Flughäfen oder Regionen decken die Flugdaten ab?
- Welche Lizenz bekommt das Projekt, und was verlangen die Bedingungen von PM4Py, BPI-Logs und OpenSky?
