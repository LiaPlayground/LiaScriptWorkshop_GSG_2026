# LiaLMS für den Workshop

In Teil 3 des Workshops arbeiteten die Gruppen über LiaLMS mit einer KI an ihren Kursen.
LiaLMS lief nur auf dem Rechner des Referenten. Jede Zweiergruppe bekam einen eigenen Zugang
mit einer Kopie des Kurses und einem eigenen Agenten. Lernende nutzten das günstige Modell Haiku.

Hier liegt nur, was man zum Nachbauen braucht:

| Pfad | Inhalt |
|------|--------|
| [`courses/`](courses/) | die Kurse, die jeder neue Zugang als Kopie bekommt |

Nicht veröffentlicht werden die Daten der Klasse (`class/`): Zugänge, Passwort-Hashes,
Sitzungen und die Chatverläufe der Gruppen. Auch die Agenten-Ausstattung (`liaagent/`) und
`teaching-agent/` liegen nicht hier, weil man sie mit den folgenden Schritten wieder erzeugen kann.

## Nachbauen

Voraussetzungen: `lialms` ist installiert, und Claude ist angemeldet (oder `ANTHROPIC_API_KEY` ist gesetzt).

1. Den Teaching-Agent holen:

   ```bash
   git clone https://github.com/LiaScript/teaching-agent
   ```

2. Die Ausstattung für Autoren anlegen. Sie besteht aus den Anweisungen des Teaching-Agents
   und dem, was `lialms init` hinzufügt: LiaAgent, die LiaScript-Skills und die Agenten-Konfigurationen.

   ```bash
   mkdir liaagent
   cp -r teaching-agent/{CLAUDE.md,AGENTS.md,specs,.cursor,.windsurfrules} liaagent/
   cd liaagent && lialms init && cd ..
   ```

3. Starten (Port 3200, damit es nicht mit `liamcp` auf Port 3000 kollidiert):

   ```bash
   lialms --users ./class --courses ./courses --kit ./liaagent \
     --student-model haiku --share -p 3200
   ```

   Auf der Admin-Seite, die sich von selbst öffnet, legt man die Zugänge an. Die Daten der
   Zugänge landen in `class/`. Ohne Internet im Schulnetz ersetzt man `--share` durch `--lan`.
   Die Passwörter gehen dann aber unverschlüsselt durchs Netz.
