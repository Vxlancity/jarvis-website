# JARVIS – Projektseite

Statische Website für das JARVIS-Projekt. Sie zeigt den ehrlichen Zwischenstand: **Beta 0.1 ist in Arbeit und kann bisher nur lesen.**

Die Seite ist eine einzelne HTML-Datei mit einer CSS-Datei. Kein Build, keine Fremdpakete, keine Schriften von außen, keine Tracker, keine Cookies.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | Alle Texte und Abschnitte der Seite |
| `styles.css` | Gestaltung: Papier-Look, Warnstreifen, Statuszettel, responsive Regeln |
| `favicon.svg` | Kleines J als Symbol |

## Lokal ansehen

`index.html` doppelt anklicken reicht. Alternativ ein kleiner Server:

```bash
git clone https://github.com/Vxlancity/jarvis-website.git
cd jarvis-website
python3 -m http.server 8080
```

Dann `http://127.0.0.1:8080` im Browser öffnen.

## Inhalt ändern

Alle Texte stehen direkt in `index.html`. Der aktuelle Stand ist an mehreren Stellen genannt (Kopfzeile, Statuszettel, Hinweis, Verlauf, Fußzeile). Wenn sich der Stand von JARVIS ändert, bitte alle diese Stellen anpassen:

- Version und Datum im Statuszettel und unter der Überschrift
- Abschnitt **Stand der Arbeit** (Läuft schon / In Arbeit / Geplant)
- Abschnitt **Was Beta 0.1 schon kann** und **Was Beta 0.1 nicht kann**
- Eintrag im **Verlauf**

## Gestaltung

Bewusst kein dunkles Gradienten-Design, keine leuchtenden Schaltflächen, keine erfundenen Zahlen. Stattdessen: Papierfarbe, harte Kanten, ein gelber Marker, ein Warnstreifen oben und ein leicht schiefer Statuszettel. Damit sieht die Seite nach einer Baustelle aus – so wie JARVIS gerade ist.

## Veröffentlichen

Die Seite ist statisch und läuft auf jedem Webspace, bei jedem Static-Hosting oder über GitHub Pages (dafür muss das Repo öffentlich sein oder Pages freigeschaltet werden).
