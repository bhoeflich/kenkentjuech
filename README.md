# Kenkentjüch – 3D-Druck-Modelle für den Jöölboom

![Vorschau aller Kenkentjüch-Figuren](vorschau.png)

Zweifarbige 3D-Druck-Modelle von **Kenkentjüch** – dem traditionellen nordfriesischen Baumschmuck für den **Jöölboom** (auch *Kenkenbuum* / *Kenkenboom*).

## Über das Projekt

Der [Jöölboom](https://de.wikipedia.org/wiki/J%C3%B6%C3%B6lboom) ist der traditionelle Weihnachtsbaum der Nordfriesischen Inseln und Halligen. Geschmückt wird er mit [Kenkentjüch](https://de.wikipedia.org/wiki/Kenkentj%C3%BCch) – charakteristischen Figuren wie Tieren, Schiff, Mühle sowie Adam und Eva, die traditionell als Gebildgebäck oder aus Salzteig gefertigt werden.

Die echten Kekse kann man meist nur in Bäckereien auf den Nordfriesischen Inseln kaufen. Für Menschen, die nicht dort leben, ist es daher oft schwer, an Kenkentjüch zu kommen. Genau aus diesem Grund haben wir dieses Open-Source-Projekt gestartet: Damit sich jede und jeder die Figuren einfach selbst mit dem 3D-Drucker herstellen kann.

### Entstehung der Modelle

1. **Holzmodelle:** **Lina Riewerts** hat nach Vorbildern echter nordfriesischer Kekse Holzmodelle von Hand angefertigt.
2. **3D-Modelle:** **friewerts** hat Fotos dieser Holzmodelle aufgenommen und daraus mithilfe von Claude Code die druckfertigen, zweifarbigen 3D-Modelle erstellt.

## Enthaltene Figuren

| Nr. | Figur | Maße (B × H) | 3MF (Mehrfarbig) | STL (Getrennte Teile) |
| --- | --- | --- | --- | --- |
| 01 | Kuh | 90 × 69 mm | [`01_kuh.3mf`](3MF/01_kuh.3mf) | [`weiss`](STL/01_kuh_weiss.stl) · [`rot`](STL/01_kuh_rot.stl) |
| 02 | Hahn | 97 × 112 mm | [`02_hahn.3mf`](3MF/02_hahn.3mf) | [`weiss`](STL/02_hahn_weiss.stl) · [`rot`](STL/02_hahn_rot.stl) |
| 03 | Schaf | 105 × 69 mm | [`03_schaf.3mf`](3MF/03_schaf.3mf) | [`weiss`](STL/03_schaf_weiss.stl) · [`rot`](STL/03_schaf_rot.stl) |
| 04 | Pferd | 102 × 96 mm | [`04_pferd.3mf`](3MF/04_pferd.3mf) | [`weiss`](STL/04_pferd_weiss.stl) · [`rot`](STL/04_pferd_rot.stl) |
| 05 | Fisch | 143 × 73 mm | [`05_fisch.3mf`](3MF/05_fisch.3mf) | [`weiss`](STL/05_fisch_weiss.stl) · [`rot`](STL/05_fisch_rot.stl) |
| 06 | Schiff (Föhr) | 96 × 97 mm | [`06_schiff_foehr.3mf`](3MF/06_schiff_foehr.3mf) | [`weiss`](STL/06_schiff_foehr_weiss.stl) · [`rot`](STL/06_schiff_foehr_rot.stl) |
| 07 | Mühle | 89 × 103 mm | [`07_muehle.3mf`](3MF/07_muehle.3mf) | [`weiss`](STL/07_muehle_weiss.stl) · [`rot`](STL/07_muehle_rot.stl) |
| 08 | Adam und Eva | 132 × 172 mm | [`08_adam_und_eva.3mf`](3MF/08_adam_und_eva.3mf) | [`weiss`](STL/08_adam_und_eva_weiss.stl) · [`rot`](STL/08_adam_und_eva_rot.stl) |

## Dateistruktur

- **`3MF/`** – je Figur eine Datei mit zwei Teilen (`… – weiss` und `… – rot`)
- **`STL/`** – je Figur zwei Dateien (`_weiss` und `_rot`) im selben Koordinatensystem
- **`vorschau.png`** – Übersicht aller Figuren mit Maßen

## Aufbau der Modelle

- **Dicke:** 3,0 mm, Grundkörper weiß
- **Rote Linien:** als Einlage ausgeführt, 0,6 mm stark (Z 2,0–2,6 mm), 0,4 mm unter der Oberfläche vertieft
- **Linienstärken:** Kantenlinie 1,2 mm breit mit 0,8 mm weißem Rand zur Außenkante, Innenlinien 1,1 mm
- **Aufhängeloch:** Ø 4 mm – bei Kuh, Hahn, Schaf, Pferd und Schiff gezielt so versetzt, dass die Figur am Faden gerade hängt

## Druckanleitung (Slicer)

1. Die gewünschte **`.3mf`-Datei** im Slicer öffnen (z. B. PrusaSlicer, OrcaSlicer, Bambu Studio).
   Fragt der Slicer, ob die Datei als **ein Objekt mit mehreren Teilen** geladen werden soll: **Ja** auswählen.
2. Das Teil **`rot`** dem roten Filament und das Teil **`weiss`** dem weißen Filament zuweisen.
3. **Schichthöhe `0,2 mm`** einstellen (die Farbgrenzen liegen exakt bei `2,0 / 2,6 / 3,0 mm`). Die Sichtseite nach oben drucken.

> **Alternative mit STL-Dateien:** Beide `.stl`-Dateien einer Figur (`_weiss` und `_rot`) gleichzeitig importieren und die Frage nach dem Laden als ein Objekt mit mehreren Teilen ebenfalls mit **Ja** beantworten.

> **Tipp zum Skalieren:** Ein Verkleinern bis ca. **70 %** ist unkritisch – dabei **nur X und Y skalieren, nicht Z**, damit die Schichtdicken der roten Einlage erhalten bleiben.

## Mitmachen

Verbesserungen, weitere traditionelle Figuren oder Fotos eurer gedruckten Jöölbooms sind herzlich willkommen – öffnet gerne ein Issue oder einen Pull Request!

## Urheber & Dank

- **Holzmodelle (nach Vorbildern echter Kekse):** Lina Riewerts
- **3D-Modelle (via Claude Code):** friewerts

## Lizenz

Dieses Projekt steht unter der Lizenz **Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 4.0 International (CC BY-SA 4.0)**. Details siehe [`LICENSE`](LICENSE).
