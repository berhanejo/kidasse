# Kidasse Wort für Wort (offline)

Eine Web-App zum Mitlesen der äthiopischen Liturgie (Kidasse), die auch ohne Internet funktioniert.
Jede Folie zeigt Ge'ez (gelb), Amharisch (weiß) und darunter die deutsche Übersetzung.

## Funktionen

- **Wort antippen:** Das Wort und die passenden deutschen Wörter werden hervorgehoben. Eine Karte zeigt Bedeutung und Erklärung.
- **Korrigieren:** Bedeutung und Erklärung lassen sich bearbeiten. Die Änderungen werden im Browser gespeichert (`localStorage`).
- **Lautschrift** ein- und ausblenden.
- **Zu einer Folie springen** über die Foliennummer.
- **Offline nutzbar:** Ein Service Worker speichert die App nach dem ersten Aufruf im Cache.

## Dateien

| Datei                  | Zweck                                                 |
|------------------------|-------------------------------------------------------|
| `index.html`           | Die ganze App (Texte, Schrift, Styles und Skript)     |
| `sw.js`                | Service Worker für den Offline-Betrieb                |
| `manifest.webmanifest` | App-Name, Farben, Icons (zum Installieren als App)    |
| `icon-192.png`, `icon-512.png` | App-Icons                                     |

## Starten

`index.html` lässt sich direkt im Browser öffnen. Offline-Betrieb und Installation als App
funktionieren aber nur, wenn die Seite über `http://` oder `https://` ausgeliefert wird, z. B. lokal:

```bash
python3 -m http.server 8000
```

Danach im Browser `http://localhost:8000` öffnen.

## Als App installieren

Die Seite über HTTPS hosten (z. B. GitHub Pages oder Netlify), auf dem Handy öffnen und
„Zum Startbildschirm hinzufügen“ wählen. Danach läuft sie auch ohne Internet.

## Hinweis

Eigene Korrekturen liegen nur im Browser des jeweiligen Geräts. Wer Browserdaten löscht, verliert sie.
