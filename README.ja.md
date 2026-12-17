[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — AI アシスタントと仕事探し

Claude、ChatGPT、Cursor、Codex などの MCP クライアントから、185 か国の求人 30 万件以上を登録不要で無料検索できます。

- MCP · `https://crewvineai.com/mcp` (Streamable HTTP · OAuth / アカウント機能の認証)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai)
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- [Crewvine](https://crewvineai.com/ja) · [接続ガイド](https://crewvineai.com/ja/ai)
- [Crewvine Quick Apply · Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) — Lever と Greenhouse のフォームに自動入力
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine) · `com.crewvineai/crewvine` · [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

求人は企業の採用ページと公開採用システムから取得し、原文と応募先を掲載します。このリポジトリはガイド、設定例、エージェントスキルと公開レポートを収録しています。サーバーは非公開です。 (Greenhouse, Lever, Ashby, Workable)

## 接続方法

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → 貼り付け `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

開発者モードを有効にする → Settings → Apps & Connectors → Create → 貼り付け `https://crewvineai.com/mcp`.

### Cursor

追加先 `~/.cursor/mcp.json` ([例](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

追加先 `.vscode/mcp.json` ([例](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

追加先 `~/.codex/config.toml` ([例](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### コマンドライン（MCP クライアント不要）

Node.js ≥ 22.12

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # stdio · local · read-only
```

## Glama でツールと評価を確認し、オンラインで試す

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

[Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) · [MCP Inspector](https://glama.ai/mcp/inspector)

## 質問例

- 今週掲載された年収 15 万米ドル以上のリモートのプロダクトマネージャー求人を 5 件、出典と応募先付きで教えて。
- ベルリンの機械学習エンジニア求人を企業別に整理して。
- トロントで経験要件が 2 年以下の初級データアナリスト求人を探して。
- 中国からリモート勤務でき、英語不要で中国語を使うプロダクトマネージャー求人を 5 件、出典と応募先付きで探して。

## ゲスト用ツール

`jobs` · `account` · `job_detail`

| `jobs` | 機能 |
| --- | --- |
| `search` | キーワード、勤務地、リモート対象地域、勤務形態、給与、雇用形態、経験、ビザ支援、言語、掲載日で絞り込み。最大 5 検索を一括実行。 |
| `detail` | 最大 20 件の全文、給与、要件、掲載元と応募先 |
| `similar` | 類似求人 |
| `recommend` | 希望職種・勤務地・給与を自然な文章で指定 |
| `stats`, `list_collections`, `collection` | 求人数、国、職種や地域別の特集 |
| `company` | 企業の求人と採用ページ |

- `account` — プランと各操作の入力形式
- `job_detail` — MCP ウィジェット対応クライアント内で求人を表示

**OAuth** · ブラウザーで権限ごとに承認すると、履歴書の照合・作成・調整、応募準備・進捗確認、通知とメッセージの管理ができます。送信前に本人の確認が必要です。外部応募は企業サイトで本人が送信します。

## 利用上限

匿名では毎分 100、毎日 2,000 単位。ログイン後はアカウントごとに毎日 20,000 単位。検索 1 回または求人 ID 1 件につき 1 単位。429 の場合は Retry-After に従ってください。

## データとライセンス

[CSV · データとライセンス](data/)

公開レポートは CC BY 4.0 です。下記の出典を明記してください。求人情報は雇用主に帰属します。応募前に原文を確認してください。ガイドと例は MIT ライセンスです。

> Source: Crewvine (crewvineai.com)

## お問い合わせ

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [プライバシー](https://crewvineai.com/ja/privacy) · [利用規約](https://crewvineai.com/ja/terms)
