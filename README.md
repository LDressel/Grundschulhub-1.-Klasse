# Grundschulhub 1. Klasse

Sammlung von Anwendungen für den Unterricht in der 1. Klasse (Whiteboard und Tablet).

**Startseite:** https://ldressel.github.io/Grundschulhub-1.-Klasse/

## Anwendungen
| Ordner | Fach | Inhalt |
|---|---|---|
| `rechenschiffchen/` | Mathematik | Plättchen legen in Fünferstruktur, Modus „Aufgabe finden“, Zahlenraum 10/20, QR-Code für die Kinder |
| Blitzblick (eigenes Repo) | Mathematik | Mengen blitzschnell erfassen |

## Neue Anwendung hinzufügen
1. Neuen Ordner anlegen (z. B. `zahlenhaus/`) mit einer `index.html`.
2. In der `index.html` im Hauptordner oben in der Liste `APPS` eine Zeile ergänzen:
   ```js
   { titel:'Zahlenhaus', link:'zahlenhaus/', fach:'mathe', bild:'🏠', text:'Kurze Beschreibung', tags:['Zerlegen'] },
   ```
   - `fach`: `mathe`, `deutsch`, `hsu`, `musik`, `kunst`, `sport` oder `religion`
   - `link`: Ordnername oder eine volle Adresse (`https://…`) für Anwendungen aus anderen Repos
   - `bald:true` zeigt eine „Kommt bald“-Kachel
3. Damit man zurück zur Übersicht kommt, den 🏠-Knopf (Link auf `../`) immer **oben links als erstes Element der Kopfzeile** einbauen, im gleichen Aussehen wie im Rechenschiffchen.

## GitHub Pages
Settings → Pages → Source: „Deploy from a branch“ → Branch `main`, Ordner `/ (root)`.
