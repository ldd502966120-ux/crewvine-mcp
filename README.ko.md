[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-BR.md)

# Crewvine — AI 비서와 일자리 찾기

Claude, ChatGPT, Cursor, Codex 등 MCP 클라이언트에서 로그인 없이 185개국의 채용 공고 30만 건 이상을 무료로 검색하세요.

- MCP · `https://crewvineai.com/mcp` (Streamable HTTP · OAuth / 계정 기능 인증)
- CLI: [`crewvineai`](https://www.npmjs.com/package/crewvineai)
- REST API: [OpenAPI](https://crewvineai.com/openapi.json) · [llms.txt](https://crewvineai.com/llms.txt)
- [Crewvine](https://crewvineai.com/ko) · [연결 안내](https://crewvineai.com/ko/ai)
- [Crewvine Quick Apply · Chrome](https://chromewebstore.google.com/detail/akhkeoiccomppdmddkbcahijmcbmhkid) — Lever와 Greenhouse 양식 자동 입력
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine) · `com.crewvineai/crewvine` · [Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

기업 채용 페이지와 공개 채용 시스템의 공고에 원문과 지원 링크를 제공합니다. 이 저장소에는 안내서, 설정 예시, 에이전트 스킬과 공개 보고서가 있습니다. 서버 코드는 비공개입니다. (Greenhouse, Lever, Ashby, Workable)

## 연결 방법

### Claude

- **claude.ai / Claude Desktop**: Settings → Connectors → Add custom connector → 붙여넣기 `https://crewvineai.com/mcp`.
- **Claude Code**:

  ```sh
  claude mcp add --transport http crewvine https://crewvineai.com/mcp
  ```

### ChatGPT

개발자 모드 켜기 → Settings → Apps & Connectors → Create → 붙여넣기 `https://crewvineai.com/mcp`.

### Cursor

설정 추가 위치 `~/.cursor/mcp.json` ([예시](examples/cursor-mcp.json)):

```json
{ "mcpServers": { "crewvine": { "url": "https://crewvineai.com/mcp" } } }
```

### VS Code

설정 추가 위치 `.vscode/mcp.json` ([예시](examples/vscode-mcp.json)):

```json
{ "servers": { "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" } } }
```

### Codex CLI

설정 추가 위치 `~/.codex/config.toml` ([예시](examples/codex-config.toml)):

```toml
[mcp_servers.crewvine]
url = "https://crewvineai.com/mcp"
```

### 명령줄에서 사용하기(MCP 클라이언트 불필요)

Node.js ≥ 22.12

```sh
npx crewvineai search "ios" --remote --salary 120000 --days 30 --json
npm i -g crewvineai
crewvine search "data engineer" --country US --type full_time --json
crewvine show <id>
crewvine similar <id>
crewvine mcp        # stdio · local · read-only
```

## Glama에서 도구와 평가를 확인하고 온라인으로 테스트하기

[![Crewvine on Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine/badges/score.svg)](https://glama.ai/mcp/connectors/com.crewvineai/crewvine)

[Glama](https://glama.ai/mcp/connectors/com.crewvineai/crewvine) · [MCP Inspector](https://glama.ai/mcp/inspector)

## 이렇게 물어보세요

- 이번 주에 올라온 연봉 15만 달러 이상 원격 프로덕트 매니저 공고 5건을 출처와 지원 링크와 함께 보여 줘.
- 베를린에서 머신러닝 엔지니어를 채용하는 기업별로 공고를 정리해 줘.
- 토론토에서 요구 경력이 2년 이하인 초급 데이터 분석가 공고를 찾아줘.
- 중국에서 원격으로 중국어로 일할 수 있고 영어가 필요 없는 프로덕트 매니저 공고 5건을 출처와 지원 링크와 함께 찾아줘.

## 게스트 도구

`jobs` · `account` · `job_detail`

| `jobs` | 기능 |
| --- | --- |
| `search` | 키워드, 위치, 원격 근무 지역, 근무 방식, 급여, 고용 형태, 경력, 비자 지원, 언어, 게시일로 필터링. 한 번에 최대 5개 검색. |
| `detail` | 최대 20개 공고의 전문, 급여, 요건, 원문 및 지원 링크 |
| `similar` | 유사 공고 |
| `recommend` | 원하는 직무, 지역과 급여를 자연어로 입력 |
| `stats`, `list_collections`, `collection` | 공고 수, 국가, 직무 및 지역별 모음 |
| `company` | 기업별 공고와 채용 페이지 |

- `account` — 요금제 및 작업별 입력 형식
- `job_detail` — MCP 위젯 지원 클라이언트에 공고 표시

**OAuth** · 브라우저에서 각 권한을 승인하면 이력서 매칭, 작성 및 수정, 지원 준비와 진행 상황 확인, 알림 및 메시지 관리가 가능합니다. 제출 전 사용자 확인이 필요하며 외부 지원은 회사 사이트에서 직접 제출합니다.

## 사용 한도

익명은 분당 100단위, 하루 2,000단위이며 로그인하면 계정당 하루 20,000단위입니다. 검색 또는 공고 ID당 1단위입니다. 429 응답 시 Retry-After에 따라 기다리세요.

## 데이터와 라이선스

[CSV · 데이터와 라이선스](data/)

공개 보고서는 CC BY 4.0입니다. 아래 출처를 표시하세요. 공고는 고용주 소유이므로 지원 전 원문을 확인하세요. 안내서와 예시는 MIT 라이선스를 따릅니다.

> Source: Crewvine (crewvineai.com)

## 문의

[contact@crewvineai.com](mailto:contact@crewvineai.com) · [개인정보 처리방침](https://crewvineai.com/ko/privacy) · [약관](https://crewvineai.com/ko/terms)
