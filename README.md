# didara for Claude

> **Für Lehrkräfte:** Dieses Repository brauchst du nicht. Wie du didara mit Claude verbindest, steht auf [didara.kalle.tech/hilfe](https://didara.kalle.tech/hilfe).

[didara](https://didara.kalle.tech) is a lesson planning tool for teachers in Germany: learning groups, teaching units, lessons, worksheets, tests and teacher training in one place. This repository holds the source of its Claude plugin. With the plugin, teachers plan in the chat and the finished work is saved in their didara account. The plugin speaks German, like the teachers who use it.

## What is inside

- **Skills** (`skills/`): short workflows for planning lessons and units, creating material and tests, differentiation, project phases, podcasts, class visits and reviews. The lesson's data, the teacher's rules and the criteria for the result come from the teacher's didara account.
- **Agents** (`agents/`): helpers that review a lesson from an examination board's point of view, look at material the way it prints, carry a change through to the places that depend on it, and read in the teacher's sources.
- **Connector** (`.mcp.json`): didara's remote MCP server at `https://didara.kalle.tech/api/mcp`. Teachers sign in with OAuth; the plugin contains no keys.

## Data and access

The connector reads and writes only the didara account of the teacher who signed in. Every change made through it is listed in didara, where the teacher can undo it. Feedback is sent to didara only after the teacher agrees.

Using the plugin takes an approved didara account. New accounts start on a waiting list.

## Links

- [Help, support and reporting a vulnerability](https://didara.kalle.tech/hilfe) (German)
- [Privacy policy](https://didara.kalle.tech/datenschutz) (German)
- [Terms](https://didara.kalle.tech/agb) (German)
- [Imprint](https://didara.kalle.tech/impressum) (German)
- [License](LICENSE)
