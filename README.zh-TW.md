[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — 讓 AI 幫你找工作

用 Claude、ChatGPT、Cursor、Codex 等 MCP 用戶端免費搜尋 185 個國家的 30 萬+ 個職缺，免登入。

- MCP · `https://crewvineai.com/mcp` (Streamable HTTP · OAuth / 帳號功能須授權)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai)
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- [Crewvine](https://crewvineai.com/zh-tw) · [連線指南](https://crewvineai.com/zh-tw/ai)
- [Crewvine Quick Apply · Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) — 自動填寫 Lever 與 Greenhouse 表單
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine) · `com.crewvineai/crewvine` · [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

職缺來自雇主徵才頁與公開招募系統，附原文與應徵連結。此儲存庫提供指南、設定範例、助理技能與公開報告，伺服器端未開源。 (Greenhouse, Lever, Ashby, Workable)

## 連線方式

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → 貼上 `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

先開啟開發人員模式 → Settings → Apps & Connectors → Create → 貼上 `https://crewvineai.com/mcp`.

### Cursor

加入至 `~/.cursor/mcp.json` ([範例](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

加入至 `.vscode/mcp.json` ([範例](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

加入至 `~/.codex/config.toml` ([範例](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### 命令列，無須 MCP 用戶端

Node.js ≥ 22.12

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # stdio · local · read-only
```

## 在 Glama 查看工具、評分並線上試用

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

[Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) · [MCP Inspector](https://glama.ai/mcp/inspector)

## 試著這樣問

- 找出本週刊登、年薪至少 15 萬美元的 5 個遠端產品經理職缺，附來源與應徵連結。
- 柏林有哪些公司在徵機器學習工程師？按公司整理。
- 找多倫多初階資料分析師職缺，要求年資不超過兩年。
- 找 5 個可在中國遠端、用中文工作且不要求英文的產品經理職缺，附來源與應徵連結。

## 訪客工具

`jobs` · `account` · `job_detail`

| `jobs` | 功能 |
| --- | --- |
| `search` | 依關鍵字、地點、遠端地區、工作模式、薪資、類型、年資、簽證擔保、語言及刊登日期篩選，一次最多 5 組。 |
| `detail` | 一次最多 20 個職缺的全文、薪資、要求、來源及應徵連結。 |
| `similar` | 類似職缺 |
| `recommend` | 用日常用語說明職務、地點和薪資偏好 |
| `stats`, `list_collections`, `collection` | 職缺總數、國家及依職務與地區整理的精選集 |
| `company` | 公司職缺與徵才頁 |

- `account` — 方案與各操作的輸入格式
- `job_detail` — 在支援 MCP 小工具的用戶端顯示職缺

**OAuth** · 在瀏覽器逐項授權後，即可比對、撰寫和調整履歷，準備與追蹤應徵進度，管理通知和訊息。送出前須經你確認，外部申請由你在雇主網站送出。

## 使用額度

匿名每分鐘 100 單位、每天 2,000 單位，登入後每個帳號每天 20,000 單位。每次搜尋或每個職缺 ID 計 1 單位。遇到 429 請依 Retry-After 等待。

## 資料與授權

[CSV · 資料與授權](data/)

公開報告採 CC BY 4.0，請註明下方來源。職缺歸雇主所有，應徵前請核對原文。指南和範例採 MIT 授權。

> Source: Crewvine (crewvineai.com)

## 聯絡

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [隱私權](https://crewvineai.com/zh-tw/privacy) · [條款](https://crewvineai.com/zh-tw/terms)
