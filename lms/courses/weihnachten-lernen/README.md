<!--
author:   Klasse 11, Geschwister-Scholl-Gymnasium Freiberg
version:  1.0.0
language: de
narrator: Deutsch Female

comment:  Drei Weihnachtsphänomene, naturwissenschaftlich erklärt: Kerze,
          Lichterkette und Wunderkerze. Zielgruppe: Klasse 8, etwa 15 Minuten,
          allein am Laptop oder Tablet. Begleitfigur: Michael Faraday.

import:   https://raw.githubusercontent.com/LiaTemplates/Lia-Circuits/0.1.0/README.md
          https://raw.githubusercontent.com/LiaTemplates/PeriodicTable/ca5d6d11248c83a3c3f5cf623a96c80c62a46d95/README.md
-->

# Weihnachten – wissenschaftlich betrachtet

--{{0}}--
Hallo, ich bin Michael Faraday! Ich habe 1848 Weihnachtsvorlesungen für
Jugendliche gehalten. Heute reise ich durch die Zeit und entdecke mit dir,
was hinter Kerze, Lichterkette und Wunderkerze steckt.

> **Hallo, ich bin Michael Faraday** (1791–1867), Naturforscher aus London.
> 1848 habe ich Weihnachtsvorlesungen für Jugendliche über die Kerze gehalten.
> Heute bin ich als Zeitreisender bei dir – und gespannt, was es bei euch Neues
> gibt!

In etwa **15 Minuten** entdeckst du drei Dinge:

| Phänomen       | Die Frage                                    | Zum Ausprobieren |
| -------------- | -------------------------------------------- | ---------------- |
| 🕯️ Kerze       | Was brennt da eigentlich?                    | Reihenfolge      |
| 💡 Lichterkette | Warum geht manchmal die ganze Kette aus?     | Simulation       |
| ✨ Wunderkerze  | Woher kommen Funken und helles Licht?        | Periodensystem   |

Fehler sind ausdrücklich erlaubt – so lernt man beim Ausprobieren.

## 🕯️ Warum brennt eine Kerze?

--{{0}}--
Zu meiner Zeit war die Kerze das hellste Licht im Haus. Ich wollte unbedingt
wissen, warum sie überhaupt brennt. Rate mal mit!

**Einstiegsfrage:** Was verbrennt bei einer Kerze eigentlich?

<!-- data-text-failed="Fast! Der Docht wird kaum kürzer – er ist nur der Weg für das Wachs." -->
- [( )] der Docht
- [(X)] das Wachs
- [( )] die Luft
***********************************************************************

Die Flamme schmilzt das Wachs. Das **flüssige** Wachs steigt im Docht nach oben
wie Wasser in einem Schwamm (das nennt man **Kapillarwirkung**). Oben wird es so
heiß, dass es **verdampft** – und erst dieser Wachsdampf brennt.

***********************************************************************

**Bring die Schritte in die richtige Reihenfolge:**

<!-- data-randomize -->
| Schritt | Was passiert?           |
| :-----: | ----------------------- |
|   1.    | [->[festes Wachs]]      |
|   2.    | [->[flüssiges Wachs]]   |
|   3.    | [->[Wachsdampf]]        |
|   4.    | [->[Flamme]]            |

<details>
<summary>⭐ <b>Extra-Herausforderung:</b> Warum wird der Docht kaum kürzer?</summary>

Der Docht ist nur der Weg für das Wachs: Er ist mit flüssigem Wachs
getränkt, und das kühlt ihn. Verbrannt wird vor allem der Wachsdampf um ihn
herum. Erst wo der Docht aus der Flamme herausragt und kein Wachs mehr hat,
verkohlt er langsam.

</details>

## 💡 Die Lichterkette

--{{0}}--
Kleine elektrische Lichter an einem Baum? Unglaublich! Aber warum ging bei den
alten Ketten alles aus, wenn nur ein Lämpchen kaputt war?

**Einstiegsfrage:** Bei alten Lichterketten geht die **ganze** Kette aus, wenn
**ein** Lämpchen kaputt ist. Warum?

In der Schaltung unten ist ein Lämpchen defekt – man sieht es ihm nicht an.
Tippe die Lampen an und wähle **„Ersetzen“**, bis die Kette wieder leuchtet.

```json @Circuits.sim
{"view":"picture",
 "lock":true,
 "task":{"text":"Ein Lämpchen ist defekt. Finde es und ersetze es.",
  "goals":[{"type":"lamp","count":"all","is":"on","label":"Alle Lämpchen leuchten"}]},
 "parts":[
  {"type":"battery","x":2,"y":4,"rot":1,"value":9},
  {"type":"lamp","x":5,"y":2,"value":10,"power":0.9},
  {"type":"lamp","x":8,"y":2,"value":10,"power":0.9,"fault":true},
  {"type":"lamp","x":11,"y":2,"value":10,"power":0.9}
 ],
 "wires":[
  [2,3,2,2,4,2],
  [6,2,7,2],
  [9,2,10,2],
  [12,2,12,6,2,6,2,5]
 ]}
```

Die Lämpchen hängen **hintereinander** (**Reihenschaltung**): Der Strom muss
durch jedes einzelne. Ist eines kaputt, ist der ganze Stromkreis unterbrochen.

### Die bessere Lichterkette

--{{0}}--
Jetzt bist du dran: Baue die Lämpchen so um, dass jedes seinen eigenen Weg zur
Batterie hat.

**Deine Aufgabe:** Baue die Schaltung so um, dass **beide** Lampen hell
leuchten. Tipp: Gib jeder Lampe ihren eigenen Weg zur Batterie.

```json @Circuits.sim
{"view":"picture",
 "task":{"text":"Baue die Schaltung so um, dass beide Lampen hell leuchten.",
  "goals":[{"type":"lamp","count":2,"is":"bright","label":"Zwei Lampen leuchten hell"}]},
 "palette":["battery","switch","lamp"],
 "parts":[
  {"type":"battery","x":3,"y":4,"rot":1},
  {"type":"lamp","x":6,"y":2},
  {"type":"lamp","x":10,"y":2}
 ],
 "wires":[
  [3,3,3,2,5,2],
  [7,2,9,2],
  [11,2,11,6,3,6,3,5]
 ]}
```

Welche Lichterkette geht **ganz** aus, wenn ein Lämpchen kaputt ist?

<!-- data-text-failed="Überleg mal: Bei welcher Schaltung muss der Strom durch jedes Lämpchen?" -->
- [(X)] die Reihenschaltung
- [( )] die Parallelschaltung
- [( )] beide
***********************************************************************

In der **Parallelschaltung** hat jedes Lämpchen seinen eigenen Weg. Fällt eines
aus, leuchten die anderen weiter – deshalb sind moderne Lichterketten so
gebaut.

***********************************************************************

<details>
<summary>⭐ <b>Extra-Herausforderung:</b> Zwei Lämpchen sind kaputt …</summary>

… was passiert in der Reihenschaltung, was in der Parallelschaltung?

<!-- data-solution-button="off" -->
- [[ ]] In der Reihenschaltung leuchten die übrigen Lämpchen weiter.
- [[X]] In der Reihenschaltung bleibt alles dunkel.
- [[X]] In der Parallelschaltung leuchten die übrigen Lämpchen weiter.
- [[ ]] In der Parallelschaltung bleibt alles dunkel.

</details>

## ✨ Wunderkerzen

--{{0}}--
Funken, die man anfassen kann, ohne sich zu verbrennen? Das muss ich genauer
wissen. Suchen wir die Zutaten im Periodensystem!

**Einstiegsfrage:** Was steckt in einer Wunderkerze?

Eine Wunderkerze enthält Metallpulver. **Eisen** sprüht als glühende Funken,
**Magnesium** oder **Aluminium** verbrennen mit hellem, weißem Licht. Finde die
drei Elemente im Periodensystem und trag **Symbol** und **Ordnungszahl** ein.

@PeriodicTable.withStyle("width: 100%; height: 450px;")

| Element   | Symbol                 | Ordnungszahl     |
| --------- | ---------------------- | ---------------- |
| Eisen     | [[Fe]]                 | [[26]]           |
| Magnesium | [[Mg]]                 | [[12]]           |
| Aluminium | [[Al]]                 | [[13]]           |

<details>
<summary>⭐ <b>Extra-Herausforderung:</b> Wer macht was?</summary>

<!-- data-randomize -->
| Element   | Was macht es in der Wunderkerze?                 |
| --------- | ------------------------------------------------ |
| Eisen     | [->[glühende Funken]]                            |
| Magnesium | [->[helles, weißes Licht]]                       |

</details>

## 🎄 Geschafft!

--{{0}}--
Danke, dass du mit mir durch die Zeit gereist bist! Frohe Weihnachten!

Das hast du heute entdeckt:

- **Kerze:** Es brennt der **Wachsdampf**, nicht der Docht.
- **Lichterkette:** In der **Reihenschaltung** unterbricht ein kaputtes
  Lämpchen den ganzen Stromkreis, in der **Parallelschaltung** nicht.
- **Wunderkerze:** **Eisen** (Fe) macht die Funken, **Magnesium** (Mg) und
  **Aluminium** (Al) das helle Licht.

> **Faraday:** Zu meiner Zeit gab es nur Kerzen. Ihr habt Lichterketten – und
> wisst jetzt sogar, wie sie funktionieren!
