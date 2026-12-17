[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — Busca trabajo con tu asistente de IA

Explora más de 300.000 vacantes en 185 países desde Claude, ChatGPT, Cursor, Codex o cualquier cliente MCP. Gratis y sin iniciar sesión.

- MCP · `https://crewvineai.com/mcp` (Streamable HTTP · OAuth / funciones de cuenta)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai)
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- [Crewvine](https://crewvineai.com/es) · [Guías de conexión](https://crewvineai.com/es/ai)
- [Crewvine Quick Apply · Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) — Completa formularios de Lever y Greenhouse
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine) · `com.crewvineai/crewvine` · [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

Las ofertas proceden de páginas de empleo de empresas y sistemas públicos de selección. Incluyen enlaces al anuncio y a la solicitud. Aquí encontrarás guías, ejemplos de configuración, la habilidad del agente e informes públicos. El servidor es de código cerrado. (Greenhouse, Lever, Ashby, Workable)

## Conexión

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → pega `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

Activa el modo de desarrollador → Settings → Apps & Connectors → Create → pega `https://crewvineai.com/mcp`.

### Cursor

Añade la configuración a `~/.cursor/mcp.json` ([ejemplo](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

Añade la configuración a `.vscode/mcp.json` ([ejemplo](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

Añade la configuración a `~/.codex/config.toml` ([ejemplo](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### Terminal sin cliente MCP

Node.js ≥ 22.12

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # stdio · local · read-only
```

## Consulta herramientas y puntuaciones en Glama y prueba el servidor en línea

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

[Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) · [MCP Inspector](https://glama.ai/mcp/inspector)

## Prueba estas preguntas

- Busca cinco vacantes remotas de responsable de producto publicadas esta semana con un sueldo mínimo de 150.000 USD. Incluye la fuente y el enlace de solicitud.
- ¿Quién contrata especialistas en aprendizaje automático en Berlín? Agrupa por empresa.
- Busca puestos de analista de datos júnior en Toronto que pidan como máximo dos años de experiencia.
- Busca cinco puestos de responsable de producto en remoto desde China, en chino y sin requisito de inglés. Incluye fuentes y enlaces de solicitud.

## Herramientas para invitados

`jobs` · `account` · `job_detail`

| `jobs` | Función |
| --- | --- |
| `search` | Filtra por palabra clave, ubicación, región remota, modalidad, sueldo, contrato, experiencia, patrocinio de visado, idioma y fecha. Hasta cinco búsquedas por llamada. |
| `detail` | Texto completo, sueldo, requisitos, fuente y solicitud de hasta 20 ofertas. |
| `similar` | Ofertas similares |
| `recommend` | Describe el puesto, el lugar y el sueldo que buscas |
| `stats`, `list_collections`, `collection` | Total de ofertas, países y selecciones por puesto y mercado |
| `company` | Vacantes y página de empleo de una empresa |

- `account` — Plan y esquema de entrada de cada acción
- `job_detail` — Muestra la oferta en clientes con widgets MCP

**OAuth** · Autoriza cada permiso en el navegador para comparar, redactar y adaptar tu CV, preparar y seguir candidaturas, gestionar alertas y mensajes. Cada envío requiere tu confirmación. Tú completas el envío externo en la web de la empresa.

## Límites

Sin sesión, 100 unidades por minuto y 2.000 al día. Con sesión, 20.000 diarias por cuenta. Cada búsqueda o ID cuesta una unidad. Ante un 429, espera lo indicado en Retry-After.

## Datos y licencia

[CSV · Datos y licencia](data/)

Los informes son CC BY 4.0. Cita la fuente indicada abajo. Las ofertas pertenecen a las empresas. Revisa el original antes de postularte. Guías y ejemplos bajo licencia MIT.

> Source: Crewvine (crewvineai.com)

## Contacto

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [Privacidad](https://crewvineai.com/es/privacy) · [Condiciones](https://crewvineai.com/es/terms)
