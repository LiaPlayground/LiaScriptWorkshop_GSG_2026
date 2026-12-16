<!--
author:   Sebastian Zug (TU Bergakademie Freiberg), Martin Lommatzsch (Geschwister-Scholl-Gymnasium Freiberg)
version:  1.2.0
language: de
narrator: Deutsch Female

comment:  LiaScript-Workshop für die 11. Klasse am Geschwister-Scholl-Gymnasium Freiberg:
          interaktive Lernkurse aus einfachem Text schreiben – LiveEditor,
          Templates und der LiaAgent. Ein gemeinsames Experiment mit
          Martin Lommatzsch: Wie gut eignen sich die Werkzeuge für die Schule?
          Dauer: 120 Minuten.
-->

# Bau dir deinen Kurs doch selbst!

--{{0}}--
Willkommen zum LiaScript-Workshop! In den nächsten zwei Stunden baut ihr euren
eigenen interaktiven Lernkurs – nur aus einfachem Text. Und ihr helft uns
herauszufinden, ob sich diese Werkzeuge für die Schule eignen.

<div style="border-top: 1px solid rgba(128,128,128,.4); border-bottom: 1px solid rgba(128,128,128,.4); padding: 1.2rem 0; margin: 1rem 0;">

<div style="font-size: 1.3em; font-weight: 600;">Erstellung interaktiver Lernmaterialien mit LiaScript</div>
<div style="margin-top: .3rem; opacity: .7;">16.12.2026 · 14:00 – 16:00 Uhr · Raum A203</div>

<div style="display: flex; flex-wrap: wrap; gap: 2.5rem; margin-top: 1.2rem;">
<div>
<div style="font-weight: 600;">Martin Lommatzsch</div>
<div style="opacity: .7;">Geschwister-Scholl-Gymnasium Freiberg</div>
</div>
<div>
<div style="font-weight: 600;">Prof. Dr. Sebastian Zug</div>
<div style="opacity: .7;">TU Bergakademie Freiberg</div>
</div>
</div>

</div>

<section style="display: flex; flex-wrap: wrap; gap: 1.5rem; align-items: center; margin-top: 1.2rem;">
<div style="flex: 1 1 18rem;">

**Was brauchst du?**

- einen Laptop oder ein Tablet mit Browser (am besten Chrome, Edge oder Firefox)
- euren **Spickzettel** (Papier)
- eine Partnerin oder einen Partner – ihr arbeitet zu zweit

**Alle Links für heute:** [yopad.eu/p/LiaScriptTutorial_Dez2026](https://yopad.eu/p/LiaScriptTutorial_Dez2026)

</div>
<div style="flex: 0 0 auto;">

[qr-code](https://yopad.eu/p/LiaScriptTutorial_Dez2026)

</div>
</section>


## Ein gemeinsames Experiment

--{{0}}--
Dieser Workshop ist mehr als eine Vorführung. Gemeinsam mit Herrn Lommatzsch
untersuchen wir, wie gut sich LiaScript und die KI-Werkzeuge für die Schule
eignen. Ihr seid dabei unsere Testerinnen und Tester.

Dieser Workshop ist **kein klassisches Tutorial**, sondern ein Experiment.

Gemeinsam mit **Herrn Lommatzsch** untersuchen wir:

1. Kann man mit dem **LiveEditor** in kurzer Zeit einen guten Kurs schreiben?
2. Welche **Templates** sind attraktive Unterstützungen für Lehrkräfte?
3. Hilft eine **KI wie der LiaAgent** – oder macht sie mehr Arbeit, als sie
   abnimmt?

{{1}}
> 🔬 **Ihr seid die Testerinnen und Tester.** Am Ende jedes Teils sprechen wir
> kurz darüber. Sagt ehrlich, was nervt und was gut ist – genau das wollen
> wir wissen.

## Ablauf

| Zeit          | Was passiert?                                                       |
| ------------- | ------------------------------------------------------------------- |
| 0 – 10 min    | Was ist LiaScript? Unser Experiment                                 |
| 10 – 45 min   | [**Teil 1:** Schreiben im LiveEditor](https://liascript.github.io/course/?https://raw.githubusercontent.com/LiaPlayground/LiaScriptWorkshop_GSG_2026/main/01_LiveEditor.md)             |
| 45 – 50 min   | ☕ Pause                                                             |
| 50 – 80 min   | [**Teil 2:** Templates – Musik, Physik, Chemie …](https://liascript.github.io/course/?https://raw.githubusercontent.com/LiaPlayground/LiaScriptWorkshop_GSG_2026/main/02_Templates.md) |
| 80 – 100 min  | [**Teil 3:** KI im Kurs – zwei Rollen](https://liascript.github.io/course/?https://raw.githubusercontent.com/LiaPlayground/LiaScriptWorkshop_GSG_2026/main/03_LiaAgent.md)        |
| 100 – 115 min | Ihr präsentiert eure Kurse                                          |
| 115 – 120 min | Speichern, mitnehmen, Feedback                                      |

**Unser roter Faden:** 🎄 **Weihnachten – wissenschaftlich betrachtet.** Jede
Gruppe wählt einen Aspekt und baut ihn Schritt für Schritt aus.

## Was ist LiaScript?

--{{0}}--
LiaScript übersetzt einfachen Text in einen interaktiven Kurs. Ihr schreibt,
was ihr zeigen wollt – LiaScript macht daraus Folien, Quizze und mehr.

LiaScript macht aus **einfachem Text** einen **interaktiven Kurs**:

``` ascii
+-------------------------+                 +--------------------------+
| Hauptstadt?             |                 |  Hauptstadt?             |
|                         |   LiaScript     |                          |
| - [( )] Leipzig         | --------------> |  ○ Leipzig               |
| - [(X)] Dresden         |                 |  ● Dresden     [Prüfen]  |
+-------------------------+                 +--------------------------+
   "Das tippt ihr"                             "Das sehen andere"
```

- **Kein Programmieren nötig** – die Regeln passen auf einen Spickzettel.
- **Läuft in jedem Browser**, auch auf dem Handy.
- **Drei Ansichten:** als Lehrbuch zum Lesen, als Folien oder als Präsentation
  mit Vorlesestimme. Probiert es oben rechts beim Buch-Symbol 📖 aus!

## SchulLia: LiaScript für die Schule

--{{0}}--
Herr Lommatzsch und MINT-the-GAP sammeln auf SchulLia alles, was Lehrkräfte
für LiaScript in der Schule brauchen: fertige Kurse, eine Aufgabensammlung,
Templates für den Unterricht und ein CheatSheet. Daran messen wir heute auch
unsere Untersuchung.

**SchulLia** sammelt LiaScript speziell für den Unterricht – von Herrn
Lommatzsch und MINT-the-GAP:

<section style="display: flex; flex-wrap: wrap; gap: 1.5rem; align-items: center;">
<div style="flex: 1 1 22rem;">

| Was?                    | Wo?                                                              |
| ----------------------- | ---------------------------------------------------------------- |
| Startseite              | [schullia.github.io](https://schullia.github.io/)                                       |
| Fertige Kurse           | [SchulLia → Kurse](https://schullia.github.io/kurse/)                                   |
| Aufgabensammlung        | [MINT-the-GAP Aufgabensammlung](https://mint-the-gap.github.io/Aufgabensammlung/)                            |
| Templates für die Schule | [SchulLia → Tutorials & Demos](https://schullia.github.io/templates/)                  |
| CheatSheet zum Drucken  | [CheatSheet (PDF)](https://raw.githubusercontent.com/MLomma/Fortbildung26/main/cheatsheet.pdf)                                         |
| Bedienung kennenlernen  | [Erkundungskurs](https://liascript.github.io/course/?https://raw.githubusercontent.com/MLomma/Fortbildung26/refs/heads/main/Erkunden.md)                                           |

</div>
<div style="flex: 0 0 auto;">

[qr-code](https://schullia.github.io/)

</div>
</section>

{{1}}
> 🔬 **Unsere Leitfrage für heute:** Was müsste SchulLia bieten, damit Lehrkräfte
> und Schüler wirklich damit arbeiten? Achtet in allen drei Teilen darauf.

# Teil 1: Schreiben im LiveEditor

--{{0}}--
Im ersten Teil schreibt ihr zu zweit euren eigenen Mini-Kurs: Folien, ein Bild,
Quizze und eine Animation.

**Ihr schreibt euren ersten Kurs – zu zweit, mit dem Spickzettel.**

- Den **LiveEditor** mit [unserer Vorlage](https://liascript.github.io/LiveEditor/?/show/file/https://raw.githubusercontent.com/LiaPlayground/LiaScriptWorkshop_GSG_2026/main/vorlage.md) öffnen – keine Installation, kein Konto
- **Aufgabe 1:** Folien, Text und ein Bild
- **Aufgabe 2:** drei Arten von Quizzen
- **Aufgabe 3:** Einblenden und Vorlesen

![Der LiveEditor: oben wird geschrieben, unten erscheint der fertige Kurs](img/liveeditor.png)

👉 **[Zu den Materialien von Teil 1](https://liascript.github.io/course/?https://raw.githubusercontent.com/LiaPlayground/LiaScriptWorkshop_GSG_2026/main/01_LiveEditor.md)**

# Teil 2: Templates

--{{0}}--
Im zweiten Teil bekommt euer Kurs neue Fähigkeiten: Noten, Stromkreise,
Chemie, Diagramme oder Python.

**Templates geben LiaScript neue Fähigkeiten** – mit einer einzigen Zeile:

````markdown
import: https://raw.githubusercontent.com/LiaTemplates/ABCjs/main/README.md
````

| Euer Aspekt                   | Template                      |
| ----------------------------- | ----------------------------- |
| 🎵 Weihnachtslieder           | Noten schreiben und abspielen |
| 💡 Die Lichterkette           | Stromkreise bauen             |
| ✨ Wunderkerzen               | Periodensystem, Chemie-Labor  |
| 🍪 Plätzchen backen           | Diagramme zeichnen            |
| 📅 Wie viele Tage noch?       | Python ausführen              |

- **Aufgabe 4:** ein Template in den eigenen Kurs einbauen

👉 **[Zu den Materialien von Teil 2](https://liascript.github.io/course/?https://raw.githubusercontent.com/LiaPlayground/LiaScriptWorkshop_GSG_2026/main/02_Templates.md)**

# Teil 3: KI im Kurs – zwei Rollen

--{{0}}--
Im dritten Teil erlebt ihr die KI in zwei Rollen: zuerst mit der Lehrkraft beim
Schreiben eines Kurses, dann mit euch beim Lernen.

**Die KI kann in einem Kurs zwei ganz verschiedene Rollen spielen:**

| Phase | Wer arbeitet mit der KI? | Rolle der KI |
| ----- | ------------------------ | ------------ |
| **1** | die **Lehrkraft** | **Autorenunterstützung:** plant, schreibt und prüft den Kurs – die Lehrkraft entscheidet |
| **2** | ihr, die **Lernenden** | **adaptiver Lernhelfer:** begleitet euch durch den Kurs und hilft, wenn ihr hängt |

- **Phase 1:** Der **LiaAgent** schreibt live einen Kurs nach einem Plan.
- **Phase 2:** Ihr lernt mit einer ausgebauten Fassung, nach demselben Plan
  vorbereitet, und einem **KI-Lernhelfer** (**Aufgabe 5**):
  Ist der Kurs logisch aufgebaut? Lässt er sich gut bedienen?

> Die KI läuft nur auf dem Laptop von Herrn Zug. Ihr installiert nichts und
> gebt keine persönlichen Daten ein.

👉 Den Link zum **KI-Klassenraum** findet ihr im [Pad](https://yopad.eu/p/LiaScriptTutorial_Dez2026), eure Zugangsdaten bekommt
ihr auf einem Zettel.

# Speichern & mitnehmen

--{{0}}--
Euer Kurs liegt bisher nur in diesem Browser. Damit er nicht verloren geht,
sichert ihr ihn jetzt.

> ⚠️ Euer Kurs liegt **nur in diesem Browser**. Sichert ihn jetzt!

Im LiveEditor oben rechts: **„Share & export“**

![Der Dialog „Share & export“ im LiveEditor](img/publish.png)

**1. Datei sichern** (immer machen!)

- **„Download & export“** → den Kurs als Datei herunterladen.
- Später: **„New Course“ → „Upload file“** – und ihr könnt weiterarbeiten.

**2. Einen Link zum Teilen erzeugen**

- **„Publish“ → „Publish on Nostr“**: dauerhafter Link, **kein Konto nötig**.
- **„Publish“ → „Send the course inside the link“**: Der ganze Kurs steckt im
  Link – geht aber nur für **kurze Kurse ohne eigene Bilder**.

Schickt euch den Link selbst, z. B. per Mail oder Messenger.

## Präsentation

Zeigt euren Kurs der Klasse – **3 Minuten pro Gruppe**:

1. Öffnet euren Link auf dem Beamer-Rechner.
2. Erzählt kurz: **Welcher Aspekt? Welches Template?**
3. Lasst die Klasse **ein Quiz lösen**. 🙋

## Feedback

--{{0}}--
Zum Schluss noch einmal eure Meinung. Sie fließt direkt in unsere Untersuchung
mit Herrn Lommatzsch ein.

Eure Rückmeldung fließt direkt in unsere **Untersuchung mit Herrn Lommatzsch** ein:

- Was nehmt ihr mit – und was hat euch gefehlt?
- Würdet ihr LiaScript noch einmal benutzen, zum Beispiel für ein Referat?
- Welches der drei Werkzeuge – LiveEditor, Templates, LiaAgent – passt am
  besten in die Schule?

**Und SchulLia?** ([schullia.github.io](https://schullia.github.io/))

- Was sollte **SchulLia** zusätzlich anbieten – Kurse, Aufgaben, Templates,
  CheatSheets, KI-Unterstützung?
- Was würde eure **Lehrkräfte** überzeugen, damit anzufangen?

## Links zum Weitermachen

- **LiveEditor:** [liascript.github.io/LiveEditor](https://liascript.github.io/LiveEditor/)
- **Templates:** [github.com/LiaTemplates](https://github.com/LiaTemplates)
- **Anleitung zu LiaScript:** [liascript.github.io](https://liascript.github.io)
- **Spickzettel zum Ausdrucken:** [spickzettel.pdf](spickzettel.pdf)

**SchulLia – LiaScript für die Schule:**

- **Startseite:** [schullia.github.io](https://schullia.github.io/)
- **Fertige Kurse:** [schullia.github.io/kurse](https://schullia.github.io/kurse/)
- **Aufgabensammlung:** [mint-the-gap.github.io/Aufgabensammlung](https://mint-the-gap.github.io/Aufgabensammlung/)
- **Tutorials & Demos** (Templates und CheatSheet-Karten): [schullia.github.io/templates](https://schullia.github.io/templates/)
- **CheatSheet (PDF):** [cheatsheet.pdf](https://raw.githubusercontent.com/MLomma/Fortbildung26/main/cheatsheet.pdf)
- **Erkundungskurs:** [Bedienung von LiaScript kennenlernen](https://liascript.github.io/course/?https://raw.githubusercontent.com/MLomma/Fortbildung26/refs/heads/main/Erkunden.md)

**Danke fürs Mitmachen!** 🎉
