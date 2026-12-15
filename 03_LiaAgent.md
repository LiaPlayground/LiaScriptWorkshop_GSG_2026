<!--
author:   Sebastian Zug
version:  1.1.0
language: de
narrator: Deutsch Female

comment:  Teil 3 des LiaScript-Workshops am Geschwister-Scholl-Gymnasium Freiberg:
          KI in zwei Rollen – mit Lehrenden als Autorenunterstützung und mit
          Lernenden als adaptiver Lernhelfer.
-->

# Teil 3: KI im Kurs – zwei Rollen

<!---
Regie (nur für die Lehrenden, wird nicht angezeigt): Der genaue Ablauf steht in
REGIE.md. Phase 1: Demo im Ordner liaagent_demo/ mit vorbereitetem Journal
(cp journal_vorbereitet.md journal.md), live nur "Einheit anlegen".
Phase 2: Die Gruppen melden sich über LiaLMS (lms/start.sh) als Lernende an.
Schwerpunkt: Logik des Kurses und Bedienbarkeit, Feedback mündlich.
Keine Namen oder persönlichen Daten in den Chat.
--->

--{{0}}--
Im letzten Teil schauen wir uns an, wie künstliche Intelligenz in einem Kurs
mitarbeiten kann. Sie kann zwei ganz verschiedene Rollen haben: Mit der
Lehrkraft schreibt sie den Kurs, mit den Lernenden lernt sie.

**Die KI kann in einem Kurs zwei ganz verschiedene Rollen spielen:**

``` ascii
        Phase 1                                 Phase 2
  KI + Lehrkraft                          KI + Lernende
+----------------------------+          +----------------------------+
| Autorenunterstützung       |          | adaptiver Lernhelfer       |
|                            |  Kurs    |                            |
| plant, schreibt, prüft     | -------> | begleitet, gibt Tipps,     |
| – die Lehrkraft entscheidet|          | passt sich euch an         |
+----------------------------+          +----------------------------+
```

Wir probieren **beide** aus – und ihr seid die **Testerinnen und Tester**,
gemeinsam mit Herrn Lommatzsch.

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
> Der Agent **fragt nach**, wenn ihm etwas fehlt – und der Mensch entscheidet.
> Das nennt man **„Human in the Loop“**: Der Mensch bleibt in der Schleife.

# Phase 1: KI + Lehrkraft – Autorenunterstützung

--{{0}}--
In der ersten Phase arbeitet die KI mit der Lehrkraft zusammen. Sie hilft beim
Planen und Schreiben eines Kurses. Entscheiden tut aber immer die Lehrkraft.

**Die KI als Autorenunterstützung:** Sie hilft der Lehrkraft beim Planen und
Schreiben eines Kurses.

- Sie **fragt nach**: Zielgruppe, Zeit, Lernziele.
- Sie **plant**: Gliederung, Ablauf jeder Folie, passende Templates.
- Sie **schreibt** Folien, Quizze und Simulationen.
- Sie **prüft** ihr Ergebnis – auch aus der Sicht der Lernenden.

{{1}}
> 🧑‍🏫 **Die Lehrkraft bleibt Autorin.** Ohne ihre Bestätigung ändert die KI
> nichts an Plan und Material.

## Ein Team aus Agenten

--{{0}}--
Der LiaAgent ist kein einzelner Chat, sondern ein kleines Team. Jedes
Teammitglied hat eine eigene Aufgabe – fast wie in einer Redaktion.

Der **LiaAgent** von André Dietrich (TU Bergakademie Freiberg) ist ein
kleines Team:

| Agent              | Aufgabe                                                    |
| ------------------ | ---------------------------------------------------------- |
| 🎓 **Teaching**    | plant den Kurs: Lernziele, Ablauf, Folien                  |
| 🎨 **Artist**      | kümmert sich um Aussehen, Farben und Bilder                |
| 🛠️ **Development** | baut Templates und Code                                    |
| 🧑‍🎓 **Learner**     | spielt eine Lernende und testet den Kurs aus ihrer Sicht  |

Alles, was das Team beschließt, steht in einem gemeinsamen **Tagebuch**
(`journal.md`) – auch das ist wieder ein LiaScript-Kurs.

## Der Plan steht schon

--{{0}}--
Die Planung haben wir vorher mit dem Agenten erledigt. Schaut euch an, was
dabei herausgekommen ist.

Die Planung haben wir **vorher** mit dem Agenten gemacht. Im Tagebuch steht:

- **Zielgruppe:** 8. Klasse, etwa 15 Minuten, allein am Laptop oder Tablet
- **Drei Themen:** Kerze, Lichterkette, Wunderkerze – Plätzchen fliegt raus
- **Ablauf jeder Folie:** Einstiegsfrage → kurze Erklärung → Ausprobieren →
  Selbstkontrolle mit Rückmeldung
- **Bausteine:** Schaltungs-Simulation und Periodensystem

{{1}}
> 🔍 **Die KI hat dabei selbst Probleme bemerkt:** Im Kurs stand „Klasse 11“
> statt 8. Klasse – und ihr Begleiter Michael Faraday starb 1867, zwei Jahre
> **vor** dem Periodensystem. Ihre Lösung: Faraday tritt als neugieriger
> Zeitreisender auf.

## Live-Demo: Die KI schreibt den Kurs

--{{0}}--
Jetzt schreibt der Agent den Kurs nach diesem Plan. Wir schauen zu und
entscheiden mit, wenn er fragt.

Unser Startkurs ist absichtlich dünn. Jetzt schreibt der Agent ihn nach dem
Plan neu:

``` ascii
 Startkurs                         nach der KI
+------------------------+        +------------------------+
| Kerze      ✓ Quiz      |        | Kerze         ???      |
| Lichterkette  (1 Satz) | -----> | Lichterkette  ???      |
| Wunderkerzen  (1 Satz) |        | Wunderkerze   ???      |
| Plätzchen     (1 Satz) |        |                        |
+------------------------+        +------------------------+
```

**Eure Rolle:**

- 🙋 Wenn der Agent eine **Rückfrage** stellt, stimmt ihr ab.
- 👀 Beobachtet: **Was** ändert er? **Wie lange** braucht er?
- 🧭 Achtet auf den **Aufbau**: Passt die Reihenfolge? Hält er sich an den Plan?

# Phase 2: KI + Lernende – adaptiver Lernhelfer

--{{0}}--
In der zweiten Phase wechselt die KI die Seite. Jetzt arbeitet sie nicht mit
der Lehrkraft, sondern mit euch, den Lernenden. Sie begleitet euch durch den
Kurs und passt ihre Hilfe an das an, was ihr gerade tut.

Jetzt wechselt die KI die Seite: Sie arbeitet **mit euch, den Lernenden**.

``` ascii
 +-----------+   ihr löst Quiz,   +-------------+
 | Lernende  | -----------------> | Lernhelfer  |
 |           |  fragt, probiert   |   (KI)      |
 |           | <----------------- |             |
 +-----------+  Tipp, Erklärung,  +-------------+
                passende Hilfe           |
                                         | „braucht Hilfe“
                                         v
                                  +-------------+
                                  |  Lehrkraft  |
                                  +-------------+
```

{{1}}
> **Adaptiv** heißt: Die Hilfe richtet sich nach dem, was **ihr** gerade tut –
> nicht nach einem festen Plan.

## Der Lernhelfer

--{{0}}--
Der Lernhelfer sieht, auf welcher Folie ihr seid und wie es euch im Quiz
geht. Wenn ihr hängt, bietet er von sich aus Hilfe an, ohne die Lösung zu
verraten.

So passt sich der Lernhelfer an euch an:

- Ihr wählt eine **historische Lehrperson**, die euch begleitet.
- Er sieht, **auf welcher Folie** ihr seid.
- Liegt ihr bei einem Quiz **dreimal daneben**, bietet er **von sich aus einen
  Tipp** an – ohne die Lösung zu verraten.
- Ihr könnt ihn **jederzeit fragen** – so oft und so einfach, wie ihr wollt.
- Die Lehrkraft sieht, **wer gerade Hilfe braucht**, und kann dazukommen.

{{1}}
> ⚠️ **Ehrlich gesagt:** Der Lernhelfer läuft auf Herrn Zugs Laptop – ihr
> meldet euch über den Link im [Pad](https://yopad.eu/p/LiaScriptTutorial_Dez2026) an. Ein normal veröffentlichter Kurs hat
> keinen Chat.

## Wer sieht eure Daten?

Die KI läuft heute **nur auf dem Laptop von Herrn Zug** – ihr installiert
nichts und braucht kein Konto.

- Gebt im Chat **keine Namen** und **keine persönlichen Daten** ein.
- Alles, was ihr eintippt, geht an einen KI-Anbieter im Internet.
- Die Lehrkraft kann eure Chats **mitlesen** – so wie sie im Unterricht
  über die Schulter schauen kann.
- Genau solche Fragen gehören zu unserer Untersuchung: **Was darf man in der
  Schule mit KI machen – und was nicht?**

## Aufgabe 5: Mit dem Lernhelfer lernen

--{{0}}--
Jetzt seid ihr die Lernenden. Meldet euch an, geht den Kurs mit dem
Lernhelfer durch und achtet darauf, ob der Kurs gut aufgebaut ist und ob man
gut damit arbeiten kann.

Meldet euch über den **Link im [Pad](https://yopad.eu/p/LiaScriptTutorial_Dez2026)** an (Zugang auf eurem Gruppenzettel) und
geht den Kurs zu zweit durch – als wärt ihr in der 8. Klasse. Ihr bekommt eine
ausgebaute Fassung, nach demselben Plan vorbereitet, mit Simulation und
Periodensystem.

**Achtet auf zwei Dinge:**

- [ ] **Logik des Kurses:** Ist die Reihenfolge sinnvoll? Baut eine Folie auf
      der vorigen auf? Passen Quiz und Simulation zur Erklärung davor?
- [ ] **Bedienbarkeit:** Findet ihr euch zurecht? Funktionieren Simulation und
      Periodensystem? Hilft euch der **Lernhelfer** – oder stört er?

Macht ruhig **absichtlich Fehler** im Quiz: Wie reagiert der Lernhelfer?

# Eignet sich das für die Schule?

--{{0}}--
Das ist die Frage, die wir gemeinsam mit Herrn Lommatzsch untersuchen. Eure
Meinung zählt – ihr habt beide Rollen der KI heute selbst erlebt.

Das untersuchen wir **gemeinsam mit Herrn Lommatzsch** – und eure Meinung
zählt.

**Phase 1 – KI als Autorenunterstützung**

- War der Kurs der KI **logisch aufgebaut**? Was würdet ihr umstellen?
- Würdet ihr selbst mit so einem Agenten **ein Referat** vorbereiten?

**Phase 2 – KI als adaptiver Lernhelfer**

- Wie **leicht** ließ sich der Kurs bedienen – mit und ohne Lernhelfer?
- Hat euch der Lernhelfer **wirklich geholfen**? Wofür ja, wofür nicht?
- Was müsste passieren, damit ihr ihm im Unterricht **vertraut**?
