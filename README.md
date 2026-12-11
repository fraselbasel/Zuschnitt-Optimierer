# Zuschnittoptimierer

Kostenloser Zuschnittoptimierer für Plattenmaterial, entwickelt für die Schreinerei. 
Er besteht aus einer einzelnen HTML-Datei und läuft komplett offline im Browser (getestet mit Firefox und Safari). 
Gedacht ist er für den Grobzuschnitt an der Plattensäge: übersichtliche Pläne, gleiche Teile gebündelt, 
saubere Materialliste zum Ausdrucken.

**Live ansehen:** https://fraselbasel.github.io/Zuschnitt-Optimierer/

## Features

### Material und Platten
- Mehrere Materialien pro Auftrag, je Material getrennte Berechnung und eigene Dicke
- Eigene Plattenformate, Anzahl 0 bedeutet so viele wie nötig
- Restplatten über Priorität
- Arbeiten mit oder ohne Maserung
- Sägeblattbreite, Randbesäumung und Übermaß einstellbar

### Zuschnitte und Kanten
- Zuschnittliste mit Namen, Maßen und Stückzahl
- Bekantung mit bis zu 12 nummerierten Kanten, passend zu den Materiallisten im Betrieb

### Optimierung
- Zwei Logiken (Schnittarm oder Flächenoptimiert) zur Auswahl, dazu die Option 
„Logiken vergleichen" mit Vergleichstabelle
- Nachoptimieren mit Sicherung gegen Endlosrechnen
- Mehrkern-Berechnung, die Rechenzeit wird im Ergebnis angezeigt
- Einstellbare Rechentiefe und Zeitlimit
- Getestet mit großen Aufträgen (ca. 2700 Teile auf 180 Platten)

### Ergebnis und Ausgabe
- Anzeige von Verschnitt, Plattenzahl und Schnitten an der Plattensäge, gleiche Platten zusammengefasst
- Materialliste mit Zuschnittplan, ausfüllbare Felder, Abhaken in der Liste
- PDF-Export in A4 hoch, A4 quer und A3 quer, dazu eine leere Materialliste
- Reststück-Export als CSV (ab 500 × 200 mm)

### Bedienung
- Projekte speichern und laden, inklusive des berechneten Plans
- Eingaben werden automatisch im Browser gesichert
- Zurück und Vorwärts
- Zoom, Bemaßung, Drehen der Ansicht
- Darstellung Hell, Dunkel oder System

## Benutzung

1. `index.html` im Browser öffnen oder die Live-Seite aufrufen.
2. Platten und Zuschnitte eingeben.
3. Logik und Rechentiefe wählen und berechnen lassen.
4. Ergebnis prüfen und als PDF ausgeben.

Es werden keine Daten an einen Server geschickt, alles läuft lokal im Browser. (wenn der Code lokal als HTML im eigenen Browser ausgeführt wird! Der oben aufgeführte Link sendet natürlich Daten!)

## Hinweis

Der Optimierer ist für den Grobzuschnitt gedacht. Das Übermaß für den Feinzuschnitt wird über das Übermaß-Feld berücksichtigt.
