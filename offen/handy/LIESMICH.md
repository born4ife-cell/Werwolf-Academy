# Handy-Seite: an die Welt anpassen

`index.html` ist die fertige Seite aus «Criminal Minds» (Handy, zweites Handy, Geheimgerät, Laptop mit Schulportal, Planer, Live-Speicher). Sie enthält **keine Spielinhalte**, aber einige fest eingetragene Namen und Beschriftungen. Bei der Vorbereitung (CLAUDE.md 0b) ersetzt die Spielleitung sie, ohne die Technik zu ändern:

| Suchen | Ersetzen durch |
|---|---|
| `Kyle Hotchner`, `Kyle` (Anzeigetexte, z. B. «Wie lange arbeitet Kyle daran?», «Guten Morgen, Kyle», «Kyles Planer») | Name der Spielfigur |
| `Jack` (Anzeigetexte zum zweiten Handy, Legende im Kalender) | Name der zweiten Hauptfigur |
| `Covenant Ridge Academy` | Name der Akademie |
| `Frühlingssemester 2017` | Semester/Jahr der Welt |
| `Mom`, `Dad` (Lesebestätigungen, Anrufknöpfe, Hinweise) | Anrede der Eltern/Bezugspersonen |
| `DC-Handy` / `DC` (Anzeigetexte) | Name des Geheimgeräts, falls es eins gibt |
| Hinweise mit «in der Küche, während Mom kocht · in der Mensa …» | passende Beispiele der Welt |
| Währung in Konto und Mensa | Währung aus `regie/welt.md` |

**Nicht ändern** (technische Schlüssel, die Seite und Live-Speicher brauchen): CSS-Variablen wie `--kyle`, `--jack`; Datenfelder `jack`, `dc`, `kyle` in `status/besitz`, `mom`/`dad` in `gelesen`; Sammlungsnamen (`nachrichten`, `anrufe`, `status/...`, `lernjournal`, `arbeit`, `abgaben`, `pruefungen`, `btc`).

Danach: `daten.json` füllen (Agent `handy`; Grundgerüst mit allen Feldern liegt bereit), Seite mit `publish_files` veröffentlichen, Adresse in CLAUDE.md 6b eintragen, Live-Speicher setzen.

Bilder: Kontaktbilder klein in `bilder/`, gross (512×512 WebP) in `bilder/gross/`, Felder `bild` und `gross` im Kontakt.

## Für William (Spielerfestlegung 15.12.2026)
- **Normales Handy** zu Beginn: ein uraltes Handy von Magnus. Nur Anrufe an Magnus, SMS, Lernjournal; sonst nichts. Bei der Vorbereitung die Handy-Seite entsprechend einschränken (keine Apps ausser Telefon, SMS, Lernjournal; altes Aussehen).
- **Geheimgerät** (Feld `dc`): ein nicht zurückverfolgbares Handy, das William über Rileys Kontakt kaufen kann. Beim Start `status/besitz.dc = {gibt:false}`, bis er es im Spiel kauft.
- **Konto:** Von Magnus zu Beginn kein Geld. Das Konto auf der Handy-Seite zeigt darum zunächst nichts (oder wird für Liliths Karten genutzt, sobald William sie im Spiel einsetzt). Liliths Bargeld und Kreditkarten führt William heimlich, exakt in `offen/aufzeichnungen/konto.md` (Bargeldbestand und jede Kartenbuchung).
