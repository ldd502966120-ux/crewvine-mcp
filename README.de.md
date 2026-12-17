[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — Jobsuche mit deinem KI-Assistenten

Durchsuche über 300.000 offene Stellen in 185 Ländern mit Claude, ChatGPT, Cursor, Codex oder einem anderen MCP-Client. Kostenlos und ohne Anmeldung.

- MCP · `https://crewvineai.com/mcp` (Streamable HTTP · OAuth / Kontofunktionen)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai)
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- [Crewvine](https://crewvineai.com/de) · [Einrichtung](https://crewvineai.com/de/ai)
- [Crewvine Quick Apply · Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) — Formulare bei Lever und Greenhouse ausfüllen
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine) · `com.crewvineai/crewvine` · [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

Die Stellen stammen von Karriereseiten und öffentlich zugänglichen Bewerberportalen. Jeder Treffer verlinkt Anzeige und Bewerbung. Hier findest du Anleitungen, Konfigurationsbeispiele, den Agenten-Skill und öffentliche Berichte. Der Server ist nicht quelloffen. (Greenhouse, Lever, Ashby, Workable)

## Verbindung einrichten

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → einfügen `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

Entwicklermodus aktivieren → Settings → Apps & Connectors → Create → einfügen `https://crewvineai.com/mcp`.

### Cursor

Konfiguration ergänzen in `~/.cursor/mcp.json` ([Beispiel](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

Konfiguration ergänzen in `.vscode/mcp.json` ([Beispiel](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

Konfiguration ergänzen in `~/.codex/config.toml` ([Beispiel](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### Kommandozeile ohne MCP-Client

Node.js ≥ 22.12

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # stdio · local · read-only
```

## Tools und Bewertung auf Glama ansehen und den Server online testen

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

[Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) · [MCP Inspector](https://glama.ai/mcp/inspector)

## Beispielfragen

- Finde fünf Remote-Stellen im Produktmanagement von dieser Woche ab 150.000 USD Jahresgehalt mit Quelle und Bewerbungslink.
- Wer sucht in Berlin Fachkräfte für maschinelles Lernen? Gruppiere die Stellen nach Unternehmen.
- Suche Junior-Stellen in der Datenanalyse in Toronto mit höchstens zwei Jahren geforderter Erfahrung.
- Finde fünf Remote-Stellen im Produktmanagement in China mit Arbeitssprache Chinesisch ohne Englischpflicht. Nenne Quellen und Bewerbungslinks.

## Tools für Gäste

`jobs` · `account` · `job_detail`

| `jobs` | Funktion |
| --- | --- |
| `search` | Nach Stichwort, Ort, Remote-Region, Arbeitsmodell, Gehalt, Vertragsart, Erfahrung, Visumsponsoring, Sprache und Datum filtern. Bis zu fünf Suchen je Aufruf. |
| `detail` | Volltext, Gehalt, Anforderungen, Quelle und Bewerbungslink für bis zu 20 Stellen. |
| `similar` | Ähnliche Stellen |
| `recommend` | Beschreibe Tätigkeit, Ort und Wunschgehalt in eigenen Worten |
| `stats`, `list_collections`, `collection` | Stellenzahl, Länder und Sammlungen nach Beruf und Markt |
| `company` | Stellen und Karriereseite eines Unternehmens |

- `account` — Tarif und Eingabeschema jeder Aktion
- `job_detail` — Anzeige in Clients mit MCP-Widgets darstellen

**OAuth** · Nach Einzelfreigabe der Berechtigungen im Browser kannst du Lebensläufe abgleichen, erstellen und anpassen, Bewerbungen vorbereiten und verfolgen sowie Benachrichtigungen und Nachrichten verwalten. Jeder Versand erfordert deine Bestätigung. Externe Bewerbungen sendest du selbst beim Arbeitgeber ab.

## Nutzungslimits

Ohne Anmeldung 100 Einheiten pro Minute und 2.000 pro Tag, angemeldet 20.000 täglich pro Konto. Eine Einheit je Suche oder Stellen-ID. Bei 429 die Wartezeit aus Retry-After beachten.

## Daten und Lizenz

[CSV · Daten und Lizenz](data/)

Für Berichte gilt CC BY 4.0. Bitte die unten angegebene Quelle nennen. Stellenanzeigen gehören den Arbeitgebern. Prüfe vor der Bewerbung das Original. Anleitungen und Beispiele stehen unter der MIT-Lizenz.

> Source: Crewvine (crewvineai.com)

## Kontakt

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [Datenschutz](https://crewvineai.com/de/privacy) · [Nutzungsbedingungen](https://crewvineai.com/de/terms)
