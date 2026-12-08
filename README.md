# Riftbound Deck Tracker

Chrome-Erweiterung (Manifest V3) für das Trading Card Game Riftbound. Sie öffnet ein zweites Fenster neben dem Browserspiel auf tcg-arena.fr, führt beide Decklisten mit und zeigt laufend Ziehwahrscheinlichkeiten an.

![Tracker-Fenster während einer Partie](docs/screenshot.png)

## Funktionen

- **Decklisten einlesen** in gängigen Schreibweisen (`3 Card`, `3x Card`, `3 × Card`) und als Vorlagen speichern (`chrome.storage`)
- **Eigenes Deck:** verbleibende Karten und Wahrscheinlichkeit für den nächsten Zug
- **Gegnerisches Deck:** Wahrscheinlichkeit, dass der Gegner eine Karte mindestens ein-, zwei- oder dreimal auf der Hand hat (hypergeometrische Verteilung, gerechnet über Logarithmen der Gammafunktion)
- **Automatisches Mitlesen:** Ein Content Script beobachtet das Spielprotokoll mit einem `MutationObserver` und zieht gespielte Karten automatisch ab. Ausgewertet werden nur öffentliche „played“-Einträge.
- **Undo** pro Seite, Suche, Heatmap-Farben für hohe Wahrscheinlichkeiten

## Aufbau

| Datei | Aufgabe |
|---|---|
| `manifest.json` | Manifest V3, Berechtigungen für tcg-arena.fr |
| `background.js` | Service Worker: öffnet das Tracker-Fenster, leitet Pings an die Spiel-Tabs weiter |
| `tcg_observer.js` | Content Script: findet das Spielprotokoll und meldet gespielte Karten |
| `tracker.html/.css/.js` | Tracker-Fenster mit Decklisten, Vorlagen, Wahrscheinlichkeiten und Undo |

## Installation

1. Repository herunterladen
2. In Chrome `chrome://extensions` öffnen und den Entwicklermodus aktivieren
3. „Entpackte Erweiterung laden“ und den Ordner auswählen
4. Auf das Erweiterungs-Symbol klicken, um das Tracker-Fenster zu öffnen, und oben den eigenen Spielernamen eintragen

---

Privates Projekt von Alex Sierra ([alexsierra.ch](https://alexsierra.ch)). Nicht mit Riot Games oder tcg-arena.fr verbunden.

## Entstehung

Entwickelt 2026 als Eigenprojekt, weil ich Riftbound selbst spiele. Im Dezember 2026 auf GitHub veröffentlicht und dabei um eine Rückgängig-Funktion ergänzt.
