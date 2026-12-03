# Gent wird 37 – Geburtstags-Webapp

Eine einzelne, eigenständige Webseite (`index.html`) zu Gents 37. Geburtstag (geboren am Sonntag, 03.12.1989). Kein Build-Schritt, keine Abhängigkeiten außer Google Fonts (Russo One, Titillium Web). Gleicher Aufbau wie [bjoern-geburtstag](https://github.com/uvision3d/bjoern-geburtstag), aber im Renn-Look.

## Starten

Einfach `index.html` im Browser öffnen. Für Neigungssensoren und Mikrofon am Handy muss die Seite über `https://` laufen, z. B. per GitHub Pages (Settings → Pages → Branch `main`, Ordner `/`).

## Funktionen

- **Startbildschirm** „Motor starten 🏁“ mit der Karikatur: Das eine Tippen gibt am Handy den Ton frei, damit das Ständchen sofort startet.
- **Torte mit 37 Kerzen** (Canvas) mit Curb-Band, Zielflaggen-Muster und #247. Flammen sind gedämpfte Federn, die im „Wind“ ausgehen.
- **Auspusten mit Startampel**: Knopf 3 Sekunden halten oder nach „Mikrofon einschalten“ 1 Sekunde echt pusten. Pro 20 % geht ein rotes Licht an, bei fünf Lichtern heißt es „Lights out!“ mit Jubel und Konfetti. Wer zu früh loslässt: Frühstart und Trickkerzen.
- **Neigung**: Flammen zeigen nach oben (`deviceorientation`) und wackeln beim Schütteln (`devicemotion`).
- **Ständchen**: „Happy Birthday“ (gemeinfreie Melodie) per Web Audio mit deutschem Mitsingtext („lieber Gent“).
- **Sticker** mit Gent als Karikatur (`gent-karikatur.webp`, von Gemini erzeugt, freigestellt), Kopf ragt über den Kreis.
- **Telemetrie** (live): Tage, Stunden, Runden und Kilometer in Monza (GT3-Runde 1:48, 5,793 km).
- **Restrunden bis zur 40**: Countdown bis 03.12.2029.
- **Mini-Game „Die 40 im Rückspiegel“** (Canvas, Draufsicht): Startampel, dann mit der #247 drei Spuren wechseln (über/unter das Auto tippen, ↑/↓, W/S), Verkehr ausweichen, frische Reifen bringen Vorsprung. Rekord in `localStorage`.
- **1989-Zeitleiste** (u. a. Monza-GP, Suzuka) und **Team-Radio-Glückwünsche** mit Kopieren-Knopf.

## Gestaltung

Renn-Look, kein Pastell: Carbon `#0f1114`/`#15181d` mit Karbon-Muster, Panels `#1d2127`, Signalgelb `#ffd400`, Curb-Rot `#e10600`, Weiß. Überschriften Russo One, Text Titillium Web. Geprüft auf 360, 420 und 1440 px.
