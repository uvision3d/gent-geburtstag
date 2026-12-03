# Hinweise für Claude Code

Projekt: Geburtstags-Webapp für Gent (37, geb. 03.12.1989). Alles steckt in `index.html` (HTML, CSS, ein `<script>`-Block in `{ … }`). Siehe README.md für die Funktionen. Schwesterprojekt: uvision3d/bjoern-geburtstag.

## Arbeitsweise des Nutzers

- Auf Deutsch antworten, kurz und direkt.
- Wenn etwas entfernt oder gelöscht werden soll: wirklich aus dem Code löschen, nicht nur ausblenden.
- Vor jedem Push testen: Handy (360–420 px) und Desktop, keine Konsolenfehler, kein seitliches Scrollen, keine unschönen Zeilenumbrüche.

## Vorgaben

- Renn-Look mit Carbon, Curb-Rot/Weiß, Signalgelb. **Kein Pastell.**
- Gent: GT3-Fan, fährt Simracing (vor allem ACC), Lieblingsstrecke Monza, Lieblingsauto M4 GT3, Startnummer 247. Keine Markenlogos zeichnen.
- Spiel ist bewusst „Die 40 im Rückspiegel“ (Autorennen statt Weglaufen).
- Ständchen nur über Startbildschirm/Knopf; nach dem Auspusten Jubel (ohne Rausch-Schicht), kein zweites Ständchen.
- Auspusten: Knopf 3 s, Mikrofon 1 s.

## Technik

- Torte: SVG + Canvas `#candles` (400×370), Startampel `#gantry` als HTML darüber.
- Spiel: Canvas `#game`, logische Höhe 300, 3 Spuren zwischen `ROAD_T` und `ROAD_B`. Pausiert außerhalb des Sichtfelds.
- `localStorage` nur in try/catch (Rekord `gent40best`).
