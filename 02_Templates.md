<!--
author:   Sebastian Zug
version:  1.0.0
language: de
narrator: Deutsch Female

comment:  Teil 2 des LiaScript-Workshops am Geschwister-Scholl-Gymnasium Freiberg:
          Templates erweitern LiaScript um Python, Noten, Diagramme,
          Chemie und Stromkreise – mit Beispielen zum Thema Weihnachten.

import:   https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
          https://raw.githubusercontent.com/LiaTemplates/mermaid_template/master/README.md
          https://raw.githubusercontent.com/LiaTemplates/ABCjs/main/README.md
          https://raw.githubusercontent.com/LiaTemplates/PeriodicTable/main/README.md
          https://raw.githubusercontent.com/LiaTemplates/Lia-Circuits/master/README.md
          https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/master/README.md
-->

# Teil 2: Templates

<!---
Regie: Python (Pyodide) und das Chemie-Labor nur am Beamer vorführen. Sie laden
pro Gerät viele Megabyte – bei 25 Laptops im Schul-WLAN wird das zäh.
Für die Gruppen eignen sich Noten, Diagramme, Periodensystem und Stromkreise.
--->

--{{0}}--
Bis jetzt habt ihr die Grundbausteine von LiaScript kennengelernt. Mit Templates
könnt ihr LiaScript erweitern: Python ausführen, Noten abspielen, Stromkreise
bauen und vieles mehr.

Mit **Templates** bekommt LiaScript neue Fähigkeiten: Python ausführen, Noten
abspielen, Stromkreise bauen, chemische Versuche machen …

Templates schreibt jemand **einmal** – und alle können sie benutzen. Es gibt
schon über 80 davon, viele von Lehrkräften und Studierenden.

## So funktioniert es

**Zwei Schritte:**

1. Eine **`import:`-Zeile** in den Kopf des Kurses schreiben:

   ````markdown
   <!--
   author:   Eure Namen
   language: de
   import:   https://raw.githubusercontent.com/LiaTemplates/ABCjs/main/README.md
   -->
   ````

2. Im Kurs ein **Kommando mit `@`** benutzen, zum Beispiel `@ABCJS.render`.

> 💡 **Kopieren statt abtippen!** Die Adressen müssen genau stimmen. Auf den
> folgenden Folien findet ihr jede Adresse zum Kopieren – oben rechts im grauen
> Kasten gibt es dafür einen Knopf.

Mehrere Templates? Einfach mehrere Adressen untereinander schreiben:

````markdown
import:   https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
          https://raw.githubusercontent.com/LiaTemplates/ABCjs/main/README.md
````

## 🎵 Weihnachtslieder: Noten schreiben

**Fächer:** Musik

Drückt auf ▶ und hört zu. Könnt ihr eine zweite Zeile ergänzen?

```abc @ABCJS.render
X: 1
T: Jingle Bells
M: 4/4
L: 1/4
K: C
E E E2 | E E E2 | E G C D | E4 |
F F F F | F E E E | E D D E | D2 G2 |
```

**Zum Kopieren:**

````markdown
import: https://raw.githubusercontent.com/LiaTemplates/ABCjs/main/README.md
````

`````markdown
```abc @ABCJS.render
X: 1
T: Jingle Bells
M: 4/4
L: 1/4
K: C
E E E2 | E E E2 | E G C D | E4 |
F F F F | F E E E | E D D E | D2 G2 |
```
`````

> **So liest man ABC:** Buchstaben sind Töne, `2` macht einen Ton doppelt so
> lang, `|` ist ein Taktstrich.

## 💡 Die Lichterkette: Stromkreise bauen

**Fächer:** Physik

Tippt den Schalter an! Was passiert, wenn ihr bei der Batterie `"value"` von
`4.5` auf `1.5` ändert?

```json @Circuits.sim
{"view":"picture",
 "parts":[
  {"type":"battery","x":3,"y":4,"rot":1,"value":4.5},
  {"type":"switch","x":6,"y":2,"closed":false},
  {"type":"lamp","x":10,"y":2}
 ],
 "wires":[
  [3,3,3,2,5,2],
  [7,2,9,2],
  [11,2,11,6,3,6,3,5]
 ]}
```

**Forscherfrage:** Bei alten Lichterketten geht die ganze Kette aus, wenn ein
Lämpchen kaputt ist. Warum? Wie müsste man die Lampen verbinden, damit das
nicht passiert?

**Zum Kopieren:**

````markdown
import: https://raw.githubusercontent.com/LiaTemplates/Lia-Circuits/master/README.md
````

`````markdown
```json @Circuits.sim
{"view":"picture",
 "parts":[
  {"type":"battery","x":3,"y":4,"rot":1,"value":4.5},
  {"type":"switch","x":6,"y":2,"closed":false},
  {"type":"lamp","x":10,"y":2}
 ],
 "wires":[
  [3,3,3,2,5,2],
  [7,2,9,2],
  [11,2,11,6,3,6,3,5]
 ]}
```
`````

Wie man weitere Lampen einbaut, steht in der
[Anleitung zum Template](https://github.com/LiaTemplates/Lia-Circuits).

## ✨ Wunderkerzen: Das Periodensystem

**Fächer:** Chemie

In einer Wunderkerze stecken **Eisen** (die Funken), **Magnesium** oder
**Aluminium** (das helle Licht) und oft **Barium** (die Farbe). Findet sie!

@PeriodicTable

**Zum Kopieren:**

````markdown
import: https://raw.githubusercontent.com/LiaTemplates/PeriodicTable/main/README.md
````

````markdown
@PeriodicTable
````

## ✨ Wunderkerzen: Das virtuelle Labor

**Fächer:** Chemie

Magnesium reagiert heftig. Tippt das Reagenzglas an und gebt Magnesium dazu.
Was passiert mit der Temperatur?

```json @ChemLab.sim
{"bench":[
  {"type":"testtube","contains":[{"reagent":"HCl 1M","ml":8}]},
  {"type":"thermometer","in":"testtube1"}
 ],
 "shelf":["Mg ribbon","HCl 1M","H2O","testtube","thermometer"]}
```

**Zum Kopieren:**

````markdown
import: https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/master/README.md
````

`````markdown
```json @ChemLab.sim
{"bench":[
  {"type":"testtube","contains":[{"reagent":"HCl 1M","ml":8}]},
  {"type":"thermometer","in":"testtube1"}
 ],
 "shelf":["Mg ribbon","HCl 1M","H2O","testtube","thermometer"]}
```
`````

## 🍪 Plätzchen backen: Diagramme zeichnen

**Fächer:** alle – Biologie, Geschichte, Informatik …

```mermaid @mermaid
graph TD
  A[Teig kneten] --> B{Teig zu klebrig?}
  B -- ja --> C[Mehl dazugeben]
  C --> B
  B -- nein --> D[Plätzchen ausstechen]
  D --> E[10 Minuten backen]
  E --> F[Abkühlen lassen und naschen]
```

**Zum Kopieren:**

````markdown
import: https://raw.githubusercontent.com/LiaTemplates/mermaid_template/master/README.md
````

`````markdown
```mermaid @mermaid
graph TD
  A[Teig kneten] --> B{Teig zu klebrig?}
  B -- ja --> C[Mehl dazugeben]
  C --> B
  B -- nein --> D[Plätzchen ausstechen]
  D --> E[10 Minuten backen]
  E --> F[Abkühlen lassen und naschen]
```
`````

## 📅 Wie viele Tage noch? Python ausführen

**Fächer:** Informatik, Mathe, Physik

Startet den Code mit ▶. Könnt ihr ihn so ändern, dass er die Tage bis Silvester
ausrechnet?

```python
from datetime import date

heute = date.today()
heiligabend = date(heute.year, 12, 24)

print("Noch", (heiligabend - heute).days, "Tage bis Heiligabend!")
```
@Pyodide.eval

**Zum Kopieren:**

````markdown
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
````

`````markdown
```python
from datetime import date

heute = date.today()
heiligabend = date(heute.year, 12, 24)

print("Noch", (heiligabend - heute).days, "Tage bis Heiligabend!")
```
@Pyodide.eval
`````

> Beim ersten Start lädt Python ein paar Sekunden – Geduld! ⏳

## Noch mehr Templates

Es gibt über 80 Templates unter
**[github.com/LiaTemplates](https://github.com/LiaTemplates)**. Eine Auswahl:

| Template                                                                 | Was es kann                       |
| ------------------------------------------------------------------------ | --------------------------------- |
| [tiny-turtle](https://github.com/LiaTemplates/tiny-turtle)               | Turtle-Grafik programmieren       |
| [JSXGraph](https://github.com/LiaTemplates/JSXGraph)                     | bewegliche Mathe-Grafiken         |
| [ScratchBlocks](https://github.com/LiaTemplates/ScratchBlocks)           | Scratch-Blöcke im Kurs            |
| [MicroBit-Simulator](https://github.com/LiaTemplates/MicroBit-Simulator) | micro:bit im Browser              |
| [Wikimedia](https://github.com/LiaTemplates/Wikimedia)                   | Bilder mit korrekter Lizenzangabe |
| [Chat-Simulation](https://github.com/LiaTemplates/Chat-Simulation)       | Gespräche als Chat darstellen     |
| [three.js](https://github.com/LiaTemplates/three.js)                     | 3D-Szenen und Gebäude             |

Auf jeder Seite steht oben, wie man das Template einbindet und benutzt.

**Speziell für die Schule:** Auf **[SchulLia → Tutorials & Demos](https://schullia.github.io/templates/)**
gibt es Templates von MINT-the-GAP mit Beispielen und CheatSheet-Karten, zum
Beispiel:

| Template                                                           | Was es kann                                   |
| ------------------------------------------------------------------ | --------------------------------------------- |
| [lia-electro](https://github.com/MINT-the-GAP/lia-electro)         | Schaltpläne zeichnen, ergänzen und prüfen     |
| [lia-kachel](https://github.com/MINT-the-GAP/lia-kachel)           | Zuordnen und Ordnen mit Kacheln               |
| [lia-coordinate](https://github.com/MINT-the-GAP/lia-coordinate)   | Koordinatensysteme und Geometrieaufgaben      |
| [lia-orthography](https://github.com/MINT-the-GAP/lia-orthography) | Rechtschreibung, Textkorrektur und Diktat     |
| [lia-llm](https://github.com/MINT-the-GAP/lia-llm)                 | KI-Rückmeldung auf freie Antworten            |

## Aufgabe 4: Ein Template einbauen

--{{0}}--
Sucht euch jetzt ein Template aus, das zu eurem Thema passt, und baut es in
euren Kurs ein.

- [ ] Sucht euch **ein Template** aus, das zu eurem Thema passt.
- [ ] Kopiert die **`import:`-Zeile** in den Kopf eures Kurses.
- [ ] Legt eine **neue Folie** an und kopiert das **Beispiel** hinein.
- [ ] **Strg + S** – funktioniert es? 🎉
- [ ] Passt das Beispiel an **euer Thema** an: anderes Lied, andere Schaltung,
      anderes Rezept …

> 🆘 **Es klappt nicht?** Prüft: Steht die `import:`-Zeile *innerhalb* von
> `<!--` und `-->`? Ist die Adresse vollständig kopiert? Steht das `@`-Kommando
> genau so da wie im Beispiel?

> 📥 **Für Teil 3:** Ladet euren Kurs jetzt herunter („Share & export“ →
> „Download & export“). Eine Gruppe darf ihren Kurs gleich der KI geben!

## Und wie war's?

--{{0}}--
Kurze Runde: Hat das Einbauen geklappt, und wo würden euch Templates im
Unterricht helfen?

**Kurze Runde** – für unsere Untersuchung mit Herrn Lommatzsch:

- Hat das **Einbauen** geklappt – oder wo hakte es?
- In welchem **Fach** würde euch ein Template wirklich helfen – und welches?
- Findet ihr auf **SchulLia** schnell das passende Template?
