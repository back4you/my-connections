# My Connections (Herzensmenschen) 🫀

Single-File-HTML-App zum Aussortieren deiner Herzensmenschen in Kreise (Inner / Middle / Outer / kein Circle) – analog zum [Swipe-Planner](https://github.com/back4you/swipe-planner), gleicher Tech-Stack.

## Features (v1.0)
- **Kreis-Ritual:** Limits (Standard Inner 10 / Middle 20 / Outer 40) mit Rückfrage pro Durchlauf; eine Person nach der anderen per Drag in die Kreise ziehen; bei Limit-Überschreitung Free-Drag-Ansicht zum Ausgleich.
- **Fokus-Modus:** Freitext "wer ist mir gerade wichtig" (eine Person pro Zeile), mit Namens-Abgleich gegen Baserow (neu / ähnlich / bekannt).
- **Übersicht:** alle Herzensmenschen nach Kreisen gruppiert, mit Limit-Anzeige und ⭐-Fokus-Markierung.
- **Umsetzungs-Checkliste** pro Aussortier-Durchlauf (Notification-Einstellungen, Umbenennen, Ideen sammeln).

## Setup
1. Datei `index.html` herunterladen (oder [GitHub Pages](https://pages.github.com) aktivieren: Settings → Pages → main / index.html).
2. Einstellungen in der App: Baserow-Token + Tabellen-IDs + Feld-/Circle-Namen.
3. Baserow-Tabellen: "Herzensmenschen" (Name, Circle) und "Beziehungsmanagement" (Datum, Fokus, Checkliste, Ideen).

Der Baserow-Token bleibt nur lokal im Browser (localStorage), nie im Repo.

Version: 1.0
