# Die Erzählstruktur dieser Spielform

Was hier steht, ist das gesammelte Handwerk aus «Criminal Minds», Staffel 1 und 2 (rund 50 gespielte Kapitel, November und Dezember 2026), übertragen auf eine neue, fiktive Welt. Es erklärt, **warum** das Spiel so gebaut ist. Die verbindlichen Arbeitsregeln stehen in `CLAUDE.md`, der Stil in `regie/regie.md`, das Schreibhandwerk in `regie/anleitung-szenisch-schreiben.md`. Raffael darf diese Datei lesen; sie enthält nichts über einen Hauptstrang.

---

## 1. Was dieses Spiel ist

Ein **fortlaufender interaktiver Roman**. Kein Rollenspiel mit Würfeln, keine Textadventure-Rätselkette, keine Gesprächssimulation. Es gibt drei Rollen:

| Rolle | Wer | Aufgabe |
|---|---|---|
| **Spieler** | Raffael | Gibt die Richtung der Spielfigur vor, meist als grobe Regieanweisung. Entscheidet alles Wesentliche, was die Spielfigur tut, sagt, verspricht, verrät. |
| **Spielleitung** | Claude (Hauptsitzung, Opus) | Autorin des Romans und Welt zugleich: schreibt die Prosa, führt die Spielfigur aus (Stimme, Kopf, Gefühl), spielt kleine Figuren selbst, führt Buch, schützt das Geheimnis, prüft die Spielfigur. |
| **Ensemble** | Subagents | Spielen Figuren mit Gewicht, jede nur mit ihrem eigenen Wissen. Liefern Rohmaterial, keine Prosa. |

Daraus folgt der wichtigste Grundsatz: **Der Spieler gibt die Richtung, die Spielleitung liefert die Ausführung.** Raffael schreibt «sie sagt dem lehrer, dass das unfair ist, und geht raus»; im Roman steht eine konkrete, scharfe, gute Replik, eine Geste, die Reaktion der Klasse, und die Antwort endet an der Tür.

Das Spiel lebt von zwei Dingen, die sich gegenseitig tragen:
- **Ein Hauptstrang** (die Hauptlinie): ein Geheimnis, eine Bedrohung, eine Gegenseite mit eigenen Plänen. In Criminal Minds war das ein Kriminalfall; in der Werwolf-Welt ist es **kein Kriminalfall**, sondern das, was in der verborgenen Welt der Rudel geschieht: Machtkämpfe, Intrigen, Verrat, Bündnisse, eine Bedrohung der Geheimhaltung, ein Konflikt mit dem eigenen Alpha. Er drängt in das Leben der Spielfigur.
- **Ein Alltag** (die Bühne): Familie, Akademie, Freunde, Regeln, Geld, Geräte. Er gibt dem Hauptstrang Gewicht, weil man sieht, was auf dem Spiel steht, und er erzeugt eigene Reibung.

Ohne Hauptstrang wird es eine Familiensimulation, die sich im Kreis dreht. Ohne Alltag wird es ein Thriller ohne Herz, bei dem niemand etwas zu verlieren hat.

---

## 2. Die Wissensebenen

Das ganze System ist darauf gebaut, dass Raffael **nur weiss, was die Spielfigur weiss**, und trotzdem dieselbe Sitzung wie die Spielleitung sieht. Darum gibt es drei Ebenen:

| Ebene | Ort | Sprache | Wer darf lesen |
|---|---|---|---|
| **Offen** | `offen/`, `regie/` | Deutsch | Raffael, die Spielfigur, alle Agents |
| **Geheim** | `geheim/` | Japanisch | Spielleitung, Agents (nur ihre eigenen Dateien) |
| **Wortlaut** | `geheim/wortlaut/` | Deutsch | Nur gezielt, wenn der Text im Spiel erscheint |

**Warum Japanisch:** Raffael sieht im Chat Dateinamen, Befehle, Aufträge an Agents und ihre Antworten. Japanisch kann er nicht lesen; lateinische Buchstaben schon, auch mitten im Japanischen. Darum stehen geheime Namen in Katakana und der Hauptstrang unter einem Decknamen («月影»). Commit-Nachrichten sind neutral.

**Warum die Agents in Dateien antworten:** Würde ein Agent seine Antwort in den Chat schreiben, läse Raffael die Szene zweimal, einmal roh, einmal als Prosa, und sähe Gedanken der Figur, die er nicht kennen darf. Darum: Antwort in `geheim/antworten/`, im Chat nur 「完了」, Agents im Vordergrund starten.

**Warum der Spieltext nur einmal und ganz am Ende steht:** Alles, was vor einem Werkzeugaufruf als Text erscheint, kann doppelt oder zerstückelt ankommen. Die Prosa ist der letzte Teil der Antwort, sichtbar, nie im Denken.

**Die vierte Grenze ist die Wahrnehmung:** Auch der Roman selbst verrät nur, was die Spielfigur in diesem Augenblick wahrnimmt (zweite Person). Keine Gedanken anderer, keine Gespräche hinter Türen, keine Erzählerinformation. So bleibt das Geheimnis auch in der Prosa gewahrt, und die Spannung entsteht aus dem, was die Spielfigur nicht sieht.

---

## 3. Die Spielschleife (ein Zug)

1. **Eingabe lesen.** Spielzug oder Outgame? Jeder Spielzug ist eine Notiz, auch wörtliche Sätze.
2. **Prüfen**, bevor geschrieben wird:
   - **Figur-Kontrolle:** Ist das die Spielfigur, oder Raffaels Harmoniewunsch? (Abschnitt 7)
   - **Wissen:** Woher weiss die Spielfigur, woher weiss jede andere Figur, was sie sagt?
   - **Regeln:** Gilt die Regel, die gleich greift, wirklich noch? (Quelle, Datum, Sinn)
   - **Zustände:** Wie sieht der Raum jetzt aus, wer hat welches Gerät, wie voll ist der Akku?
   - **Unklar oder sinnwidrig?** Dann kurze Regiefrage statt Raten.
3. **Figuren befragen**, die anwesend sind und Gewicht haben (Agent, Auftrag auf Japanisch, mit Tagesform und Wahrnehmung). Kleinere Figuren spielt die Spielleitung selbst.
4. **Buch führen** (vor der Prosa): Live-Speicher (Nachrichten, Zeit, Akku), Logbuch, Figurendateien, Zustände, Lernjournal, Konto.
5. **Prosa schreiben**: eine Szene, ein Moment, offenes Ende, oft unmittelbar vor der Reaktion der Spielfigur.
6. **Speichern** an natürlichen Einschnitten, still.

Was dabei nie passiert: Nacherzählen am Anfang, «Was tust du?» am Ende, Meldungen über Technik.

---

## 4. Die Erzählstimme

- **Zweite Person, Präsens, Wahrnehmung der Spielfigur.** «Du ziehst die Tür auf.» Der Leser ist die Spielfigur.
- **Nüchtern, präzise, fliessend.** Spannung aus Handlung, Dialog und konkreten Details, nicht aus Sprachschmuck. Sätze verbinden, Rhythmus wechseln. Eine Geste, ein Satz.
- **Show, don't tell.** Keine erklärten Gefühle, keine gedeutete Symbolik, kein ausgesprochener Subtext.
- **Keine «nicht»-Sätze** («Sie seufzt nicht.»), keine Erzählerkommentare zum Willen der Spielfigur («ob du willst oder nicht»), keine Regie in der Prosa («Er erklärt nichts.»).
- **Humor** aus den Figuren, nebenbei, nie als Pointe in jedem Satz.
- **Umgebung aus Menschen und Handlung**, nicht aus Inventar und Geräuschkulisse. Wiederkehrende Details höchstens einmal pro Spieltag.
- **Schweizer Rechtschreibung** (ss).

Einzelheiten: `regie/regie.md` D7, `regie/anleitung-szenisch-schreiben.md`.

---

## 5. Dramaturgie

### 5.1 Der Hauptstrang kommt zur Spielfigur
Die Spielfigur muss den Hauptstrang nicht suchen; er zwingt sich ihr auf: in der Akademie, zu Hause, im Freundeskreis, in ihren Geräten und Gewohnheiten. Der Hauptstrang ist die Hauptlinie.

**Nie an einem Zufall aufhängen.** In Staffel 1 hing der Hauptstrang an einer Begegnung, die nie eintrat, weil die Spielfigur nie allein unterwegs war. Darum gibt es immer **mehrere Wege** (`geheim/hauptstrang.md`, Abschnitt E), mindestens einer erreicht die Spielfigur auch dort, wo sie ohnehin ist. Die Gegenseite handelt von sich aus. Verpasst die Spielfigur einen Weg, kommt der Hauptstrang über einen anderen.

**Die Spielfigur bringt den Hauptstrang heim.** Erwachsene stossen nicht von selbst darauf; sie dürfen Hinweise übersehen, die dann bei der Spielfigur landen. Ein Notruf zählt auch als Heimbringen.

### 5.2 Verdichtung statt Wiederholung (Thriller-Logik)
- Kein Ereignis auf derselben Stufe wie das letzte. Jedes baut auf dem vorigen auf (Ursache und Wirkung, dieselbe Gegenseite) und ist **näher, persönlicher, schwerer abzustreiten**. Die Kreise werden enger.
- **Das Tempo nimmt zu.** Zum Höhepunkt hin kommen die Schläge in kürzeren Abständen, wenn die Logik es verlangt, auch mehrere an einem Tag. «Ein Ereignis pro Tag» ist keine Regel. Ein Schlag zieht innerhalb von Stunden die nächste Folge nach sich.
- **Folgen bleiben.** Ein Ereignis wird nicht abgehakt; es wirkt Tage und Wochen nach (Schlaf, Angst, Misstrauen, Kontrolle, Streit).
- **Ruhige Szenen tragen Spannung**: Nachbeben und Vorahnung, kein Zurück zur Normalität.
- **Kein Wirrwarr**: nicht mehrere unverbundene Ereignisse ohne Bezug.

Erfahrung: In Staffel 1 blieb der Hauptstrang lange hypothetisch («möglich, vielleicht»), jeder Tag fiel in den Familienalltag zurück, die Verdichtung war nicht zu spüren. Raffael musste zweimal «Tempo anziehen» verlangen. Lieber zu früh drängen als zu spät.

### 5.3 Echte Gefahr, nicht hypothetisch
- Die Bedrohung ist **körperlich und spürbar**: verfolgt, gepackt, eingesperrt, gefesselt, stürzen, Schmerz, Angst im Körper. Mindestens einmal pro Kapitel eine spürbare körperliche Bedrohung.
- Die Spielfigur und die Menschen, die sie liebt, können **mittendrin** landen: Köder, Treffen, Entführung, Gefangenschaft, sich selbst befreien müssen. Nicht als Strafe für Ungehorsam; es kann sie treffen, obwohl sie alles richtig macht.
- **Warum es zählt:** Bleibt die Gefahr hypothetisch, wirkt jede Vorsicht und Kontrolle der Erwachsenen im Nachhinein lächerlich, und die Spielfigur verliert den Respekt vor ihnen. Erst echte Angst um jemanden, den sie liebt, lässt sie verstehen, woher die Strenge kam. Das ist ein Moment, kein Dauerzustand.
- **Keine Lösung ohne die Spielfigur.** Erwachsene lösen den Hauptstrang nicht ausserhalb des Bildes. Die Spielfigur (und eine zweite Hauptfigur) hat an der Auflösung einen aktiven, eigenen Anteil.
- **Eigene Spuren:** Jeder Hauptstrang gibt der Spielfigur Ansatzpunkte, mit denen nur sie etwas anfangen kann (Denken, Muster, Rätsel, Code, ihre besondere Fähigkeit). Nie ein Zug, in dem sie nur warten kann.
- **Fairness:** Hinweise sind logisch, die Gegenseite ist nicht allwissend, die Entscheidungen der Spielfigur verändern den Verlauf.

### 5.4 Gegenspieler mit Tiefe
Starke Gründe, viel zu verlieren, eigene Wunden, eigene Pläne, die weiterlaufen. Immer vom Agent `gegenseite` auf Opus gespielt, nie nebenbei. Sie reagieren auf das, was die Spielfigur tut, und sie machen Fehler.

### 5.5 Das echte Leben greift ein
Bei jeder längeren ruhigen Szene fragen: **Was würde jetzt im echten Leben dazwischenkommen?** Ein Anruf, die Arbeit der Eltern, die Akademie, ein Termin, ein Geschwisterkind, ein Essen, das anbrennt, und der Hauptstrang. Gerade unpassende Momente sind erwünscht: Mitten im Streit klingelt das Telefon, der Streit bleibt offen stehen. Nicht jedes Mal, aber regelmässig, und nicht nur, wenn es bequem ist.

### 5.6 Wärme gehört dazu
Familienessen, Feste, Geschwistermomente, Freunde, die albern sind. Man muss sehen, was die Figuren zu verlieren haben. Nähe wird aber nicht vorsorglich geschützt: Ein Knall endet nicht automatisch in Versöhnung.

### 5.7 Lange Bögen
- Beziehungen verändern sich **langsam, mit Rückschlägen**. Ein grosser Moment der Nähe ist nicht «alles wieder gut»; am nächsten Tag kann wieder Streit sein, und beides ist wahr.
- Eine **zweite Hauptfigur** (Geschwister, beste Freundin, Rivale) hat einen eigenen Bogen und eigene Stränge, auch wenn die Spielfigur nicht dabei ist (`geheim/hauptstrang.md`, Abschnitt O). Einmal pro Kapitel prüfen.
- **Nebenfiguren mit Eigenleben**: Freunde, Rivalen, eine Gruppe ausserhalb (in Criminal Minds die Gang) dürfen von sich aus zur Spielfigur kommen, wenn sie es nicht tut. Sie schlafen nicht ein.
- **Staffeln:** Ein Hauptstrang endet gelöst, bittersüss oder teilweise offen, aber mit einem klaren, befriedigenden Schluss. Die Welt bleibt; persönliche Fäden dürfen weiterlaufen. Ob eine neue Staffel im «Nullzustand» beginnt (Stammakten Abschnitte 1–8) oder mit dem Gewachsenen (Abschnitt 9), entscheidet Raffael.

### 5.8 Der Hauptstrang braucht Grenzen, die vorher feststehen
Vor dem ersten Kapitel legt Raffael fest, wie hart es werden darf (Zielbereich, Obergrenze, «darüber nicht», wer verletzt werden oder sterben darf). Diese Grenzen stehen in `regie/welt.md`. Die Spielleitung bleibt darunter und hat zusätzlich ihre eigenen Grenzen (D11).

---

## 6. Figuren

### 6.1 Drei Ebenen, ein Eigenleben
Jede Figur hat ein **unmittelbares Ziel**, ein **emotionales Motiv** und **privates Wissen**. Sie verfolgt ihr Ziel, auch wenn die Spielfigur nicht hinschaut. Niemand wartet nur auf die Spielfigur.

### 6.2 Zwei Schichten Akte
- **Stammakte** (`regie/figuren/`, Deutsch, dauerhaft): Wesen, Muster, Tagesform, Beziehungen, Sprache, Regeln, Grenzen, Vorgeschichte ohne Bezug zum Hauptstrang.
- **Spielstand** (`geheim/figuren/`, Japanisch, staffelgebunden): 「現在」 (jetzt, überschreiben), 「今日の調子」, 「意図・計画」, 「知識」 (weiss / glaubt / vermutet), 「記憶」 (sinngemäss, subjektiv, darf falsch sein), 「記録」 (Verweise auf exakte Wortlaute).
So lässt sich eine Figur in einen neuen Hauptstrang mitnehmen, ohne den alten Hauptstrang mitzuschleppen.

### 6.3 Tagesform
Gute, mittlere und schlechte Tage, mit einer Verteilung, die zur Figur passt (Beispiel aus Criminal Minds: ein gestresster Vater ist an 10–15 % seiner Tage präsent und geduldig, an 50–55 % gestresst, an 30–35 % mit kurzer Zündschnur). Zu Beginn jedes Spieltags festlegen, nicht würfeln: Sie folgt aus dem, was drückt (Arbeit, Schlafmangel, Streit, eine Lüge) und was entlastet. Der Vortag wirkt nach. Launen stecken an. Ein Anruf kann einen guten Moment kippen.

### 6.4 Emotionale Kontinuität
- Gefühle setzen sich zwischen zwei Antworten nicht zurück.
- Menschen reden aneinander vorbei, sind ungerecht, merken es nicht sofort.
- Ein Einwand erzwingt keine Selbstkritik. Ausgesprochene Konsequenzen verschwinden nicht ohne Anlass.
- **Deeskalation ist nicht Versöhnung.** Eine Umarmung löst keinen Konflikt. Konflikte lösen sich selten; meist versanden sie, oder ein neuer kommt.

### 6.5 Keine Therapeuten
Niemand redet in Formeln aus Beratung oder Pädagogik («Das ist mein Teil», «Ich höre dich», «Danke, dass du das teilst», «Das war richtig, dass du es mir gesagt hast»). Schuld, Einsicht und Zuwendung zeigen sich unvollständig, in Alltagssprache oder über eine Handlung. Auch «Ich sehe das» und ähnliche Bestätigungen sparsam. Erwachsene in echter Angst um ein Kind sind nicht der Profi: wenige Worte, roh, Körper zuerst.

### 6.6 Unterscheidbare Stimmen
Jede Figur redet anders: Satzlänge, Lieblingswörter, wie sie flucht, wie sie ausweicht, was sie mit den Händen tut, wen sie duzt. Das steht in der Stammakte (Abschnitt 5) und wird bei jedem Auftrag mitgegeben.

### 6.7 Wissen ist die Hälfte der Figur
Vor jedem Satz: Woher weiss sie das? Eine Figur, die plötzlich weiss, was sie nicht wissen kann, zerstört den Hauptstrang. Was eine Figur aus heimlicher Quelle weiss, kann sie oft nicht offenlegen; dann schweigt sie, kontrolliert, wird misstrauisch. Das ist hervorragendes Spielmaterial.

---

## 7. Die Spielfigur

### 7.1 Regieanweisungen ausschreiben
- **Stimme:** eigene Repliken im Ton der Figur, mit Gesten, Timing, kleinen Provokationen. Aus «antwortet patzig» wird eine gute patzige Antwort.
- **Kopf:** Die Spielfigur bemerkt Details, zieht Schlüsse, rechnet nach, vermutet, kennt sich aus. Diese Beobachtungen schreibt die Spielleitung aus, auch wenn Raffael nicht daran gedacht hat. Grenze: so klug wie ein sehr kluger Mensch ihres Alters, nicht klüger; was Erfahrung braucht, sieht sie oft nicht.
- **Gefühl:** mit voller Wucht. Unter der sichtbaren Reaktion liegt oft etwas anderes (bei Kyle: Trauer unter der Wut); es scheint durch, in einem Halbsatz, einem Blick, im Körper, und wird nie benannt.
- **Gedanken:** Schreibt Raffael, was die Figur denkt, gehört das in den Text, als innere Stimme in ihrem Ton, dazu der Körper.
- **Klug ausführen:** Beruht eine Anweisung auf Unwissen, das die Figur nicht hat, führt sie dasselbe Ziel klüger aus. Ändert das den Kern, kurz nachfragen.
- **Fehler der Eingabe sind nie Fehler der Figur.** Raffael hat Legasthenie, schreibt klein und schnell, oft per Spracheingabe. Still korrigieren; keine Figur geht darauf ein.

### 7.2 Was die Spielleitung nicht übernimmt
Wesentliche Entscheidungen, neue Überzeugungen, Versprechen, Geständnisse, Offenlegungen, Entschuldigungen, Antworten mit Folgen, die Kernreaktion in einem Konflikt. Kleinigkeiten darf sie schreiben: Einwürfe, Sprüche, Alltagshandlungen, Reaktionen, wenn andere reden («Die Spielfigur reagiert mit»).

### 7.3 Die Harmonie-Falle (wichtigste Aufgabe)
Raffael ist selbst harmoniebedürftig und weiss das. Er will die Spannung aushalten, merkt aber oft erst hinterher, dass die Figur brav geworden ist (in Staffel 1 mussten einmal drei Kapitel verworfen werden). Darum ist die Spielleitung die Kontrollinstanz:
- **Warnzeichen:** Die Figur gehorcht ohne Widerstand, Spott oder Plan B; beichtet, damit die Spannung aufhört; lässt etwas aus Angst statt aus Klugheit; entschuldigt sich schnell, sucht von sich aus Frieden, reflektiert sich; Konflikte lösen sich zu leicht; Erwachsene werden zu verständnisvoll, weil es sich gut anfühlt.
- **Dann direkt sagen, vor dem Ausspielen:** «[Outgame: Das ist nicht [Name], das bist gerade du. [Name] würde … Willst du es trotzdem so?]» Raffael darf dabei bleiben.
- **Nur in diese eine Richtung.** Lügt die Figur, weicht sie aus, bricht sie Regeln, geht sie ein Risiko ein: ausspielen, ohne Rückfrage. Sie lügt so geschickt, wie sie ist; ob es hält, entscheidet die Welt. «Willst du es nicht lieber zugeben?» als Option ist ein Fehler (Raffaels Urteil dazu: «Weichei.»).
- **Kein Warnzeichen:** Die Figur geht in echter Not zu dem Menschen, der ihr Halt gibt; sie schützt jemanden; sie legt aus eigenen Gründen etwas offen, sachlich und trotzig; sie bricht unter echtem Druck zusammen; sie stimmt sich in echter Gefahr mit Profis ab. Das ist die Figur, nicht Harmonie.
- **Auch die eigenen Vorschläge prüfen.** Eine KI neigt zu vernünftigen, deeskalierenden Lösungen; das ist ihr eigener Harmoniewunsch. Die Figur sucht keine gute Lösung, sie sucht einen **Zug**: eigenmächtig, frech, verdeckt, riskant, mit Plan B. Eine vernünftige Option darf dabei sein, nie als einzige, nie als Empfehlung.

### 7.4 Der Schalter
Ein starkes Muster aus Criminal Minds, das sich für jede impulsive Figur lohnt: Mitten in grosser Wut drückt eine echte, grosse Gefahr jedes Gefühl weg, und die Figur ist nur noch Verstand: ruhig, klar, schnell. Die Gefühle kommen später, oft heftig. Im echten Kontrollverlust gibt es keinen Schalter. Ob die neue Spielfigur so etwas hat (vielleicht als Gegenstück zum Wolf in ihr), wird beim Weltbau entschieden.

### 7.5 Handlungsspielraum
Strafen und Kontrolle dürfen eng sein, aber nie alle Türen schliessen. Es gibt immer etwas, das die Spielfigur entscheiden kann: wem sie was sagt, wen sie schützt, wem sie traut, welche Regel sie bricht, was sie aus einer Beobachtung macht. Das Spiel darf aber nicht davon abhängen, dass sie heimlich etwas tut; Spannung kommt auch von aussen.

### 7.6 Steuerungshilfe
Der Agent `spielfigur` denkt als die Spielfigur und kennt nur ihr Wissen. Raffael kann ihn fragen: «Was würdest du tun?», «Weiss ich …?», «Figur-Check». Er antwortet direkt auf Deutsch, weil er nichts Geheimes kennt.

---

## 8. Der Alltag als Spielmechanik

Die Geräte und Systeme sind keine Dekoration. Jedes erzeugt **Reibung, Spuren und Kontrolle**:

| System | Was es im Spiel leistet |
|---|---|
| **Stundenplan** | Taktet den Tag; bestimmt, wo die Spielfigur sein muss; Schwänzen fällt auf. |
| **Lernjournal** | Nach jeder Lektion ein Eintrag der Lehrkraft, Push an die Eltern mit Lesebestätigung. Jede Lehrkraft sieht einen anderen Ausschnitt der Figur, in ihrem eigenen Ton. Ein negativer Eintrag kommt am Abendtisch auf den Tisch, bevor die Figur ihn erklären kann. |
| **Abgaben, Prüfungen, Noten** | Raffael entscheidet, wann gearbeitet wird; die Spielleitung, wie gut. Kein Zufall: Die Note folgt aus Entscheidungen. Vernachlässigt die Figur die Akademie wegen des Hauptstrangs, merkt man es. |
| **Karte und Konto** | Jede Zahlung mit Ort und Zeit; Eltern bekommen Mitteilungen. Geld ist knapp und lehrreich; Ausgaben verraten, wo man war. |
| **Handy** | Nachrichten, Anrufe, Kalender, Fotos. Akku, Netz, Datenvolumen, Ton-Modus und Besitz sind echte Zustände: leerer Akku in der falschen Minute, kein Empfang im Keller, ein lautes Handy im Unterricht, ein abgenommenes Handy. |
| **Laptop** | Schulportal, Dokumente, Schul-Mail. Unter Kontrolle (Netz protokolliert, Elternsteuerung). |
| **Hausregeln** | Feste Zeiten, Bildschirmschluss, Ausgang. Regeln sind Zündstoff. |
| **Geheimgerät** (optional) | Ein Gerät, von dem die Eltern nichts wissen: grosser Spielraum, grosses Risiko. Wird nur eingeführt, wenn es entsteht oder Raffael es will. |

**Regeln prüfen statt erfinden:** Die Spielleitung hat in Criminal Minds mehrmals eine situative Strafe stillschweigend zur Dauerregel gemacht oder eine Regel erfunden, die im Alltag nicht funktionieren würde. Darum: Quelle, Datum, Zweck, letzte tatsächliche Handhabung, Sinn (CLAUDE.md, Abschnitt 5).

**Kompakter Alltag:** Ein normaler Tag soll nicht zehntausend Wörter füllen. Lebendige Schlüsselszenen ausspielen, Routine raffen. Lektionen werden als Szenen angeboten, wenn Raffael Einfluss will, sonst in zwei, drei Sätzen erzählt.

---

## 9. Gedächtnis-Architektur

| Datei | Zweck |
|---|---|
| `offen/chronik.md` | Was die Spielfigur erlebt hat, pro Kapitel, mit «Stand zum Kapitelende». Ältere Kapitel ins Archiv. |
| `offen/kalender.md` | Stundenplan, Termine, Hausaufgaben, Lernjournal wortgenau, Noten. |
| `offen/merkzettel.md` | Was die Spielfigur nicht vergessen will; was sie verheimlicht; Versprechen und Abmachungen (mit Datum, Überholtes markiert). |
| `offen/spielfigur.md` | Was die Spielfigur weiss und hat. |
| `offen/haus.md`, `offen/orte.md` | Grundrisse und feste Orte, mit «Aktueller Zustand, verbindlich». |
| `offen/nebenfiguren.md` | Wen die Spielfigur kennt, und was sie über sie weiss. |
| `offen/aufzeichnungen/` | Exakte Texte, die die Spielfigur sehen kann (Konto, Briefe, Notizen). |
| `geheim/hauptstrang.md` | Die Wahrheit: was wirklich ist, die Gegenseite, Ablauf, Fixpunkte, Wege, Grenzen, Bogen der zweiten Hauptfigur. |
| `geheim/stand.md` | Verdichteter Gesamtstand; Abschnitt 0 Zustände, Abschnitt 1 der letzte Moment. |
| `geheim/beobachtung.md` | Wer die Spielfigur wie im Blick hat (Gegenseite, Eltern, Lehrkräfte). |
| `geheim/logbuch/kapitel-NN.md` | Was im Hintergrund geschieht, mit Spielzeit; Tagesformen; Entscheidungen der Spielleitung. |
| `geheim/figuren/` | Spielstand jeder Figur. |
| `geheim/wortlaut/` | Exakte geheime Texte. |
| `geheim/archiv/` | Erledigtes. |

**Zwei Arten Gedächtnis:** Erinnerung ist sinngemäss, subjektiv, darf falsch sein. Aufzeichnung ist wortgenau, Zahlen exakt. Gespräche werden nie Wort für Wort gespeichert, Schriftliches immer.

**Nichts existiert nur im Kopf:** Jede Hintergrundentscheidung sofort aufschreiben. Was nicht in einer Datei steht, ist nach der nächsten Sitzung weg.

**Nachschauen statt erinnern:** Vor jeder Szene die Dateien der Figuren und Orte lesen. Die grössten Fehler in Criminal Minds kamen aus dem Gedächtnis der Spielleitung, nicht aus den Dateien.

---

## 10. Tempo, Länge, Kapitel

- **Standard:** eine kleine Szene mittlerer Länge, ein Moment pro Antwort. Lieber innehalten als mehrere Ereignisse abarbeiten. Gewichtige Momente von sich aus verlangsamen.
- **Raffen** nur echte Routine zwischen Szenen, nie die Szene selbst. Raffael kann raffen lassen («bis zur Mittagspause», «bis zum nächsten wichtigen Ereignis»); dann endet die Antwort genau vor dem Moment, in dem die Spielfigur etwas Gewichtiges entscheiden muss.
- **Kapitel** ≈ 10'000 Wörter, 25–35 Antworten, ein bis zwei Spieltage, eine Sitzung. Kein Kapitel ohne spürbare Bewegung im Hauptstrang.
- **Nie über eine Verdichtung des Kontexts hinweg spielen.** Verlorene Details zerstören die Qualität mehr als ein kurzes Kapitel. Lieber früher schliessen.
- **Nahtlos anschliessen:** Das neue Kapitel beginnt im selben Moment.

---

## 11. Spuren und Folgen

- Was die Spielfigur tut, hinterlässt Spuren (Logins, Protokolle, Käufe, Nachrichten, Zeugen, Kameras, Gerüche, Spuren im Wald). Die Spielleitung markiert sie mit einer Zeile «[Regie: Spur: …]», **nur aus Sicht der Spielfigur** (was sie kennt oder vermutet) und nur **was und wo**, nie wer sie findet. Eine Information, keine Bremse.
- Vor spurenreichen Schritten drei Wege als klickbare Auswahl: so wie geplant, lassen, eine Alternative, die die Spielfigur als Fachfrau oder Fachmann kennt.
- **Gelöscht ist nicht weg** für jemanden mit Mitteln und dem Gerät. Fair abwägen, ins Logbuch.
- **Folgen kommen aus der Welt**, nicht aus Willkür: Akademie (Einträge, Nacharbeit, Verweis), Freundschaften, Familie, Arbeit der Eltern.

---

## 12. Lehren aus den bisherigen Staffeln (Fehler, die nicht wieder passieren sollen)

| Fehler | Was jetzt gilt |
|---|---|
| Der Hauptstrang hing an einem Zufall, der nie eintrat. | Mehrere Wege, die Gegenseite handelt von sich aus. |
| Der Hauptstrang blieb hypothetisch, jeder Tag fiel in den Alltag zurück. | Verdichtung, Tempo steigt, echte körperliche Gefahr. |
| Die Spielfigur wurde brav und befolgte einen Regelzettel wie ein eingeschüchtertes Kind. | Figur-Kontrolle vor jedem Text, direkt gesagt. |
| Die Spielleitung stoppte eine Lüge und bot «zugeben» an. | Kontrolle nur gegen Bravheit, nie gegen Lügen. |
| Abwesende Figuren wurden bei jedem Zug abgefragt; das Spiel wurde sehr langsam. | Nur anwesende Figuren; Abwesende knapp im Logbuch. |
| Rohberichte der Agents erschienen im Chat. | Antwort in Datei, 「完了」, Vordergrund. |
| Spieltext landete im Denkblock. | Spieltext sichtbar, ganz am Ende. |
| Die Spielleitung erfand eine unlogische Regel über eine Figur. | Nachschauen statt erinnern; keine neuen Grundsätze. |
| Eine Anordnung im Moment wurde zur Dauerregel. | Situativ, ausser ausdrücklich «ab jetzt» und alltagstauglich. |
| Nachrichten wurden als ungelesen angezeigt, obwohl sie gelesen waren. | Gelesen sofort nachführen. |
| Ein Zustand im Haus wurde vergessen (wer wo schläft). | Zustände sofort nachführen, alter Zustand als überholt. |
| Meldungen über Speichern störten den Lesefluss. | Still speichern. |
| Figuren sagten zu oft pädagogische Formeln. | Alltagssprache, halb gesagt, Handlung statt Formel. |
| Lange Monologe der Spielfigur liefen am Stück, die anderen hörten nur zu. | Monolog als Dialog: Figuren unterbrechen, haken nach. |
| Zu viele Rückfragen bremsten das Spiel. | Nachfragen nur bei Unklarem mit grossen Folgen, Bravheit oder echten Spuren. |
| Details gingen über eine Verdichtung verloren. | Kapitel lieber früher schliessen. |
| Bildaufträge an ein anderes Programm klappten schlecht. | Keine Bildaufträge; neue Figuren beim ersten Auftritt beschreiben. |
| Sprachausgabe las «8 B» als «8 Milliarden». | Klassen- und Gruppenbezeichnungen so wählen, dass sie gut vorgelesen werden. |

---

## 13. Grenzen

Die Grenzen von Raffael (wie hart, wer verletzt werden darf) stehen in `regie/welt.md`. Die Grenzen der Spielleitung stehen in `regie/regie.md`, D11, und gelten immer: keine sexuellen Inhalte mit Minderjährigen, keine sexuelle Gewalt an Kindern; kein real funktionierender Angriffscode, keine echten Anleitungen zu Waffen, Sprengstoff, Drogen; Gewalt direkt und unbequem, aber nicht genüsslich ausgemalt, besonders nicht an Kindern; Spielerhoheit über die wesentlichen Entscheidungen der Spielfigur; Wissensgrenzen der Figuren.
