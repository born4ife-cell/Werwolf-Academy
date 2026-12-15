# Oberflächen: Handy, zweites Handy, Laptop, Planer, Konto, Lernjournal

Spielerlesbar. Funktionen und Datenformat der Handy-Seite (`offen/handy/index.html`). Die Arbeitsregeln stehen in `CLAUDE.md` 6b; hier steht das Wie. Die Seite stammt aus «Criminal Minds» und ist technisch fertig; vor dem ersten Kapitel werden nur Namen und Beschriftungen an die Welt angepasst (`offen/handy/LIESMICH.md`).

## 1. Was Raffael sieht

**Umschalter oben:** Handy · zweites Handy · Laptop · Planer.

**Handy (Smartphone der Spielfigur):**
- **Statusleiste:** Uhrzeit (Spielzeit), Ton-Symbol (antippen: laut / Vibration / lautlos), Empfang (Balken, WLAN-Name), Akku (antippen: Kabel an/ab).
- **Nachrichten:** Chats mit Profilbildern, Gruppen, Lesebestätigungen (graue/blaue Haken), Raffael kann selbst schreiben. Nachrichten ohne Netz bekommen ein Uhr-Symbol.
- **Anrufe:** eingehender Anruf mit Name, Bild, Annehmen und Ablehnen; ausgehende Anrufe starten.
- **Kalender** mit Farben je Person (Spielfigur, Geschwister, gemeinsam, Eltern).
- **Lernjournal** mit Lesebestätigungen der Eltern.
- **Aufgaben, Projekte, Stundenplan.**
- **E-Mail.**
- **Konto:** Karte, Stand, Buchungen.
- **Einstellungen:** Netz und WLAN, Datenvolumen, Ton, Bildschirmzeit der Eltern.
- **Gesperrt**, wenn die Spielfigur das Handy nicht hat («Dein Handy hat gerade …») oder es nicht griffbereit ist («Das Handy steckt im Rucksack»), oder während der Bildschirmzeit-Sperre (nur Anrufe an die Eltern).

**Zweites Handy** (Geschwister oder Freund): eigene Kontakte und Chats; die Chats mit der Spielfigur und die Familiengruppe werden gespiegelt. Gesperrt, ausser es wird der Spielfigur gezeigt oder geliehen.

**Geheimgerät** (optional, im Code «DC-Handy»): eigene Kontakte, Chats, Foren, anonymer Briefkasten, verschlüsselte Cloud, VPN, Wallet und Markt. Ein getarnter Ping ohne Inhalt erscheint auf dem normalen Handy, wenn dort etwas eingeht. Gibt es keins, zeigt die Seite nichts davon (`status/besitz.dc = {gibt:false}`).

**Laptop (Schulportal der Akademie):** fester Rahmen (Kopfzeile, Portal-Kopf, Seitenmenü, Fusszeile), nur der Inhalt scrollt; passt sich der Bildschirmgrösse an, auf dem Handy wird das Menü zur Leiste oben.
- Übersicht (heute, morgen, nächste Abgaben, neueste Lernjournal-Einträge), Stundenplan, Kalender, Aufgaben (mit «Lernzeit»: Aufgabe wählen, Dauer, wo und wie), Abgaben mit Entwurf, Einschätzung der Spielfigur, Korrektur und Anmerkungen, Prüfungen (Prüfungsmodus sperrt alles andere), Noten (mit Lesehilfe als Schweizer Note), Dokumente, Schul-Mail.

**Planer:** Stundenplan, Kalender, Aufgaben, Abgaben, Prüfungen, Lernjournal, **immer** zugänglich, auch ohne Handy oder Laptop, weil die Spielfigur das im Kopf hat.

## 2. Zwei Datenquellen

1. **`offen/handy/daten.json`** (im Repository, Agent `handy`, danach neu veröffentlichen): `jetzt`, `kontakte`, `chats` (Vorgeschichte), `mails`, `kalender`, `hausaufgaben`, `lernjournal` (Vorgeschichte), `konto`, `anrufe`, `benachrichtigungen`, `stundenplan`, `projekte`, `laptop` (`dokumente`, `mails`, `noten`, `klasse`, `adresse`), `jack` (zweites Handy, technischer Feldname), `dc` (Geheimgerät), `hintergrund`, `ich_bild`, `geloescht_archiv`. Ein leeres Grundgerüst mit allen Feldern liegt bereit.
2. **Live-Speicher** (Datenbank der Seite; die Spielleitung schreibt selbst, sofort sichtbar):

| Sammlung / Dokument | Inhalt |
|---|---|
| `nachrichten` | ein Dokument pro Nachricht: `{geraet: "normal"\|"dc"\|"jack", mit, von: "ich"\|<id>, datum, uhrzeit, text, original?, status: "neu"\|"zugestellt", gelesen, offline?, ts}`. Sonderfälle für `mit`: `briefkasten`, `forum-<name>`. |
| `anrufe` | `{geraet, mit, richtung: "aus", status: "waehlt"\|"angenommen"\|"besetzt"\|"abgelehnt"\|"beendet", datum, uhrzeit, dauer, ts}` |
| `status/anruf` | eingehender Anruf `{mit, geraet, status: "klingelt"\|"angenommen"\|"abgelehnt"\|"keiner"}` |
| `status/gelesen` | `{"normal:<id>": n, "dc:<id>": n}` = Anzahl gesehener Nachrichten im Chat (Vorgeschichte mitgezählt) |
| `status/besitz` | `{normal: {kyle: bool, bei, seit, zugriff, ort}, dc: {gibt?, …}, jack: {kyle: bool, bei}, laptop: {…}}` (Feldname `kyle` ist technisch fest = «die Spielfigur hat es») |
| `status/akku` | `{normal: {prozent, laedt, geaendert}, dc: {…}, jack: {…}, laptop: {…}}` |
| `status/netz` | `{normal: {balken: 0–4, wlan, wlan_name, ort}, dc: {…}, laptop: {wlan, wlan_name}}` |
| `status/daten` | `{normal: {monat, limit_mb, verbraucht_mb}, dc: {…}}` |
| `status/modus` | `{normal: "laut"\|"vibration"\|"lautlos", dc: "lautlos", jack: …}` |
| `status/sperre` | `{normal: {aktiv, von, bis, grund}}` |
| `status/zeit` | `{datum, uhrzeit}` (Spielzeit) |
| `lernjournal` | neue Einträge `{datum, uhrzeit, fach, lehrkraft, text, gelesen: {mom, dad}, neu: true}` |
| `arbeit` | Lernzeiten aus dem Laptop `{typ: "arbeiten"\|"abgeben", fach, aufgabe, abgabe_id, dauer_min, notiz, datum, uhrzeit, status: "neu"\|"erledigt", ergebnis, ts}` |
| `abgaben` | `{fach, titel, lehrkraft, frist, status: "offen"\|"entwurf"\|"abgegeben"\|"verspaetet"\|"korrigiert"\|"fehlt", text, woerter, fortschritt, einschaetzung: {prozent, text}, abgegeben_am, note, prozent, kommentar, anmerkungen: [{stelle, text}], korrigiert_am, eltern_gesehen: {mom, dad}, gesehen}` |
| `pruefungen` | `{fach, titel, lehrkraft, datum, von, bis, dauer_min, status: "geplant"\|"laeuft"\|"abgegeben"\|"korrigiert", fragen: [{nr, frage, punkte, antwort, erreicht, kommentar}], punkte, max, note, prozent, kommentar}` |
| `btc` | Buchungen des Geheimgeräts (falls es eins gibt) `{datum, uhrzeit, typ, text, gegen, btc}` |

## 3. Zustände (Regeln der Welt für Geräte)

**Akku** (einziger gültiger Stand ist der Live-Speicher): etwa 5 % pro Stunde bei normaler Nutzung, 10–20 % bei Dauernutzung (Navigation, Video, langes Telefonieren), nachts im Standby etwa 1 % pro Stunde. Laden etwa 1 % pro Minute bis 80 %, danach langsamer (gut 30 Minuten für die letzten 20 %). Ab 15 % rot, bei 0 % aus, Nachrichten kommen erst nach dem Laden. Steckt Raffael das Kabel an, prüft die Spielleitung, ob das in der Szene geht.

**Netz:** Abo mit Mobilfunk, wo es Empfang gibt, auch zugleich mit WLAN. Kaum oder kein Netz: Keller, Höhlen, tiefer Wald, abgelegene Orte, Fahrstuhl (in einer Werwolfwelt wichtig: Nächte im Wald!). Ohne Netz kommt nichts an; eigene Nachrichten tragen `offline: true` und werden erst bei Empfang zugestellt. Bei jedem Ortswechsel nachführen.

**Datenvolumen** zählt nur ohne WLAN: Nachrichten kaum, Fotos ein paar MB, Video/Navigation 50–150 MB pro Stunde. Aufgebraucht: nur noch WLAN, Anrufe, SMS. Am Monatsersten zurück auf 0.

**Ton-Modus** entscheidet, ob die Spielfigur etwas bemerkt: laut hören alle in der Nähe (auch Lehrkräfte, Eltern, und Werwölfe aus grösserer Entfernung, je nach `regie/welt.md`); Vibration nur am Körper; lautlos erst beim Draufschauen. Hausregeln zu lautlos und Abheben stehen in `regie/welt.md`.

**Besitz:** sofort nachführen, wenn jemand der Spielfigur ein Gerät abnimmt, sie es zurückbekommt, liegen lässt, verliert, wegsteckt oder hervorholt.

**Bildschirmzeit:** Die Eltern können über ihre App eine Sperre setzen (Strafe, Kontrolle). Das Geheimgerät kennen sie nicht.

**Selbstlöschende Chats** (`loeschen_min` am Kontakt): Die Seite blendet ältere Nachrichten aus; im Hintergrund bleiben sie gespeichert (für Forensik).

**Gelöscht ist nicht weg:** Wer das Gerät mit forensischen Mitteln in die Hand bekommt, kann normal Gelöschtes oft wiederfinden; gründliches, bewusstes Löschen lässt kaum etwas übrig; ein verschlüsseltes Geheimgerät ist ohne Mithilfe kaum zu knacken; die andere Seite des Chats hat ihre eigene Kopie. Je länger her, desto weniger. Gefunden wird nur, was gespeichert ist.

## 4. Konto und Karte
- `offen/aufzeichnungen/konto.md` ist die exakte Buchhaltung: Datum, Uhrzeit, Ort, Betrag, neuer Stand. Dazu das Feld `konto` in `daten.json`.
- Nur tatsächliche Ausgaben. Taschengeld und Extrageld nach `regie/welt.md`.
- Wer Mitteilungen mit Ort und Art bekommt, kann daraus Schlüsse ziehen (Spielmaterial). Eine gesperrte Karte merkt die Spielfigur an der abgelehnten Zahlung.

## 5. Sprache
Alle Nachrichten deutsch, auch wenn in der Welt jemand anders schreibt (Original in `original`). Nicknames, Plattform- und Produktnamen bleiben. Nachrichten der Spielfigur korrekt geschrieben, locker im Ton.
