[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — Procure emprego com seu assistente de IA

Busque mais de 300 mil vagas em 185 países pelo Claude, ChatGPT, Cursor, Codex ou outro cliente MCP. A busca é grátis e dispensa login.

- MCP · `https://crewvineai.com/mcp` (Streamable HTTP · OAuth / recursos da conta)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai)
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- [Crewvine](https://crewvineai.com/pt-br) · [Guias de configuração](https://crewvineai.com/pt-br/ai)
- [Crewvine Quick Apply · Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) — Preencha formulários do Lever e Greenhouse
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine) · `com.crewvineai/crewvine` · [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

As vagas vêm de páginas de carreiras e portais públicos de recrutamento. Cada resultado inclui links para a vaga original e a candidatura. Este repositório reúne guias, exemplos de configuração, a habilidade do agente e relatórios públicos. O servidor tem código fechado. (Greenhouse, Lever, Ashby, Workable)

## Como conectar

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → cole `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

Ative o modo de desenvolvedor → Settings → Apps & Connectors → Create → cole `https://crewvineai.com/mcp`.

### Cursor

Adicione a configuração a `~/.cursor/mcp.json` ([exemplo](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

Adicione a configuração a `.vscode/mcp.json` ([exemplo](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

Adicione a configuração a `~/.codex/config.toml` ([exemplo](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### Terminal sem cliente MCP

Node.js ≥ 22.12

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # stdio · local · read-only
```

## Confira ferramentas e avaliações no Glama e teste o servidor on-line

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

[Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) · [MCP Inspector](https://glama.ai/mcp/inspector)

## Experimente perguntar

- Encontre cinco vagas remotas de gerente de produto publicadas nesta semana com salário anual de pelo menos US$ 150 mil. Inclua fontes e links para se candidatar.
- Quais empresas contratam engenheiros de aprendizado de máquina em Berlim? Agrupe por empresa.
- Encontre vagas de analista de dados júnior em Toronto que peçam no máximo dois anos de experiência.
- Encontre cinco vagas de gerente de produto para trabalhar remotamente da China, em chinês e sem exigir inglês. Inclua fontes e links de candidatura.

## Ferramentas para visitantes

`jobs` · `account` · `job_detail`

| `jobs` | Função |
| --- | --- |
| `search` | Filtre por palavra-chave, local, região remota, modalidade, salário, contrato, experiência, patrocínio de visto, idioma e data. Até cinco buscas por chamada. |
| `detail` | Texto completo, salário, requisitos, fonte e link de candidatura para até 20 vagas. |
| `similar` | Vagas semelhantes |
| `recommend` | Descreva o cargo, o local e o salário desejados |
| `stats`, `list_collections`, `collection` | Total de vagas, países e seleções por cargo e mercado |
| `company` | Vagas e página de carreiras de uma empresa |

- `account` — Plano e esquema de entrada de cada ação
- `job_detail` — Exibe a vaga em clientes com widgets MCP

**OAuth** · Autorize cada permissão no navegador para comparar, criar e adaptar currículos, preparar e acompanhar candidaturas e gerenciar alertas e mensagens. Você confirma cada envio e envia candidaturas externas no site da empresa.

## Limites

Sem login, 100 unidades por minuto e 2.000 por dia. Com login, 20.000 por dia por conta. Cada busca ou ID consome uma unidade. Em caso de erro 429, aguarde o prazo de Retry-After.

## Dados e licença

[CSV · Dados e licença](data/)

Os relatórios usam CC BY 4.0. Cite a fonte abaixo. As vagas pertencem aos empregadores. Confira o original antes de se candidatar. Guias e exemplos seguem a licença MIT.

> Source: Crewvine (crewvineai.com)

## Contato

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [Privacidade](https://crewvineai.com/pt-br/privacy) · [Termos](https://crewvineai.com/pt-br/terms)
