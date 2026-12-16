<div align="center">

# 🚧 JARVIS · Projektseite

**Die Seite zum JARVIS-Projekt. Papier-Look statt KI-Optik. Überall steht klar: Beta 0.1 ist in Arbeit und kann bisher nur lesen.**

Made by [Vxlancity](https://github.com/Vxlancity).

[![Status](https://img.shields.io/badge/status-in%20Arbeit-orange)](#-grenzen)
[![Stack](https://img.shields.io/badge/stack-HTML%20%2F%20CSS-1f6feb)](#-dateien)
[![Build](https://img.shields.io/badge/build-keine%20Fremdpakete-2ea44f)](#-dateien)

[Was die Seite zeigt](#-was-die-seite-zeigt) · [Dateien](#-dateien) · [Lokal ansehen](#-lokal-ansehen) · [Texte anpassen](#-texte-anpassen) · [Online stellen](#-online-stellen) · [Grenzen](#-grenzen) · [Hilfe](#-hilfe)

</div>

> [!IMPORTANT]
> Die Seite ist eine **Baustelle**. JARVIS ist **Beta 0.1** und kann bisher nur lesen. Jeder Abschnitt der Seite sagt das klar.

> [!NOTE]
> Eine einzelne HTML-Datei mit einer CSS-Datei. Kein Build, kein JavaScript, keine Fremdpakete, keine Schriftarten von außen, keine Tracker, keine Cookies.

## 📄 Was die Seite zeigt

| Abschnitt | Inhalt |
|---|---|
| Kopf | Warnstreifen oben, Überschrift mit „In Arbeit“-Badge |
| Statuszettel | Schief angehefteter Zettel mit Version und Datum |
| Stand der Arbeit | Läuft schon / In Arbeit / Geplant |
| Was Beta 0.1 schon kann | Was heute funktioniert |
| Was Beta 0.1 nicht kann | Klare Liste der fehlenden Funktionen |
| Technik in kurz | Stack, Fakten und Beispielausgabe des Update-Screens |
| KI-Modelle und Mindestanforderungen | Empfohlene Modelle mit RAM und freiem Speicher (GGUF, eigene Engine auf Basis von llama.cpp) |
| Verlauf | Bisherige Schritte des Projekts |
| Fußzeile | „Baustelle“ und Stand |

## 📁 Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Alle Texte und Abschnitte der Seite |
| `styles.css` | Gestaltung: Papier-Look, Warnstreifen, Statuszettel, responsive Regeln |
| `favicon.svg` | Kleines J als Symbol |

## ▶️ Lokal ansehen

`index.html` doppelt anklicken reicht. Alternativ ein kleiner Server:

```bash
git clone https://github.com/Vxlancity/jarvis-website.git
cd jarvis-website
python3 -m http.server 8080
```

Danach `http://127.0.0.1:8080` im Browser öffnen.

## ✏️ Texte anpassen

Alle Texte stehen direkt in `index.html`. Der aktuelle Stand ist an mehreren Stellen genannt (Kopfzeile, Statuszettel, Hinweis, Verlauf, Fußzeile). Wenn sich der Stand von JARVIS ändert, bitte alle diese Stellen anpassen:

- Version und Datum im Statuszettel und unter der Überschrift
- Abschnitt **Stand der Arbeit** (Läuft schon / In Arbeit / Geplant)
- Abschnitt **Was Beta 0.1 schon kann** und **Was Beta 0.1 nicht kann**
- Abschnitt **KI-Modelle und Mindestanforderungen**, wenn sich Modelle oder Werte ändern
- Eintrag im **Verlauf**

## 🌐 Online stellen

Die Seite ist statisch und läuft auf jedem Webserver, bei jedem Static-Hosting oder über GitHub Pages (dafür muss das Repo öffentlich sein oder Pages freigeschaltet werden).

## ⚠️ Grenzen

- **In Arbeit.** JARVIS ist Beta 0.1 und kann bisher nur lesen. Die Seite zeigt keinen Live-Status, alle Texte sind von Hand gepflegt.
- **Kein Build.** Kein npm, kein Bundler, keine Abhängigkeiten.
- **Nur statisch.** Kein Kontaktformular, kein Login, keine Datenbank.
- **Repo privat.** GitHub Pages braucht ein öffentliches Repo oder freigeschaltete Pages.

## ✅ Getestet

- Dateien im Repo per Tree geprüft. Es gibt nichts zu bauen.
- Die Seite im Browser anzusehen steht noch aus, weil der lokale Rechner nicht erreichbar war.

## 💬 Hilfe

Fehler oder Textwünsche → Issue in diesem Repo oder direkt melden.

## 📜 Lizenz

Der Code dieser Seite steht unter der **JARVIS-Lizenz 1.0**, siehe [`LICENSE`](LICENSE). Kurz gesagt: Nur Vxlancity und ausgewählte Personen dürfen am Projekt arbeiten. Pull Requests sind erlaubt. Das Projekt darf nicht für eigene Zwecke geändert und nicht vermarktet werden.

<div align="center">

<sub>Baustelle. JARVIS ist Beta 0.1 und kann bisher nur lesen.</sub>

</div>
