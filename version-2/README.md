# JIE Punsch-Rallye · Version 2

Kopie der App, wie sie am 15.12.2026 gelaufen ist (die liegt unverändert im Hauptordner, Git-Tag `event-2026-12-15`).
Hier sind die Punkte aus der Nachbereitung schon eingebaut:

- **Timer-Spiele** (Bergwertung, Rentier-Sprint, Linsen-Schärfe): Die Aufgabe bleibt sichtbar, während die Uhr läuft. Start-Knöpfe sind die ersten 1,5 Sekunden gesperrt, damit ein Doppeltipp nichts startet.
- **Unterwegs zwei Aufgaben**: Oben steht ein Hinweis mit beiden Aufgaben (Ort-Rätsel und Bilderrätsel), jeweils antippbar. Ist das Bilderrätsel nicht im Bild, schwebt unten „Offenes Bilderrätsel ↓“. Das Ort-Rätsel bleibt oben.
- **Überzeit**: 1 Minuspunkt pro Sekunde, wird automatisch abgezogen (Orga-Tabelle, Team-Anzeige, Bericht, Regeln).
- **Sidequests**: Wurde der Reiter nach 15 Minuten noch nicht geöffnet, kommt eine Erinnerung und der Reiter wackelt.
- **Zeitlimit** standardmäßig 80 Minuten.

Aufruf: `…/version-2/` (Orga: `#orga`, Test ohne Firebase: `?demo`). Firebase-Projekt und Schlüssel sind dieselben wie bisher.
