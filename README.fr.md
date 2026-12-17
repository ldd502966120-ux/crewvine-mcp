[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — Cherchez un emploi avec votre assistant IA

Consultez plus de 300 000 offres dans 185 pays depuis Claude, ChatGPT, Cursor, Codex ou tout client MCP. La recherche est gratuite et sans connexion.

- MCP · `https://crewvineai.com/mcp` (Streamable HTTP · OAuth / fonctions du compte)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai)
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- [Crewvine](https://crewvineai.com/fr) · [Guides de configuration](https://crewvineai.com/fr/ai)
- [Crewvine Quick Apply · Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) — Remplir les formulaires Lever et Greenhouse
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine) · `com.crewvineai/crewvine` · [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

Les annonces proviennent des sites carrière et des portails publics de recrutement. Chaque résultat renvoie à l’annonce et au formulaire de candidature. Ce dépôt contient guides, exemples de configuration, compétence pour agent et rapports publics. Le code du serveur est privé. (Greenhouse, Lever, Ashby, Workable)

## Connexion

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → coller `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

Activer le mode développeur → Settings → Apps & Connectors → Create → coller `https://crewvineai.com/mcp`.

### Cursor

Ajouter la configuration dans `~/.cursor/mcp.json` ([exemple](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

Ajouter la configuration dans `.vscode/mcp.json` ([exemple](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

Ajouter la configuration dans `~/.codex/config.toml` ([exemple](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### Terminal sans client MCP

Node.js ≥ 22.12

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # stdio · local · read-only
```

## Voir les outils et la note sur Glama et tester le serveur en ligne

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

[Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) · [MCP Inspector](https://glama.ai/mcp/inspector)

## Exemples de demandes

- Trouve cinq postes de responsable produit à distance publiés cette semaine à partir de 150 000 USD par an. Ajoute la source et le lien pour postuler.
- Qui recrute des ingénieurs en apprentissage automatique à Berlin ? Regroupe les offres par entreprise.
- Trouve des postes d’analyste de données junior à Toronto exigeant au plus deux ans d’expérience.
- Trouve cinq postes de responsable produit à distance depuis la Chine, en chinois, sans anglais exigé. Ajoute les sources et les liens pour postuler.

## Outils en accès libre

`jobs` · `account` · `job_detail`

| `jobs` | Fonction |
| --- | --- |
| `search` | Filtrer par mot-clé, lieu, zone de télétravail, mode de travail, salaire, contrat, expérience, parrainage de visa, langue et date. Jusqu’à cinq recherches par appel. |
| `detail` | Texte intégral, salaire, critères, source et lien de candidature pour 20 offres maximum. |
| `similar` | Postes similaires |
| `recommend` | Décrire librement le poste, le lieu et le salaire souhaités |
| `stats`, `list_collections`, `collection` | Nombre d’offres, pays et sélections par métier et marché |
| `company` | Postes et site carrière d’une entreprise |

- `account` — Formule et schéma des paramètres de chaque action
- `job_detail` — Affiche une annonce dans les clients compatibles avec les widgets MCP

**OAuth** · Validez chaque autorisation dans le navigateur pour comparer, rédiger et adapter votre CV, préparer et suivre vos candidatures et gérer alertes et messages. Vous confirmez chaque envoi et soumettez vous-même les candidatures externes sur le site de l’employeur.

## Limites

Sans connexion, 100 unités par minute et 2 000 par jour. Avec connexion, 20 000 par jour et par compte. Chaque recherche ou identifiant coûte une unité. En cas de code 429, respectez le délai Retry-After.

## Données et licence

[CSV · Données et licence](data/)

Les rapports sont sous licence CC BY 4.0. Citez la source ci-dessous. Les annonces appartiennent aux employeurs. Vérifiez l’original avant de postuler. Les guides et exemples sont sous licence MIT.

> Source: Crewvine (crewvineai.com)

## Contact

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [Confidentialité](https://crewvineai.com/fr/privacy) · [Conditions](https://crewvineai.com/fr/terms)
