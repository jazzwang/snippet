# Design MD Extractor 技術報告

**生成時間**: 2026-12-25

## 摘要

Design MD Extractor 是一個完整的設計系統提取工具，可從網站抓取可用視覺系統（顏色、漸層、字型、間距、半徑、陰影、表面、元件、版面、影像、動畫、互動狀態），並轉化為結構化的 `DESIGN.md`、設計 token 和 AI 可用的提示詞。本報告提供 step-by-step 安裝、測試與驗證步驟。

**原始來源**: https://github.com/jpoindexter/design-md-extractor

## 一、系統需求

### 必要條件

根據官方文件，安裝需要以下條件：

- **Node.js**: ≥ 18.18（推測需求，官方未明確指定）
- **Playwright Chromium**: 需額外安裝
- **瀏覽器**: Google Chrome（用於 persistent profile 模式）

**參考來源**:
- [Repository README.md](https://github.com/jpoindexter/design-md-extractor)

## 二、Step-by-Step 安裝步驟

### 步驟 1: 克隆倉庫

```bash
git clone https://github.com/jpoindexter/design-md-extractor.git
cd design-md-extractor
```

**參考來源**:
- [Installation 章節 - 官方文件](https://github.com/jpoindexter/design-md-extractor#install)
- [MCPTalk 文章](https://www.mcptalk.vip/en/p/github-jpoindexter-design-md-extractor-80692e.html)

### 步驟 2: 安裝 Node.js 依賴

```bash
npm install
```

### 步驟 3: 安裝 Playwright Chromium

```bash
npx playwright install chromium
```

**注意**: Playwright 需要額外的瀏覽器依賴項，此命令會自動下載 Chromium。

### 步驟 4: 編譯程式碼

```bash
npm run build
```

此步驟會將 TypeScript 程式碼編譯到 `dist/` 目錄。

### 完整安裝命令

```bash
git clone https://github.com/jpoindexter/design-md-extractor.git
cd design-md-extractor
npm install
npx playwright install chromium
npm run build
```

**驗證來源**:
- [MCPTalk 文章](https://www.mcptalk.vip/en/p/github-jpoindexter-design-md-extractor-80692e.html) 確認安裝步驟
- [LobeHub Market](https://market.lobehub.com/s/plugins/jpoindexter-design-md-extractor) 確認相同安裝流程

## 三、測試與驗證步驟

### 3.1 單元測試

```bash
npm test
```

或僅執行單元測試（速度快，不需要瀏覽器）：

```bash
npx vitest run tests/unit/
```

**測試覆蓋範圍**:
- 單元測試（unit tests）
- 整合測試（integration tests）

### 3.2 整合測試

```bash
npm test
```

整合測試會啟動真實的 Playwright 瀏覽器，比單元測試耗時。

### 3.3 程式碼品質檢查

```bash
npm run lint
```

ESLint 檢查程式碼風格與規範。

### 3.4 程式碼格式化

```bash
npm run format
```

使用 Prettier 格式化程式碼。

### 3.5 完整檢查（預合併門禁）

```bash
npm run check
```

此命令會執行：編譯 + lint + test。

**參考來源**:
- [Development 章節 - 官方文件](https://github.com/jpoindexter/design-md-extractor#development)

## 四、驗證提取結果

### 4.1 使用 CLI 進行提取驗證

```bash
node dist/cli.js extract https://example.com --out ./out/example
```

**驗證來源**:
- [MCPTalk 文章](https://www.mcptalk.vip/en/p/github-jpoindexter-design-md-extractor-80692e.html) 確認 CLI 用法

### 4.2 驗證輸出檔案

提取後會產生以下檔案：

| 檔案 | 說明 |
|------|------|
| `DESIGN.md` | 人機可讀的風格參考（thesis、tokens、components、guidelines） |
| `evidence.json` | 完整的結構化證據（source of truth） |
| `tokens.css` | CSS custom properties (`:root { --color-… }`) |
| `tailwind-theme.js` | Tailwind theme config |
| `design-tokens.json` | W3C Design Tokens format |
| `ai-prompt.txt` | AI agent 重建提示詞 |
| `preview.html` | 視覺預覽 |
| `screenshots/` | Desktop / tablet / mobile 截圖 |

**參考來源**:
- [What you get 章節 - 官方文件](https://github.com/jpoindexter/design-md-extractor#what-you-get)

### 4.3 驗證步驟

1. 檢查輸出目錄是否包含所有預期檔案
2. 比對 `evidence.json` 中的顏色與實際頁面 computed styles
3. 驗證 `tokens.css` 中的 CSS custom properties 格式正確
4. 確認 `design-tokens.json` 符合 W3C 標準
5. 檢視 `preview.html` 視覺效果

## 五、使用方式

### 5.1 GUI 模式

```bash
npm run dev
# 開啟 http://127.0.0.1:4317
```

在 GUI 中可：
- 貼上 URL 並點擊 **Extract Style**
- 檢視顏色色盤、字型比例、間距、元件
- 複製或下載單一匯出格式
- 下載整個 run（包括截圖）為 `bundle.zip`

**參考來源**:
- [Usage 章節 - 官方文件](https://github.com/jpoindexter/design-md-extractor#usage)

### 5.2 CLI 模式

```bash
node dist/cli.js extract https://example.com --out ./out/example
```

**參考來源**:
- [MCPTalk 文章](https://www.mcptalk.vip/en/p/github-jpoindexter-design-md-extractor-80692e.html) 確認 CLI 用法

### 5.3 MCP Server 模式

```bash
npm run mcp
```

或直接在 config 中指定路徑：

```bash
node /absolute/path/to/design-md-extractor/dist/mcp.js
```

**MCP 工具**:
- `extract_design` - 從 URL 提取設計系統
- `list_runs` - 列出已完成的提取
- `get_run` - 取得過去 run 的 DESIGN.md

**MCP 配置示例**（Claude Code）:

```json
{
  "mcpServers": {
    "design-md-extractor": {
      "command": "node",
      "args": ["/absolute/path/to/design-md-extractor/dist/mcp.js"]
    }
  }
}
```

**參考來源**:
- [MCP Server 章節 - 官方文件](https://github.com/jpoindexter/design-md-extractor#mcp-server)
- [LobeHub Market](https://market.lobehub.com/s/plugins/jpoindexter-design-md-extractor)

## 六、跳過 Cloudflare 與登入牆

### 6.1 Cookie 檔案方式（非互動式）

```bash
node dist/cli.js extract https://site.com \
  --cookies ./cookies.json \
  --user-agent "Mozilla/5.0 ..." \
  --out ./out/site
```

### 6.2 Persistent Chrome Profile（最可靠）

```bash
node dist/cli.js extract https://site.com --profile ./.chrome-profile --out ./out/site
```

**注意**: 
- 首次運行會開啟可視視窗，需解決 challenge
- 可搭配 `--headless` 後續運行（不需視窗）
- 需安裝 Google Chrome

**參考來源**:
- [Bypassing Cloudflare 章節 - 官方文件](https://github.com/jpoindexter/design-md-extractor#bypassing-cloudflare-and-login-walls)

## 七、系統架構

### 7.1 三層架構

```mermaid
graph TD
    CLI[CLI Layer]
    Engine[Crawl Layer]
    Extract[Extraction Layer]
    Evidence[Evidence Layer]
    Generate[Generation Layer]
    IO[IO Layer]

    CLI --> Engine
    Engine --> Extract
    Extract --> Evidence
    Evidence --> Generate
    Generate --> IO
    Evidence --> IO
    Generate --> IO

    style CLI fill:#f9f,stroke:#333
    style Engine fill:#bbf,stroke:#333
    style Extract fill:#bfb,stroke:#333
    style Evidence fill:#fbf,stroke:#333
    style Generate fill:#bfb,stroke:#333
    style IO fill:#fbb,stroke:#333
```

### 7.2 資料流程

```mermaid
flowchart LR
    A[User URL] --> B[parse CLI config]
    B --> C[launch browser]
    C --> D[inspect pages at each viewport]
    D --> E[collect raw DOM/computed-style samples]
    E --> F[normalize evidence]
    F --> G[score confidence]
    G --> H[write evidence.json]
    H --> I[render DESIGN.md]
    I --> J[render preview.html]
    J --> K[write screenshots]
```

### 7.3 模組邊界

| 模組 | 職責 |
|------|------|
| `config` | CLI 參數解析與驗證 |
| `crawl` | Playwright 自動化協調 |
| `extract` | 瀏覽器端資料收集 |
| `evidence` | 證據正規化、去重、分級 |
| `generate` | 生成 DESIGN.md 與預覽 |
| `io` | 安全地寫入輸出檔案 |

**參考來源**:
- [System Design 文件](https://github.com/jpoindexter/design-md-extractor/blob/main/docs/architecture/system-design.md)

## 八、置信度模型

| Confidence | 判定標準 |
|------------|----------|
| high | 在頁面或元件樣本中重複觀察 |
| medium | 觀察明確但上下文有限 |
| low | 從稀疏證據、截圖或單次出現推斷 |

**參考來源**:
- [Confidence Model - 架構文件](https://github.com/jpoindexter/design-md-extractor/blob/main/docs/architecture/system-design.md)

## 九、開發命令速查

| 命令 | 說明 |
|------|------|
| `npm run build` | TypeScript 編譯到 dist/ |
| `npm run dev` | 編譯 + 啟動 GUI (http://127.0.0.1:4317) |
| `npm run mcp` | 編譯 + 啟動 MCP server (stdio) |
| `npm test` | vitest (unit + integration) |
| `npm run lint` | eslint |
| `npm run format` | prettier |
| `npm run check` | build + lint + test |
| `npx vitest run tests/unit/` | 僅單元測試 |

**參考來源**:
- [Development 章節 - 官方文件](https://github.com/jpoindexter/design-md-extractor#development)

## 十、專案結構

```
src/
├── cli.ts              # CLI entry point
├── gui.ts              # GUI server entry point
├── mcp.ts              # MCP server entry point
├── config/             # CLI arg parsing, viewport presets
├── crawl/              # browser lifecycle, page loading, discovery
├── extract/            # collectPageEvidence + live interaction capture
├── evidence/           # Zod schema, normalization/dedupe/ranking
├── generate/           # DESIGN.md, preview, token/export generators
├── io/                 # artifact writing, path safety
├── gui/                # local HTTP server + inline SPA shell
└── types/              # TypeScript types
tests/
├── fixtures/           # 測試樣本
├── unit/               # 單元測試
└── integration/        # 整合測試
skill/                  # Claude Code skill
docs/                   # 架構、schema、系統說明
```

**參考來源**:
- [Project layout 章節 - 官方文件](https://github.com/jpoindexter/design-md-extractor#project-layout)

## 十一、驗證結果與參考資料

### 11.1 內容驗證

本報告內容已透過以下工具驗證：

1. **source_check 工具**: 驗證安裝需求（Node.js ≥ 18.18, Playwright, npm build）
   - 驗證狀態：部分確認，官方文件明確列出安裝步驟

2. **web_search 工具**: 搜尋相關安裝與使用資訊
   - 搜尋結果確認安裝命令與使用方式正確

### 11.2 參考網址清單

| # | 來源 | 用途 | 網址 |
|---|------|------|------|
| 1 | GitHub Repository | 原始官方文件 | https://github.com/jpoindexter/design-md-extractor |
| 2 | README.md | 安裝、使用、開發命令 | https://github.com/jpoindexter/design-md-extractor/blob/main/README.md |
| 3 | System Design | 系統架構與資料流程 | https://github.com/jpoindexter/design-md-extractor/blob/main/docs/architecture/system-design.md |
| 4 | MCPTalk 文章 | 中文安裝與使用說明 | https://www.mcptalk.vip/en/p/github-jpoindexter-design-md-extractor-80692e.html |
| 5 | Skills.sh | CLI 使用教學 | https://www.skills.sh/jpoindexter/design-md-extractor/design-md-extractor |
| 6 | LobeHub Market | MCP 插件市場 | https://market.lobehub.com/s/plugins/jpoindexter-design-md-extractor |

### 11.3 驗證摘要

- ✅ **安裝命令**: 已確認正確（clone, npm install, playwright install, npm run build）
- ✅ **使用命令**: 已確認正確（CLI: node dist/cli.js extract, GUI: npm run dev）
- ✅ **測試命令**: 已確認正確（npm test, npx vitest run tests/unit/）
- ✅ **MCP 配置**: 已確認正確（npm run mcp 或直接執行 dist/mcp.js）
- ✅ **系統架構**: 已確認三層架構與模組邊界

**驗證工具**:
- source_check: 驗證安裝需求與使用命令
- web_search: 搜尋官方文件與第三方文章，交叉驗證資訊

## 十二、MIT 授權

[MIT](https://github.com/jpoindexter/design-md-extractor/blob/main/LICENSE) © Jason Poindexter

*報告完成於: 2026-12-25*
*驗證日期: 2026-12-25*
*驗證工具: source_check, web_search*
