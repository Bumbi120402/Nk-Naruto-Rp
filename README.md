# NK – Naruto Roleplay · Website

Statische Website im Schwarz-Gelb-Design mit dem NK-Wappen. Sie läuft kostenlos auf **GitHub Pages** und braucht keinen Server und keinen Build-Schritt.

**Design:** tiefschwarze Nacht, Chakra-Gold aus dem Wappen, dunkle Felder mit Goldkante und NK-Siegel. Oben ist eine Kategorie-Leiste mit Icons, alle Kopfbereiche zeigen Konoha bei Nacht, auf der Startseite zündet beim ersten Besuch das Wappen und den Countdown als Briefbomben-Zettel. Leere Bereiche zeigen automatisch eine versiegelte Schriftrolle.

Die Schriften liegen direkt im Repo (`assets/fonts`), es werden also keine Google-Server geladen. Lizenz: SIL Open Font License (Anton, Bitter).

## Seiten (Kategorien oben im Menü)
| Datei | Inhalt |
|---|---|
| `index.html` | Start: Wappen, Countdown (sobald Datum steht), News, Leaks, Ninja des Monats, Dorf-Test |
| `news.html` | News (angepinnte oben) |
| `welt.html` | Welt: interaktive Karte, Dörfer (mit eigener Farbe), Clans, Zeitleiste |
| `wiki.html` | Wiki mit 72 Seiten in 10 Kategorien, Suche, Zurück/Weiter. Inhalte in `assets/js/wiki.js` |
| `regelwerk.html` | Regelwerk mit Paragraphen |
| `team.html` | Team nach Gruppen |
| `jutsu.html` | Jutsu-Datenbank mit Suche und Filtern (Element, Rang, Art) |
| `positionen.html` | Positionsliste: alle Posten in Konoha und Suna, live aus Google Sheets (Status Offen, Besetzt oder RP). Einstellung in `content.js` unter `positionen` |
| `faq.html` | Häufige Fragen |
| `dorftest.html` | Dorf-Test mit Ergebnis zum Teilen |
| `social.html` | Social Media: alle Kanäle (in `content.js` unter `socials`) |
| `impressum.html`, `datenschutz.html`, `nutzungsbedingungen.html` | Rechtliches, verlinkt in der Fußzeile. Angaben in `content.js` unter `impressum` und `legal` |
| `leaks.html` | Leaks (verlinkt von der Startseite) |

## Inhalte ändern – nur eine Datei
**Alle Texte stehen in `assets/js/content.js`.** Datei öffnen, Text ändern, speichern, hochladen. Fertig.

Im Moment sind alle Listen leer. Über jeder Liste steht als Kommentar ein Beispiel, wie ein Eintrag aussieht.
- `discord`: euer Discord-Invite-Link (ohne Link ist der Discord-Knopf ausgegraut)
- `release`: Release-Datum und Uhrzeit (ohne Datum steht auf dem Zettel „Datum folgt“)

Eine **neue Ankündigung** fügt ihr ganz oben bei `news:` ein:
```js
{ date: "2026-12-01", tag: "Update", title: "Titel", text: "Text …\n- Listenpunkt" },
```
Für einen **neuen Leak** mit Freischaltdatum tragt ihr bei `leaks:` ein:
```js
{ title: "Neuer Leak", image: "", unlock: "2026-12-10T18:00:00+01:00", text: "…" },
```
Bilder legt ihr in `assets/img/` ab und tragt den Pfad ein, z. B. `image: "assets/img/leak1.jpg"`.

Farben stehen oben in `assets/css/style.css` (`--gold`, `--tag`, `--seal` …).

## Extras
- **Positionsliste live:** Die Seite lädt die Tabelle direkt aus Google Sheets. In der Tabelle unter *Datei → Freigeben → Im Web veröffentlichen* veröffentlichen und in `content.js` bei `positionen.csv` den Link mit `pub?output=csv` eintragen. Die Seite erkennt die Abschnitte selbst: eine Titelzeile, darunter eine Kopfzeile, die mit „Dorf“ beginnt, dann die Einträge bis zur nächsten Leerzeile. Spalten: Dorf, Fraktion/Clan, Position, Rang, Status, Spieler. Google aktualisiert die veröffentlichte Version etwa alle 5 Minuten.
- **Suche:** Die Lupe oben (oder Strg+K bzw. „/“) durchsucht Wiki, Jutsu, Regelwerk, FAQ, News, Changelog, Karte und alle Seiten gleichzeitig. Neue Inhalte sind automatisch durchsuchbar.
- **Trailer:** liegt unter `assets/video/teaser.mp4`, das Vorschaubild unter `assets/img/teaser-poster.webp`.
- **Discord live:** In `content.js` bei `discordId` die Server-ID eintragen und in Discord unter *Servereinstellungen → Widget* das Widget aktivieren. Dann steht oben „xx online“.
- **Live-Besucher („X auf der Seite“):** Kostenloses Projekt auf supabase.com anlegen (Region: Frankfurt / eu-central-1). Unter *Project Settings → API* die Project-URL und den anon- bzw. publishable key kopieren und in `content.js` bei `live` eintragen. Unter *Realtime → Settings* muss der öffentliche Zugriff erlaubt sein (nicht „nur private Kanäle“). Die Datenschutzerklärung ergänzt sich dann automatisch.
- **Lore vorlesen:** Auf der Welt-Seite liest der Knopf „Lore anhören“ die gewählte Geschichte mit der Sprachausgabe des Browsers vor (beste deutsche Stimme wird automatisch gewählt). Wer eine eigene Aufnahme hat, trägt sie bei der Geschichte in `content.js` als `audio: "assets/audio/konoha.mp3"` ein, dann wird stattdessen die Datei abgespielt.
- **Ambient-Sound:** Der Lautsprecher-Knopf oben spielt einen eingebauten, ruhigen Klang (Wind und Zupfinstrument). Er startet nie von selbst. Eigene Musik: Datei z. B. nach `assets/audio/` legen und bei `music` eintragen.
- **Karte:** Ohne eigenes Bild wird eine eingebaute Karte gezeichnet. Eigene Karte: bei `map.image` eintragen und die Marker (x/y in Prozent) anpassen.
- **Dorf-Test:** Fragen und Ergebnisse stehen in `content.js` unter `dorftest`.

## Auf GitHub Pages veröffentlichen
1. Auf GitHub ein neues Repository anlegen, z. B. `nk-website`.
2. Den ganzen Ordner hochladen (*Add file → Upload files*) oder pushen.
3. *Settings → Pages → Source: Deploy from a branch → `main` / `(root)`* auswählen und speichern.
4. Nach 1–2 Minuten ist die Seite unter `https://DEINNAME.github.io/nk-website/` online.

Eigene Domain: Unter *Settings → Pages → Custom domain* die Domain eintragen und beim Domain-Anbieter einen CNAME-Eintrag auf `DEINNAME.github.io` setzen.

---
Fan-Projekt. Es ist nicht offiziell mit Naruto, Masashi Kishimoto, Shueisha oder Studio Pierrot verbunden.

## Nach einer Änderung
Damit niemand eine veraltete Version sieht, gibt es eine Versionsnummer. Sie steht in `version.json`, in jeder HTML-Datei als `<meta name="nk-version">` und hinter CSS/JS als `?v=…`. Erhöhst du sie überall auf denselben neuen Wert, lädt jeder Browser beim nächsten Besuch automatisch die neue Version, auch wenn er die alte Seite noch im Cache hat.
