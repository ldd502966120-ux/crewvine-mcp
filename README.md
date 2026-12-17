[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — job search for AI assistants

Search **300,000+ current jobs in 185 countries** from Claude, ChatGPT, Cursor, Codex or any MCP client. Public search is **free and needs no login**.

- Remote MCP server: `https://crewvineai.com/mcp` (Streamable HTTP, OAuth for account features)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai) on npm
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- Website: [crewvineai.com](https://crewvineai.com/en) · [Setup guide for every AI app](https://crewvineai.com/en/ai)
- [Install Crewvine Quick Apply for Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) to fill out Lever and Greenhouse forms.
- Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/) as `com.crewvineai/crewvine` and on [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

Jobs come from employers' own careers sites and public applicant tracking systems (Greenhouse, Lever, Ashby, Workable and others). Every result links to the original posting and the employer's apply page.

This repository holds connection guides, client configuration examples, the agent skill and public data reports. The Crewvine server itself is closed source.

## Connect

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → paste `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

With developer mode turned on: Settings → Apps & Connectors → Create → paste `https://crewvineai.com/mcp`.

### Cursor

Add to `~/.cursor/mcp.json` ([example](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

Add to `.vscode/mcp.json` ([example](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

Add to `~/.codex/config.toml` ([example](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### Command line (no MCP client needed)

Needs Node.js 22.12 or later.

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # local read-only MCP over stdio
```

## Try it on Glama

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

On the [Glama listing](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) you can browse every tool, check the quality score and test the server online with the [MCP Inspector](https://glama.ai/mcp/inspector) before connecting it to your own client.

## Try these prompts

- “Find 5 remote product manager jobs posted this week that pay at least $150k. Include the source and the apply link.”
- “Which companies are hiring machine learning engineers in Berlin? Group the results by company.”
- “Find junior data analyst jobs in Toronto that don't require more than 2 years of experience.”
- “找 5 个可以在中国远程、用中文工作的产品经理职位，不要求英语，列出来源和投递链接。”

## Tools

Without signing in, the server exposes three tools. Most work goes through `jobs`:

| `jobs` action | What it does |
| --- | --- |
| `search` | Keyword, location, remote region, work mode, salary, job type, experience, visa sponsorship, working language and posting-date filters. Batch up to 5 searches in one call. |
| `detail` | Full posting, salary, requirements, source and apply links for up to 20 IDs. |
| `similar` | Related openings for a job. |
| `recommend` | Describe the roles, places and pay you want in plain language. |
| `stats`, `list_collections`, `collection` | Catalog size, countries and curated collections by role and market. |
| `company` | Open roles and careers links for one employer. |

`account` returns plan details and the full input schema of any action. `job_detail` renders a posting inside clients that support MCP widgets.

After OAuth sign-in (you approve every permission in your browser): match jobs to your résumé, draft and tailor résumés, prepare applications for your review, track applications, job alerts and messages. Crewvine never submits anything without the account owner's confirmation on a review page. For external applications, you submit on the employer’s site.

## Limits

Anonymous use: 100 units per minute and 2,000 per day per client. Signed-in accounts get 20,000 per day. Each search or job ID counts as one unit. On HTTP 429, wait for `Retry-After`.

## Data and licence

[Monthly research and CSV downloads](data/)

Public data reports published by Crewvine are licensed under CC BY 4.0. Please cite them as “Source: Crewvine (crewvineai.com)”. Job postings belong to their employers; always check the original posting before applying.

The guides and examples in this repository are licensed under the MIT License.

## Contact

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [Privacy](https://crewvineai.com/en/privacy) · [Terms](https://crewvineai.com/en/terms)
