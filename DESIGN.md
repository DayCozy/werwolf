---
name: Werwolf
description: Spielleiter-App für Werwolf, im Ton des Gemeinde-Aushangs und Ortsschilds
colors:
  schaukasten-gruen: "#121a16"
  feld: "#1a241f"
  linie: "#33423a"
  papier: "#f1efe8"
  papier-dim: "#a3ada5"
  ortsschild-gelb: "#f2c500"
  schwarz: "#111311"
  stempel-rot: "#ef5a4c"
  dorf-gruen: "#8fc3a0"
typography:
  schild:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "2.4rem"
    fontWeight: 700
    lineHeight: 0.9
    letterSpacing: "0.02em"
  zahl:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "3.4rem"
    fontWeight: 700
    lineHeight: 0.85
  titel:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.3rem"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "0.04em"
  body:
    fontFamily: "Barlow, Segoe UI, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  none: "0"
spacing:
  xs: "0.6rem"
  sm: "0.8rem"
  md: "1.4rem"
  lg: "2.5rem"
components:
  button-primary:
    backgroundColor: "{colors.ortsschild-gelb}"
    textColor: "{colors.schwarz}"
    typography: "{typography.titel}"
    rounded: "{rounded.none}"
    padding: "1.05rem 1rem"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.papier}"
    rounded: "{rounded.none}"
    padding: "0.8rem 1rem"
  button-danger:
    backgroundColor: "transparent"
    textColor: "{colors.stempel-rot}"
    rounded: "{rounded.none}"
  schild:
    backgroundColor: "{colors.ortsschild-gelb}"
    textColor: "{colors.schwarz}"
    typography: "{typography.schild}"
    rounded: "{rounded.none}"
    padding: "0.85rem 1rem"
---

# Design System: Werwolf

## Overview

Das Dorf verkündet jeden Morgen seine Toten, also spricht die App wie der Schaukasten der Gemeinde und das gelbe Ortsschild. Dunkles Schaukasten-Grün als Grund (funktioniert im dunklen Wohnzimmer, ohne zu blenden), gelbe Schilder für Identität und Hauptaktion, ein roter Balken zum Durchstreichen. Bewusst verworfen: Sternenhimmel, Gold auf Nachtblau, Fantasy-Serifen, Glow und gestapelte abgerundete Kästen.

## Colors

### Primary
- **Ortsschild-Gelb** `#f2c500`: Kopfschild, Rollenschild der Spielerkarte, Hauptknopf, aktiver Tab-Strich, Fortschritt, Nummern im Nachtablauf. Immer mit schwarzer Schrift.

### Secondary
- **Stempel-Rot** `#ef5a4c`: Werwölfe, ausgeschiedene Spieler (Durchstreich-Balken, „raus“), Gefahr-Knopf, Bekanntmachung bei Wolfs-Sieg.
- **Dorf-Grün** `#8fc3a0`: Team Dorf in Zählern und Rollenlisten.

### Neutral
- **Schaukasten-Grün** `#121a16` Grund, **Feld** `#1a241f` für die verdeckte Karte und Hover, **Linie** `#33423a` für alle Trenner und Ränder, **Papier** `#f1efe8` Text, **Papier-dim** `#a3ada5` Nebentext.

### Named Rules
- **Flache Fläche:** Farbe erscheint nur als ganze, flache Fläche. Keine Verläufe, kein Leuchten.
- **Umkehr statt Grau:** Ein gewählter Zustand wird invertiert (Segment: Papier-Grund, grüne Schrift; „raus“: roter Grund, schwarze Schrift), nicht abgeschwächt.
- **Kein Farbverrat:** Auf der Spielerkarte sind Schild und Sigel bei allen Rollen gleich gefärbt; nur der Text verrät das Team.

## Typography

Barlow Condensed (selbst gehostet unter `assets/fonts/`) ist die Schild-Stimme: Ortsschild, Titel, Zahlen, Tabs, Knöpfe. Barlow trägt den Fließtext.

### Hierarchy
- Schild: 2,4rem (Kopf) bis clamp(3rem, 15vw, 4,6rem) (Rollenname), 700, Großbuchstaben.
- Zahl: 3–3,4rem, 700, tabellarische Ziffern. Zahlen sind die stärkste Schrift (Mitspieler, Lage).
- Titel: 1,3rem, 700, Großbuchstaben, 0,04em Sperrung. Der Titel ist die Überschrift selbst, kein Label darüber.
- Text: 1,0625rem / 1,5; Nebentext 0,9–0,95rem in Papier-dim.

## Layout

Eine Spalte, max. 34rem, 16px Rand (Safe-Area beachtet). Abschnitte werden durch 1px-Linien in voller Breite getrennt, mit 1,4rem Abstand darüber und darunter. Listen (Rollen, Namen, Sitze, Ablauf) sind dicht und liniert. Beim Verteilen gehört der Bildschirm dem QR-Code (bis 21rem). „Spiel beenden“ steht isoliert mit 2,5rem Abstand am Ende.

## Elevation & Depth

Keine. Keine Schatten, keine Ebenen. Tiefe entsteht nur durch die Linie und die gelbe Fläche.

## Shapes

Keine Rundungen, nirgends. Schilder tragen eine schwarze Innenlinie (2px, 6px eingerückt), wie ein Ortsschild. Team-Marken sind kleine Quadrate.

## Components

### Buttons
- **Haupt:** gelbe Schildfläche mit schwarzer Innenlinie, Barlow Condensed Großbuchstaben. Deaktiviert: Feld-Grund, ohne Innenlinie.
- **Normal:** transparent, 1,5px Linie, Hover hellt den Rand auf. `klein` für Nebenaktionen.
- **Gefahr:** roter Rand und Schrift, füllt sich beim Hover rot.

### Navigation
Drei flache Tabs in Großbuchstaben über einer Linie; ein 4px gelber Strich gleitet unter den aktiven Tab.

### Inputs / Fields
Namensfelder ohne Kasten: nur eine 1,5px Unterlinie, die beim Fokus gelb wird. Stepper als eckige Kästen mit Trennlinien.

### Ortsausgang-Strich (Signatur)
Wer ausscheidet, bekommt einen 3px roten Balken quer über Name und Rolle, der von links einläuft (0,42s, Keyframes, weil die Zeile neu gezeichnet wird). Danach wird der „lebt/raus“-Knopf rot gestempelt (kurz übergroß, dann gesetzt), Name und Nummer verblassen. Wird jemand zurückgeholt, zieht der Strich schnell nach rechts ab (0,26s).

### Bekanntmachung
Spielende als gelbes (Dorf) oder rotes (Werwölfe) Schild mit schwarzer Innenlinie und der Meldung in Großbuchstaben. Erscheint wie ein Aushang: per clip-path von oben nach unten angeschlagen (0,6s). Fällt der Sieg durch einen Strich unten in der Spielerliste, läuft erst der Strich, dann scrollt die Seite zur Lage-Zeile, dann wird angeschlagen (Verzögerung 0,8s).

### Bewegung
- Verteilen: Der Code gleitet in Blätterrichtung herein, das eben erledigte Fortschrittssegment füllt sich gelb von links; sind alle verteilt, läuft eine gelbe Welle durch die Segmente (Gesamtverzögerung max. 0,6s).
- Spielerkarte: Aufdecken klappt nach oben weg und das Schild klappt herunter; Verdecken klappt die verdeckte Karte wieder herunter.
- Reduzierte Bewegung: Alle Keyframes werden zu reinen Blenden umdefiniert. Strich, Stempel und Aushang bleiben als Zustandswechsel sichtbar, nur ohne Weg.

### Spielerkarte
Verdeckt: Feld mit Linienrand, Mond, „Deine Rolle“, gelbes Tipp-Schild; Aufdecken klappt nach oben weg. Offen: Rollenname als Ortsschild, Team als Unterzeile, Sigel als Strichzeichnung in Papier, dann linierte Abschnitte mit gelben Titeln und quadratischen Aufzählungszeichen.

## Do's and Don'ts

- Do: Linien statt Kästen, flache Farbflächen, Zahlen groß setzen.
- Do: Bewegung nur für einen Moment pro Ansicht (Durchstreichen, Aufdecken, QR weiterreichen); reduzierte Bewegung respektieren.
- Don't: Rundungen, Schatten, Verläufe, Glow, Sternenhimmel.
- Don't: Labels oder Kicker über Überschriften.
- Don't: Teamfarbe großflächig auf der Spielerkarte (Geheimhaltung).
