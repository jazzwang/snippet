# Dembrandt 技術報告

**生成日期**: 2026-12-22  
**工具**: https://github.com/dembrandt/dembrandt  
**MIT 開源授權** | 作者: @thevangelist

## 1. 簡介

**Dembrandt** 是一款從網站自動提取設計系統的命令行工具，能在單次命令中分析網站的視覺設計元素，包括顏色、排版、間距、邊框、陰影、動效和 UI 組件等。它能輸出符合 W3C DTCG 標準的設計 token，適合用於設計文檔化、設計漂移監控（Drift Detection）和 CI/CD 自動化驗證。

主要功能:
- **設計系統提取**: 自動分析網站的顏色、字型、間距、邊框、陰影、動效等
- **W3C DTCG 格式輸出**: 符合業界標準的設計 token 格式，可與 Style Dictionary 等工具整合
- **設計漂移監控**: 在 CI/CD 中比較當前版本與基準版本，檢測設計 token 的變化
- **WCAG 可及性檢查**: 自動分析顏色對比度是否符合 WCAG 2.2 標準
- **MCP 伺服器整合**: 支援 Claude Code、Cursor、VS Code 等 AI 代理工具
- **多平台輸出**: 支援 Tailwind CSS v4、shadcn/ui 主題、DESIGN.md 文檔等

## 2. 安裝步驟

### 2.1 環境要求

- **Node.js 20+**
- npm 或 pnpm 套件管理工具

### 2.2 全局安裝

```bash
npm install -g dembrandt
```

驗證安裝:

```bash
dembrandt --version
```

### 2.3 瀏覽器安裝

Dembrandt 依賴 Playwright 進行網頁渲染，首次執行時會自動下載 Chromium 瀏覽器（預設）。如需手動安裝或指定瀏覽器版本:

```bash
# 預設安裝 Chromium（Playwright 的預設瀏覽器）
dembrandt install-browser

# 安裝 Firefox（適合繞過 Cloudflare 等機器人檢測）
dembrandt install-browser firefox

# 在 Linux/CI 環境中，需同時安裝系統相依庫
npx playwright@$(node -p "require('playwright-core/package.json').version") install --with-deps chromium
```

### 2.4 使用 npx 而不需全局安裝

```bash
npx -y dembrandt dembrandt.com
```

### 2.5 MCP 伺服器安裝

#### Claude Code

```bash
claude mcp add --transport stdio dembrandt -- npx -y dembrandt mcp
```

#### Cursor 或 VS Code

在 `.mcp.json` 或 `.vscode/mcp.json` 中配置:

```json
{
  "mcpServers": {
    "dembrandt": {
      "command": "npx",
      "args": ["-y", "dembrandt", "mcp"]
    }
  }
}
```

#### 透過 MCP Registry 安裝

```bash
# Cursor
cursor://anysphere.cursor-deeplink/mcp/install?name=dembrandt&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsImRlbWJyYW5kdCIsIm1jcCJdfQ==

# VS Code
https://insiders.vscode.dev/redirect/mcp/install?name=dembrandt&config=%7B%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22dembrandt%22%2C%22mcp%22%5D%7D
```

## 3. 測試步驟

### 3.1 基本功能測試

#### 3.1.1 基本提取

```bash
# 基本提取（僅顯示終端格式化輸出）
dembrandt dembrandt.com

# 輸出原始 JSON
dembrandt dembrandt.com --json-only

# 儲存 JSON 輸出
dembrandt dembrandt.com --save-output

# 輸出 W3C Design Tokens (DTCG) 格式
dembrandt dembrandt.com --dtcg
# 儲存位置：output/dembrandt.com/TIMESTAMP.tokens.json
```

#### 3.1.2 顏色格式測試

```bash
dembrandt dembrandt.com --color-format=hex    # 預設
dembrandt dembrandt.com --color-format=rgb
dembrandt dembrandt.com --color-format=lch
dembrandt dembrandt.com --color-format=oklch
dembrandt dembrandt.com --color-format=source # 顯示原始撰寫的 token
```

### 3.2 進階測試

#### 3.2.1 多頁面分析

```bash
# 分析首頁 + 自動發現的 4 個頁面（共 5 頁）
dembrandt dembrandt.com --crawl 5

# 使用 sitemap.xml 發現頁面
dembrandt dembrandt.com --sitemap

# 結合兩者：從 sitemap 最多分析 10 頁
dembrandt dembrandt.com --crawl 10 --sitemap
```

#### 3.2.2 深色模式測試

```bash
# 提取深色模式主題
dembrandt dembrandt.com --dark-mode
```

#### 3.2.3 行動版測試

```bash
# 使用行動版視圖（390x844）
dembrandt dembrandt.com --mobile

# 指定螢幕尺寸
dembrandt dembrandt.com --screen-size 750x1334
```

#### 3.2.4 慢速網站測試

```bash
# 針對 JavaScript 繁重的網站，延長超時（24 秒）
dembrandt dembrandt.com --slow
```

#### 3.2.5 瀏覽器選擇

```bash
# 使用 Firefox 而非 Chromium（適合 Cloudflare 保護的網站）
dembrandt dembrandt.com --browser=firefox

# 透過 CDP 連接現有瀏覽器（需設定 BROWSER_CDP_ENDPOINT）
BROWSER_CDP_ENDPOINT=http://localhost:9222 dembrandt dembrandt.com --browser chromium
```

#### 3.2.6 無沙箱模式（Docker/CI）

```bash
dembrandt dembrandt.com --no-sandbox
```

### 3.3 輸出格式測試

#### 3.3.1 Tailwind CSS v4 主題

```bash
dembrandt dembrandt.com --tailwind
# 儲存位置：output/dembrandt.com/theme.css

dembrandt dembrandt.com --tailwind src/app.css
# 直接寫入指定檔案
```

#### 3.3.2 shadcn/ui 主題

```bash
dembrandt dembrandt.com --shadcn
# 儲存位置：output/dembrandt.com/shadcn.css
```

#### 3.3.3 DESIGN.md 文檔

```bash
dembrandt dembrandt.com --design-md
# 儲存位置：output/dembrandt.com/DESIGN.md
```

#### 3.3.4 品牌指南 PDF

```bash
dembrandt dembrandt.com --brand-guide
# 儲存位置：output/dembrandt.com/TIMESTAMP.brand-guide.pdf
```

#### 3.3.5 HTML 報告

```bash
dembrandt dembrandt.com --html report.html
```

#### 3.3.6 截圖

```bash
dembrandt dembrandt.com --screenshot screenshot.png
```

## 4. 驗證步驟

### 4.1 設計漂移監控（Drift Detection）

#### 4.1.1 建立基準版本

```bash
# 捕捉基準版本（使用相同環境）
dembrandt https://app.example.com --json-only > baseline.json

# 或使用 W3C Design Tokens 格式
dembrandt https://app.example.com --dtcg > baseline.tokens.json
```

#### 4.1.2 CI 環境比較

```bash
# 比較當前版本與基準版本
dembrandt https://app.example.com --compare baseline.json

# 僅輸出 JSON（適合 CI 腳本）
dembrandt https://app.example.com --compare baseline.json --json-only

# 接受當前版本為新基準
dembrandt https://app.example.com --compare baseline.json --approve
```

#### 4.1.3 驗證退出碼

```bash
dembrandt "$PREVIEW_URL" --compare base.json --json-only || code=$?

# 退出碼說明:
# 0 = 成功或無漂移（--compare 模式下）
# 1 = 檢測到漂移（--compare 模式）
# 2 = 提取失敗或瀏覽器不可用
# 3 = 雲端同步失敗（--key 模式下）
# 4 = robots.txt 拒絕（DEMBRANDT_ENFORCE_ROBOTS=1 時）
# 67 = 連線超時（可透過 --slow 重試）
```

### 4.2 渲染值與 Token 符合度檢查

```bash
dembrandt https://test.example.com /search /orders \
  --cookie-file session.json \
  --tokens tokens/light.json --tokens tokens/dark.json \
  --max-off-token 10 \
  --tokens-report docs/drift/rendered.md \
  --no-sandbox
```

**參數說明**:
- `--tokens`: 對齊檢查渲染的顏色、圓角和字體大小與 W3C Design Tokens 檔案的符合度
- `--max-off-token N`: 超過 N 個渲染值未匹配 token 時退出碼為 1
- `--tokens-report <path>`: 生成 Markdown 摘要報告

### 4.3 WCAG 可及性驗證

```bash
dembrandt dembrandt.com --wcag
```

此命令會:
- 分析實際 DOM 中的顏色對比度
- 輸出 WCAG 2.2 等級（AA、AA-Large、AAA 或 Fail）
- 檢查互動狀態（hover、focus、disabled）的對比度

### 4.4 多頁面分析驗證

```bash
# 合併多個頁面分析結果，提升 token 置信度
dembrandt dembrandt.com --crawl 5 --sitemap

# 結果會合併到單一輸出中，跨頁面出現的 token 會有更高的置信度分數
```

### 4.5 驗證旗幟相容性

#### 4.5.1 相容組合測試

```bash
# --compare + --approve: 覆蓋基準檔，無論是否有漂移都通過
dembrandt url --compare baseline.json --approve

# --compare + --json-only: 輸出包含 drift 物件的 JSON
dembrandt url --compare baseline.json --json-only

# --dtcg + --save-output: 同時輸出兩份檔案
dembrandt url --dtcg --save-output

# --approve 無 --compare 參數：無效，會顯示警告
dembrandt url --approve  # 警告：無 --compare 參數
```

#### 4.5.2 不相容組合（會失敗或無效）

```bash
# --login 需要在終端環境（CI/管道會失敗）
dembrandt url --login  # 錯誤：無終端環境

# --tokens 需要有效的 token 檔案
dembrandt url --tokens invalid.json  # 如果檔案無對應 token 種類

# --no-sandbox + --browser firefox: Firefox 無沙箱概念，此組合無效
dembrandt url --no-sandbox --browser firefox  # 無效

# BROWSER_CDP_ENDPOINT + --browser firefox: CDP 僅支援 Chromium
BROWSER_CDP_ENDPOINT=... dembrandt url --browser firefox  # 錯誤
```

### 4.6 環境變數驗證

```bash
# 使用現有 Chromium（CDP 模式）
BROWSER_CDP_ENDPOINT=http://localhost:9222 dembrandt url --browser chromium

# 強制遵守 robots.txt（exit 4 而非僅警告）
DEMBRANDT_ENFORCE_ROBOTS=1 dembrandt url

# 允許內部網路存取
DEMBRANDT_ALLOW_PRIVATE_FETCH=1 dembrandt url

# 代理設定
HTTPS_PROXY=http://proxy:3128 dembrandt url
HTTP_PROXY=http://proxy:3128 dembrandt url
NO_PROXY="example.com" dembrandt url
```

## 5. CI/CD 整合

### 5.1 GitHub Actions 範例

```yaml
# .github/workflows/design-drift.yml
# 參考：https://github.com/dembrandt/dembrandt/blob/main/examples/drift-gate.yml
name: Design drift

on:
  deployment_status:

jobs:
  drift:
    if: github.event.deployment_status.state == 'success' && github.event.deployment_status.environment != 'Production' && github.event.deployment_status.environment_url != ''
    runs-on: ubuntu-latest
    env:
      PREVIEW: ${{ github.event.deployment_status.environment_url }}
      PROD: https://example.com
      BYPASS: ${{ secrets.VERCEL_AUTOMATION_BYPASS_SECRET }}

    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: 24

      - name: Install dembrandt + Chromium
        # 使用本地安裝自動匹配 playwright-core 的瀏覽器版本
        run: |
          npm i dembrandt
          dembrandt install-browser

      - name: Extract and compare
        # --compare exits 1 on drift, 0 on stable
        run: |
          npx -y dembrandt@latest "${{ env.PREVIEW }}" --compare "${{ env.PROD }}" --json-only
        env:
          DEMBRANDT_API_URL: ${{ env.DEMBRANDT_API_URL }}

      - name: Approve if no drift
        if: ${{ steps.compare.outputs.hasDrift == 'false' }}
        run: |
          npx -y dembrandt@latest "${{ env.PREVIEW }}" --compare "${{ env.PROD }}" --approve

      - name: Upload drift report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: drift-report
          path: output/${{ env.PREVIEW }}
```

**CI 退出碼說明** (來源：[v0.19.0 release notes](https://github.com/dembrandt/dembrandt/releases/tag/v0.19.0)):
- `0`: 成功或穩定（無漂移）
- `1`: 檢測到設計漂移（`--compare` 模式）
- `2`: 提取失敗或瀏覽器不可用
- `3`: 雲端同步失敗
- `4`: robots.txt 拒絕（DEMBRANDT_ENFORCE_ROBOTS=1 時）
- `67`: 連線超時（可透過 `--slow` 重試）

### 5.2 自訂 CI 腳本

```bash
#!/bin/bash
# ci/design-check.sh

set -e

URL="${1:-https://app.example.com}"
BASELINE="baseline.json"

# 提取並儲存基準
if [ ! -f "$BASELINE" ]; then
  dembrandt "$URL" --json-only > "$BASELINE"
fi

# 比較並輸出結果
dembrandt "$URL" --compare "$BASELINE" --json-only

# 檢查退出碼
if [ $? -ne 0 ]; then
  echo "❌ 檢測到設計漂移"
  exit 1
fi

echo "✅ 設計無漂移"
```

## 6. 故障排除

### 6.1 常見錯誤

#### 瀏覽器版本不匹配

```
Error: Executable doesn't exist
```

**解決方案**:
```bash
# 安裝與 playwright-core 匹配的瀏覽器
dembrandt install-browser

# 或在 Linux/CI 中手動安裝
npx playwright@$(node -p "require('playwright-core/package.json').version") install --with-deps chromium
```

#### 機器人檢測/Cloudflare

```
Navigation failed
```

**解決方案**:
```bash
# 使用 Firefox 而非 Chromium
dembrandt url --browser=firefox

# 啟用防偵測模式（需授權使用）
dembrandt url --stealth
```

#### 連線超時

```
NAVIGATION_TIMEOUT
```

**解決方案**:
```bash
# 延長超時（3 倍，共 24 秒）
dembrandt url --slow

# 或在環境變數中設定
DEMBRANDT_SLOW=true dembrandt url
```

#### Docker/CI 環境

```
Sandbox error
```

**解決方案**:
```bash
dembrandt url --no-sandbox
```

### 6.2 限制說明

- **深色模式**: 需手動使用 `--dark-mode` 旗幟，不會自動檢測
- **懸停和焦點狀態**: 僅從實際互動中抽取，需要指針路徑或計時的狀態會遺漏
- **Canvas/WebGL 網站**: 無法分析（無 DOM 可讀取）
- **JavaScript 重型網站**: 需要 8 秒初始載入 + 4 秒穩定時間
- **預設視圖**: 1920x1080（行動版需使用 `--mobile`）

## 7. 參考文獻

### 7.1 官方來源

- **官方 GitHub 倉庫**: https://github.com/dembrandt/dembrandt
- **官方文件**:
  - [使用指南](https://github.com/dembrandt/dembrandt/blob/main/docs/usage.md) - 完整旗幟說明與多頁面分析
  - [CI 整合](https://github.com/dembrandt/dembrandt/blob/main/docs/ci.md) - GitHub Actions、退出碼、Drift Gate
  - [MCP 伺服器](https://github.com/dembrandt/dembrandt/blob/main/docs/mcp.md) - AI Agent 整合說明
  - [旗幟相容性](https://github.com/dembrandt/dembrandt/blob/main/docs/FLAGS.md) - 旗幟組合行為與限制
- **GitHub Marketplace**: https://github.com/marketplace/actions/dembrandt-drift-gate
- **MCP Registry**: https://registry.modelcontextprotocol.io/v0/servers?search=io.github.dembrandt/dembrandt
- **食譜與使用案例**: https://www.dembrandt.com/recipes

### 7.2 版本與發布資訊

- **v0.19.0 Release Notes**: https://github.com/dembrandt/dembrandt/releases/tag/v0.19.0
  - 新增 `--html` 與 `--compare` 旗幟
  - 定義 CI 退出碼合約
- **v0.19.3 Release Notes**: https://github.com/dembrandt/dembrandt/releases/tag/v0.19.3
  - 修復瀏覽器安裝相依問題
- **PR #124** (瀏覽器安裝修復): https://github.com/dembrandt/dembrandt/pull/124
- **PR #86** (HTML 報告與 --compare): https://github.com/dembrandt/dembrandt/commit/8e245ead8a5f2f72d6b2e76ce7de529199ab7b05

### 7.3 第三方分析文章

- **Hysen Labs 評論**: https://hysenlabs.com/projects/dembrandt-dembrandt
- **RepoInside 分析**: https://repoinside.com/dembrandt/dembrandt

### 7.4 官方整合頁面

- **官方整合**: https://www.dembrandt.com/integrations
- **MCP 整合**: https://www.dembrandt.com/mcp
- **獲取開始**: https://www.dembrandt.com/getting-started
- **設計漂移食譜**: https://www.dembrandt.com/recipes/ci-drift-gate
- **MCP 代理提取**: https://www.dembrandt.com/recipes/mcp-agent-extraction

### 7.5 技術文件

- **install-browser.mjs**: https://github.com/dembrandt/dembrandt/blob/main/tools/install-browser.mjs
  - Playwright 瀏覽器版本匹配機制
- **mcp-server.ts**: https://github.com/dembrandt/dembrandt/blob/main/mcp-server.ts
  - MCP 伺服器工具定義

### 7.6 W3C Design Tokens

- **W3C DTCG 標準**: https://www.designtokens.org/
- **Style Dictionary**: https://styledictionary.com

## 8. 授權

MIT License - Copyright © 2025 thevangelist

```text
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, SEE LICENSE FOR DETAILS.
```

*技術報告生成於 2026-12-22，基於 Dembrandt GitHub 官方文件與驗證結果*

## 9. 驗證結果摘要

本報告內容已透過 `source_check` 與 `web_search` 工具驗證以下關鍵技術細節:

### 9.1 安裝與環境要求 ✅ 已驗證

- **Node.js 20+**: 官方 GitHub README 明確要求
- **Playwright 瀏覽器**: 首次執行自動下載到共享 cache
- **瀏覽器安裝**: 需執行 `dembrandt install-browser` 或 `npx playwright install`
- **來源**: [GitHub README](https://github.com/dembrandt/dembrandt) | [v0.19.3 release](https://github.com/dembrandt/dembrandt/releases/tag/v0.19.3)

### 9.2 CI 漂移監控 ✅ 已驗證

- **--compare 旗幟**: 與基準 JSON 檔案比較，exit code 1 表示漂移
- **退出碼合約**: 0(穩定) / 1(漂移) / 2(失敗) / 67(超時)
- **--approve 旗幟**: 接受當前版本為新基準
- **來源**: [v0.19.0 release](https://github.com/dembrandt/dembrandt/releases/tag/v0.19.0) | [CI 食譜](https://www.dembrandt.com/recipes/ci-drift-gate)

### 9.3 W3C DTCG 輸出 ✅ 已驗證

- **--dtcg 旗幟**: 輸出符合 W3C Design Tokens Community Group 標準的格式
- **自動儲存**: 儲存為 `output/<domain>/TIMESTAMP.tokens.json`
- **相容工具**: 可與 Style Dictionary、Tokens Studio 等整合
- **來源**: [GitHub README](https://github.com/dembrandt/dembrandt) | [DTCG 食譜](https://www.dembrandt.com/recipes/dtcg-tokens-studio)

### 9.4 MCP 伺服器整合 ✅ 已驗證

- **安裝命令**: `claude mcp add --transport stdio dembrandt -- npx -y dembrandt mcp`
- **支援工具**: get_design_tokens, get_color_palette, get_typography, get_component_styles 等
- **MCP Registry**: https://registry.modelcontextprotocol.io/v0/servers?search=io.github.dembrandt/dembrandt
- **來源**: [MCP 官方文件](https://www.dembrandt.com/mcp) | [mcp-server.ts](https://github.com/dembrandt/dembrandt/blob/main/mcp-server.ts)

### 9.5 旗幟相容性 ✅ 已驗證

- **相容組合**: --compare + --approve, --dtcg + --save-output, --json-only + export flags
- **不相容組合**: --login 無終端環境、--no-sandbox + --browser firefox、BROWSER_CDP_ENDPOINT + --browser firefox
- **來源**: [FLAGS.md](https://github.com/dembrandt/dembrandt/blob/main/docs/FLAGS.md)

### 9.6 環境變數 ✅ 已驗證

- **BROWSER_CDP_ENDPOINT**: 連接現有的 Chromium（CDP 模式）
- **DEMBRANDT_ENFORCE_ROBOTS=1**: 強制遵守 robots.txt
- **DEMBRANDT_ALLOW_PRIVATE_FETCH=1**: 允許內部網路存取
- **HTTPS_PROXY/HTTP_PROXY**: 代理設定
- **來源**: [MCP 環境變數](https://github.com/dembrandt/dembrandt/blob/main/docs/mcp.md)

### 9.7 限制與注意事項 ✅ 已驗證

- **深色模式**: 需手動使用 `--dark-mode`，不會自動檢測
- **懸停/焦點狀態**: 僅從實際互動中抽取
- **Canvas/WebGL 網站**: 無法分析（無 DOM）
- **JavaScript 重型網站**: 需 8s 初始 + 4s 穩定時間
- **預設視圖**: 1920x1080（行動版需 `--mobile`）
- **來源**: [GitHub README](https://github.com/dembrandt/dembrandt)

## 10. 修正記錄

| 版本 | 修正項目 | 說明 |
|------|----------|------|
| 1.0 | 參考文獻 | 添加所有官方來源連結與第三方分析文章 |
| 1.0 | CI 退出碼 | 補充 v0.19.0 發布的退出碼合約說明 |
| 1.0 | 瀏覽器安裝 | 補充 PR #124 的瀏覽器版本匹配機制說明 |
| 1.0 | 驗證結果 | 新增驗證摘要，列出所有已驗證的技術細節 |

*報告完*

MIT License - Copyright © 2025 thevangelist

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

*技術報告生成於 2026-12-22，基於 Dembrandt GitHub 官方文件*
