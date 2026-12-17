[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — 让 AI 帮你找工作

通过 Claude、ChatGPT、Cursor、Codex 等 MCP 客户端搜索 185 个国家的 30 万+ 在招职位，免费且无需登录。

- MCP · `https://crewvineai.com/mcp` (Streamable HTTP · OAuth / 账号功能需授权)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai)
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- [Crewvine](https://crewvineai.com/zh-cn) · [接入指南](https://crewvineai.com/zh-cn/ai)
- [Crewvine Quick Apply · Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) — 自动填写 Lever 和 Greenhouse 表单
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine) · `com.crewvineai/crewvine` · [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

职位来自雇主招聘官网和公开招聘系统，结果附原文与投递链接。仓库提供指南、配置示例、助手技能和公开报告，服务端未开源。 (Greenhouse, Lever, Ashby, Workable)

## 接入方法

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → 粘贴 `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

先开启开发者模式 → Settings → Apps & Connectors → Create → 粘贴 `https://crewvineai.com/mcp`.

### Cursor

添加到 `~/.cursor/mcp.json` ([示例](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

添加到 `.vscode/mcp.json` ([示例](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

添加到 `~/.codex/config.toml` ([示例](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### 命令行，无需 MCP 客户端

Node.js ≥ 22.12

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # stdio · local · read-only
```

## 在 Glama 查看工具、评分并在线试用

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

[Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) · [MCP Inspector](https://glama.ai/mcp/inspector)

## 试着这样问

- 帮我找本周发布、年薪至少 15 万美元的 5 个远程产品经理职位，附来源和申请链接。
- 柏林有哪些公司在招机器学习工程师？按公司归类。
- 找多伦多的初级数据分析岗位，要求的经验不超过两年。
- 找 5 个可在中国远程、用中文工作、不要求英语的产品经理职位，列出来源和投递链接。

## 访客工具

`jobs` · `account` · `job_detail`

| `jobs` | 功能 |
| --- | --- |
| `search` | 按关键词、地点、远程地区、工作方式、薪资、类型、经验、签证担保、语言和发布日期筛选，一次最多 5 组。 |
| `detail` | 一次最多 20 个职位的全文、薪资、要求、来源和申请链接。 |
| `similar` | 相似职位 |
| `recommend` | 用日常语言描述职位、地点和薪资偏好 |
| `stats`, `list_collections`, `collection` | 职位总数、国家和按职位及地区整理的合集 |
| `company` | 公司在招职位和招聘官网 |

- `account` — 套餐及各操作的输入格式
- `job_detail` — 在支持 MCP 组件的客户端展示职位

**OAuth** · 在浏览器逐项授权后，可以匹配、起草和调整简历，准备和跟踪申请，管理提醒与消息。提交前需你确认，外站申请由你在雇主网站提交。

## 用量限制

匿名每分钟 100 单位、每天 2,000 单位，登录后每个账号每天 20,000 单位。每次搜索或每个职位 ID 计 1 单位。遇到 429 按 Retry-After 等待。

## 数据与许可

[CSV · 数据与许可](data/)

公开报告采用 CC BY 4.0，请注明下方来源。职位归雇主所有，投递前请核对原文。指南和示例采用 MIT 许可。

> Source: Crewvine (crewvineai.com)

## 联系

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [隐私](https://crewvineai.com/zh-cn/privacy) · [条款](https://crewvineai.com/zh-cn/terms)
