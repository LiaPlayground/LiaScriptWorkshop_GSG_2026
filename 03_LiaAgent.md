<!--
author:   Sebastian Zug
version:  1.0.0
language: de
narrator: Deutsch Female

comment:  Teil 3 des LiaScript-Workshops am Geschwister-Scholl-Gymnasium Freiberg:
          Der LiaAgent erweitert einen bestehenden Kurs – und die Klasse
          prüft kritisch, was die KI daraus macht.
-->

# Teil 3: Der LiaAgent

<!---
Regie (nur für die Lehrenden, wird nicht angezeigt): Der genaue Ablauf steht in
REGIE.md. Kurz: Demo im Ordner liaagent_demo/ mit vorbereitetem Journal
(cp journal_vorbereitet.md journal.md), live nur "Einheit anlegen". Die Gruppen
melden sich danach über LiaLMS (lms/start.sh) als Lernende an. Schwerpunkt:
Logik des Kurses und Bedienbarkeit, Feedback mündlich.
Keine Namen oder persönlichen Daten in den Chat.
--->

--{{0}}--
Zum Schluss schauen wir uns an, wie künstliche Intelligenz beim Schreiben von
Kursen helfen kann – und warum man ihr nicht blind vertrauen sollte.

**Kann eine KI unseren Kurs besser machen?**

Das wollen wir heute ehrlich herausfinden – gemeinsam mit Herrn Lommatzsch.
Ihr seid dabei nicht Publikum, sondern **Testerinnen und Tester**.

1. Wir geben dem LiaAgent einen **fertigen Kurs**.
2. Der Agent **plant** mit uns und **schreibt** neue Folien.
3. Ihr **probiert** das Ergebnis aus – mit einem KI-Lernbegleiter.

## Vom Chat zum Agenten

--{{0}}--
Einen Chat mit einer KI kennt ihr. Ein Agent kann mehr: Er benutzt Werkzeuge,
prüft sein eigenes Ergebnis und arbeitet in mehreren Schritten.

**Ein Chat** antwortet auf eine Frage – aus dem, was die KI „im Kopf“ hat:

``` ascii
 +--------+     Frage      +------+     Antwort     +--------+
 | Mensch | -------------> |  KI  | --------------> | Mensch |
 +--------+                +------+                 +--------+
```

**Ein Agent** bekommt ein Ziel und arbeitet in einer Schleife. Er benutzt
Werkzeuge: Dateien lesen, Code ausführen, die Vorschau anschauen …

``` ascii
 +--------+   Ziel   +----------+   benutzt   +-----------+
 | Mensch | -------> |  Agent   | ----------> | Werkzeuge |
 +--------+          +----------+             +-----------+
      ^                |      ^                     |
      |   Rückfrage    |      |     Ergebnis        |
      +----------------+      +---------------------+
```

{{1}}
> Der Agent **fragt nach**, wenn ihm etwas fehlt – und ihr entscheidet.
> Das nennt man **„Human in the Loop“**: Der Mensch bleibt in der Schleife.

## Ein Team aus Agenten

--{{0}}--
Der LiaAgent ist kein einzelner Chat, sondern ein kleines Team. Jedes
Teammitglied hat eine eigene Aufgabe – fast wie in einer Redaktion.

Der **LiaAgent** von André Dietrich (TU Bergakademie Freiberg) ist ein
kleines Team:

| Agent              | Aufgabe                                                   |
| ------------------ | --------------------------------------------------------- |
| 🎓 **Teaching**    | plant den Kurs: Lernziele, Ablauf, Folien                 |
| 🎨 **Artist**      | kümmert sich um Aussehen, Farben und Bilder               |
| 🛠️ **Development** | baut Templates und Code                                   |
| 🧑‍🎓 **Learner**     | spielt eine Lernende und testet den Kurs aus ihrer Sicht |

Alles, was das Team beschließt, steht in einem gemeinsamen **Tagebuch**
(`journal.md`) – auch das ist wieder ein LiaScript-Kurs.

## Live-Demo: Die KI verbessert einen Kurs

--{{0}}--
Jetzt probieren wir es aus. Wir geben dem Agenten einen kurzen Kurs über
Weihnachten. Er soll ihn erweitern – und wir entscheiden mit.

Unser Startkurs ist absichtlich dünn: vier Folien, ein Quiz.

``` ascii
 Startkurs                         nach der KI
+------------------------+        +------------------------+
| Kerze      ✓ Quiz      |        | Kerze      ✓ Quiz      |
| Lichterkette  (1 Satz) | -----> | Lichterkette  ???      |
| Wunderkerzen  (1 Satz) |        | Wunderkerzen  ???      |
| Plätzchen     (1 Satz) |        | Plätzchen     ???      |
+------------------------+        +------------------------+
```

**Eure Rolle:**

- 🙋 Wenn der Agent eine **Rückfrage** stellt, stimmt ihr ab.
- 👀 Beobachtet: **Was** ändert er? **Wie lange** braucht er?
- 🧭 Achtet auf den **Aufbau**: Passt die Reihenfolge? Hält er sich an den Plan?

**Vorher kurz schätzen:** Wird das Ergebnis besser als unser eigener Kurs? 🤔

## Der Lernbegleiter

--{{0}}--
Der Agent kann nicht nur schreiben, er kann auch beim Lernen begleiten. Dann
spielt er eine Person, die zum Thema passt, und hilft, wenn man im Quiz einen
Fehler macht.

Der Agent kann auch die **andere Seite** spielen: einen **Lernbegleiter**.

- Er schlüpft in eine Rolle, zum Beispiel eine Forscherin, die zum Thema passt.
- Er sieht, auf welcher Folie ihr seid.
- Wenn ihr im Quiz danebenliegt, **hilft er weiter** – ohne die Lösung zu verraten.

{{1}}
> ⚠️ **Ehrlich gesagt:** Der Lernbegleiter läuft auf Herrn Zugs Laptop – ihr
> meldet euch über den Link im Pad an. Ein normal veröffentlichter Kurs hat
> keinen Chat.

## Wer sieht eure Daten?

Die KI läuft heute **nur auf dem Laptop von Herrn Zug** – ihr installiert
nichts und braucht kein Konto.

- Gebt im Chat **keine Namen** und **keine persönlichen Daten** ein.
- Alles, was ihr eintippt, geht an einen KI-Anbieter im Internet.
- Genau solche Fragen gehören zu unserer Untersuchung: **Was darf man in der
  Schule mit KI machen – und was nicht?**

## Aufgabe 5: Den KI-Kurs ausprobieren

--{{0}}--
Jetzt seid ihr die Lernenden. Meldet euch an, geht den Kurs mit dem
Lernbegleiter durch und achtet darauf, ob der Kurs gut aufgebaut ist und ob
man gut damit arbeiten kann.

Meldet euch über den **Link im Pad** an (Zugang auf eurem Gruppenzettel) und
geht den Kurs zu zweit durch – als wärt ihr in der 8. Klasse.

**Achtet auf zwei Dinge:**

- [ ] **Logik des Kurses:** Ist die Reihenfolge sinnvoll? Baut eine Folie auf
      der vorigen auf? Passen Quiz und Simulation zur Erklärung davor?
- [ ] **Bedienbarkeit:** Findet ihr euch zurecht? Funktionieren Simulation und
      Periodensystem? Hilft euch der **Lernbegleiter** – oder stört er?

Macht ruhig absichtlich einen Fehler im Quiz: Was macht der Lernbegleiter dann?

## Eignet sich das für die Schule?

--{{0}}--
Das ist die Frage, die wir gemeinsam mit Herrn Lommatzsch untersuchen. Eure
Meinung zählt – ihr habt die Werkzeuge heute selbst ausprobiert.

Das untersuchen wir **gemeinsam mit Herrn Lommatzsch** – und eure Meinung
zählt.

**Kurze Runde:**

- War der Kurs der KI **logisch aufgebaut**? Was würdet ihr umstellen?
- Wie **leicht** ließ er sich bedienen – mit und ohne Lernbegleiter?
- Würdet ihr mit so einem **Lernbegleiter** lernen wollen? Wofür ja, wofür nicht?
- Was müsste passieren, damit ihr ihm im Unterricht **vertraut**?
