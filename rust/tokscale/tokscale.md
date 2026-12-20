# Tokscale 技術報告

> **撰寫日期**: 2026-12-19  
> **專案來源**: [https://github.com/junhoyeo/tokscale](https://github.com/junhoyeo/tokscale)  
> **報告語言**: 繁體中文（台灣技術用詞）

## 摘要

**Tokscale** 是一款高效能的 CLI 工具與可視化儀表板，用於追蹤多個人工智慧編碼代理（AI coding agents）的 token 使用量與成本。本工具支援超過 60 種不同的編碼代理平台，提供互動式終端使用者介面（TUI）、即時定價查詢、任務歸屬報告，以及社群排行榜功能。

本報告詳細介紹 Tokscale 的安裝、測試與驗證步驟，涵蓋快速開始、開發環境設置、Native Rust 模組編譯、以及功能驗證流程。

## 目錄

1. [系統需求](#系統需求)
2. [快速開始安裝](#快速開始安裝)
3. [開發環境設置](#開發環境設置)
4. [Native 模組編譯](#native-模組編譯)
5. [功能測試與驗證](#功能測試與驗證)
6. [常見問題排查](#常見問題排查)
7. [參考資源](#參考資源)

## 系統需求

### 基本需求

| 項目 | 說明 |
|------|------|
| **Node.js** | [nodejs.org](https://nodejs.org/) - 推薦 v18+ |
| **Bun** | [bun.sh](https://bun.sh/) - 推薦（開發環境） |
| **Rust 工具鏈** | [rustup.rs](https://rustup.rs/) - 可選（如需從源碼編譯 Native 模組） |
| **Git** | 用於克隆來源碼庫 |

### 可選需求

- **macOS Apple Silicon** - 可使用 Apple Foundation Models（Apple FM）進行任務歸屬報告
- **Claude Code CLI** - 支援多後端 summarizer
- **Codex CLI** - 支援任務歸屬報告
- **Gemini CLI** - 支援任務歸屬報告

## 快速開始安裝

### 步驟 1：使用 NPM 安裝

```bash
# 使用 npx 直接執行（無需全局安裝）
npx tokscale@latest

# 或使用 Bun
bunx tokscale@latest

# 或使用 Deno
deno x npm:tokscale@latest
```

### 步驟 2：執行驗證測試

```bash
# 啟動互動式 TUI 介面
tokscale

# 或使用輕量級表格模式
tokscale --light

# 輸出 JSON 格式供腳本使用
tokscale --json

# 查看今日使用統計
tokscale --today --json
```

### 預期成功輸出

輕量級模式應該顯示類似以下的表格：

```
╭──────────────────────────────────────────────────╮
│ Client           │ Tokens    │ Cost       │
├──────────────────┼───────────┼────────────┤
│ OpenCode         │ 1,234,567 │ $54.32     │
│ Claude Code      │ 987,654   │ $42.18     │
│ Codex CLI        │ 456,789   │ $18.27     │
╰──────────────────────────────────────────────────╯
```

## 開發環境設置

### 步驟 1：克隆來源碼庫

```bash
# 克隆 Tokscale 專案
git clone https://github.com/junhoyeo/tokscale.git
cd tokscale

# 進入專案根目錄
pwd
# /path/to/toksacle
```

### 步驟 2：安裝 Bun（如未安裝）

```bash
# macOS / Linux
curl -fsSL https://bun.sh/install | bash

# Windows
powershell -ExecutionPolicy ByPass -c "irm bun.sh/install.ps1 | iex"

# 驗證安裝
bun --version
# 應該顯示 Bun v1.x.x
```

### 步驟 3：安裝依賴

```bash
# 安裝 Node.js 和 Bun 的依賴
bun install

# 驗證依賴安裝成功
ls -la node_modules/
# 應該包含多個套件目錄
```

### 步驟 4：執行開發模式

```bash
# 啟動 CLI 開發模式
bun run cli

# 或使用直接執行
bun src/main.ts

# 驗證 CLI 正常工作
bun run cli --help
```

### 預期成功輸出

```
Tokscale v4.x.x
Usage: tokscale [OPTIONS] [COMMAND]

Options:
  -h, --help      Print help
  -V, --version   Print version
```

## Native 模組編譯

### 步驟 1：確認 Rust 工具鏈

```bash
# 檢查 Rust 安裝
rustc --version
# 應該顯示 rustc 1.x.x

# 檢查 Cargo
cargo --version
# 應該顯示 cargo 1.x.x

# 檢查目標平台
rustc --print=target-list | head -20
```

### 步驟 2：編譯 Native Core

```bash
# 從專案根目錄執行
bun run build:core

# 或使用 cargo 直接編譯
cargo build --release

# 驗證編譯產物
ls -la target/release/toksacle-core*
# 應該存在以下檔案之一：
# - macOS: libtokscale_core.dylib
# - Linux: libtokscale_core.so
# - Windows: tokscale_core.dll
```

### 步驟 3：驗證 Native 模組

```bash
# 檢查編譯後的檔案大小
ls -lh target/release/toksacle-*

# macOS 示例
ls -lh target/release/libtokscale_core.dylib

# Linux 示例
ls -lh target/release/libtokscale_core.so

# Windows 示例
ls -lh target/release/toksacle_core.dll
```

### 步驟 4：測試 Native 功能

```bash
# 使用新編譯的版本執行
cargo run --release

# 或重新編譯並執行
bun run build:core && bun run cli

# 驗證輸出是否正常
tokscale --version
tokscale --light
```

## 功能測試與驗證

### 測試 1：基本功能驗證

#### 1.1 啟動 TUI 介面

```bash
# 啟動互動式 TUI
tokscale

# 預期行為：
# - 顯示互動式終端介面
# - 預設進入 Overview 視圖
# - 可看到今日 token 統計
# - 顯示可用的鍵盤快捷鍵提示
```

**驗證檢查表：**

- [ ] 終端介面正常顯示
- [ ] 預設進入 Overview 視圖
- [ ] 顯示今日 token 使用量
- [ ] 顯示 cost 統計
- [ ] 顯示可用鍵盤快捷鍵

#### 1.2 測試不同模式

```bash
# 輕量級表格模式
tokscale --light

# JSON 輸出模式
tokscale --json

# 指定視圖模式
tokscale models
tokscale monthly
tokscale hourly

# 圖表數據輸出
tokscale graph --output /tmp/tokscale-graph-data.json
```

**預期輸出：**

```json
{
  "groupBy": "client,model",
  "entries": [
    {
      "client": "opencode",
      "provider": "github-copilot,anthropic",
      "model": "claude-opus-4-5",
      "input": 1234567,
      "output": 567890,
      "cacheRead": 123456,
      "cacheWrite": 78901,
      "reasoning": 12345,
      "messageCount": 45678,
      "cost": 54.32
    }
  ]
}
```

### 測試 2：日期篩選功能

```bash
# 今日
tokscale --today --json

# 昨日
tokscale --yesterday --json

# 過去一週
tokscale --week --json

# 本月
tokscale --month --json

# 自訂日期範圍
tokscale --since 2024-01-01 --until 2024-12-31 --json

# 指定年份
tokscale --year 2024 --json
```

**驗證檢查表：**

- [ ] `--today` 只顯示今日數據
- [ ] `--week` 顯示過去 7 天數據
- [ ] `--month` 顯示本月數據
- [ ] `--since/--until` 正確篩選日期範圍
- [ ] 日期計算使用本地時區

### 測試 3：平台篩選功能

```bash
# 單一客戶篩選
tokscale --client opencode --json

# 多客戶組合
tokscale --client opencode,claude --json

# 重複指定
tokscale -c opencode -c claude --json

# Cursor IDE
tokscale --client cursor --json

# Synthetic
tokscale --client synthetic --json
```

**驗證檢查表：**

- [ ] 單一客戶篩選正確
- [ ] 多客戶組合正確
- [ ] 重複指定參數有效
- [ ] 支持的客戶值正確

**支持的客戶列表：**

```
opencode, claude, codex, copilot, gemini, cursor, amp, codebuff,
droid, openclaw, hermes, pi, prime-agent, kimchi, kimi, qwen,
roocode, kilocode, kilo, mux, crush, goose, antigravity,
antigravity-cli, antigravity-extension, zed, kiro, trae,
warp, cline, gjc, grok, jcode, micode, micode-desktop,
commandcode, junie, zcode, opencodereview, codebuddy,
augment, synthetic, cherrystudio, lmstudio, unsloth,
hindsight, muse, aside, vibe, proma, bb, qoder,
capy, devin-cloud, factory-cloud, raven
```

### 測試 4：Group-By 分組功能

```bash
# 按模型分組（預設）
tokscale --group-by model --json

# 按客戶 + 模型分組
tokscale --group-by client,model --json

# 按最細粒度分組
tokscale --group-by client,provider,model --json

# 按工作區分組
tokscale --group-by workspace,model --json

# 按會話分組
tokscale --group-by session,model --json

# 按機器分組
tokscale --group-by machine,model --json
```

**預期輸出範例：**

```json
{
  "groupBy": "session,model",
  "entries": [
    {
      "sessionId": "019e1e27-af49-7cd1-89b7-7bad1c3f3be2",
      "client": "codex",
      "provider": "openai",
      "model": "gpt-5",
      "input": 25251,
      "output": 47,
      "cacheRead": 1920,
      "cacheWrite": 0,
      "reasoning": 40,
      "messageCount": 12,
      "cost": 0.0123
    }
  ]
}
```

### 測試 5：定價查詢功能

```bash
# 查詢模型定價
tokscale pricing "claude-3-5-sonnet-20241022"

tokscale pricing "gpt-4o"

tokscale pricing "grok-code"

# 指定定價來源
tokscale pricing "grok-code" --provider openrouter

tokscale pricing "claude-3-5-sonnet" --provider litellm

# 檢視自訂定價覆寫
tokscale pricing list-overrides

# 驗證自訂定價
tokscale pricing validate-overrides --strict --json --no-spinner

# 解釋定價
tokscale pricing explain --json --no-spinner
```

### 測試 6：離線模式

```bash
# 離線模式（無需網路）
tokscale --offline

# 準備離線定價快取
tokscale pricing refresh --no-spinner

# 驗證離線功能
tokscale --offline --json > /tmp/offline-report.json
```

**驗證檢查表：**

- [ ] `--offline` 模式正常工作
- [ ] 離線定價快取可以準備
- [ ] JSON 輸出正常生成

### 測試 7：Native 模組性能驗證

```bash
# 測試 Native 模組是否正確載入
tokscale sources

tokscale sources --json

# 檢視 Native 處理時間
time toksacle --light
# 應該比純 JavaScript 快 10 倍以上
```

### 測試 8：JSON 輸出驗證

```bash
# 基本 JSON 輸出
tokscale --json | jq '.'

# 儲存到檔案
tokscale models --json > /tmp/models-report.json

# 驗證 JSON 結構
cat /tmp/models-report.json | jq '.entries | length'

# 檢視特定欄位
cat /tmp/models-report.json | jq '.entries[0] | {client, model, cost}'
```

### 測試 9：配置測試

```bash
# 檢視當前配置
tokscale config list

# 檢視特定設定
tokscale config get timezone

# 設定時區
tokscale config set timezone Asia/Seoul

# 檢視設定檔案
cat ~/.config/tokscale/settings.json
```

### 測試 10：前端可視化（可選）

```bash
# 進入前端目錄
cd packages/frontend

# 安裝依賴
bun install

# 啟動開發伺服器
bun run dev

# 預覽網頁
open http://localhost:3000
```

## 常見問題排查

### 問題 1：Native 模組編譯失敗

**症狀：**

```
error: failed to run `rustc` to check for compilation errors.
```

**解決步驟：**

```bash
# 步驟 1：確認 Rust 工具鏈
rustup update

# 步驟 2：清除 Cargo 快取
cargo clean

# 步驟 3：重新編譯
bun run build:core

# 步驟 4：如仍失敗，檢查 Rust 版本
rustc --version
# 應該 >= 1.70.0
```

### 問題 2：配置目錄權限錯誤

**症狀：**

```
Error: unable to write to config directory
```

**解決步驟：**

```bash
# macOS / Linux
chmod 755 ~/.config/tokscale
# 或創建目錄
mkdir -p ~/.config/tokscale
chmod 755 ~/.config/tokscale

# Windows
# 確保使用者有寫入權限
icacls %APPDATA%\tokscale
```

### 問題 3：Native 模組載入失敗

**症狀：**

```
Error: failed to load native module
```

**解決步驟：**

```bash
# macOS
# 檢查 dyld 載入權限
xattr -cr ~/.config/tokscale/

# 重新編譯 Native 模組
bun run build:core

# 或使用預編譯版本
npm install
```

### 問題 4：定價查詢失敗

**症狀：**

```
Warning: could not fetch pricing data
```

**解決步驟：**

```bash
# 檢查網路連線
ping api.litellm.io

# 準備離線定價快取
tokscale pricing refresh --no-spinner

# 指定定價來源
tokscale pricing "model-name" --provider openrouter

# 檢視自訂定價
tokscale pricing list-overrides
```

### 問題 5：客戶篩選無效

**症狀：**

```
Error: unrecognized client flag --opencode
```

**解決步驟：**

```bash
# v4.0.0 之後，使用統一的 --client 旗標
tokscale --client opencode --light

# 或指定多個客戶
tokscale --client opencode,claude --light
```

### 問題 6：TUI 顯示異常

**症狀：**

```
TUI 顯示亂碼或方塊
```

**解決步驟：**

```bash
# 切換 Glyphs 設定
tokscale --glyphs ascii

# 或
tokscale --glyphs unicode

# 檢查終端支援
echo $TERM
# 應該為 xterm-256color 或類似值
```

## 參考資源

### 官方文件

- [Tokscale 官方網站](https://tokscale.ai)
- [GitHub 專案](https://github.com/junhoyeo/tokscale)
- [Discord 社群](https://discord.gg/h6DUGWdBbm)

### 相關工具

| 工具 | 說明 |
|------|------|
| **OpenCode** | [sst/opencode](https://github.com/sst/opencode) |
| **Claude Code** | [Anthropic Claude Code](https://docs.anthropic.com/en/docs/claude-code) |
| **Codex CLI** | [openai/codex](https://github.com/openai/codex) |
| **Cursor IDE** | [cursor.com](https://cursor.com/) |
| **Gemini CLI** | [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |

### API 參考

| 服務 | 定價來源 |
|------|----------|
| **LiteLLM** | [litellm.ai](https://litellm.ai/) |
| **OpenRouter** | [openrouter.ai](https://openrouter.ai/) |
| **Cursor** | [cursor.com/api](https://cursor.com/api) |

### 社群資源

- **X (Twitter)**: [@Tokscale](https://x.com/Tokscale)
- **GitHub**: [@junhoyeo](https://github.com/junhoyeo)
- **GitHub Sponsors**: [支持開發](https://github.com/sponsors/junhoyeo)

## 附錄

### A. 支援的客戶完整列表

完整列表可在 README.md 的 "Supported Platforms" 章節找到，包括：

- OpenCode, Claude Code, Codex CLI, Prime Agent
- Copilot CLI, Cursor IDE, Gemini CLI
- Amp, Codebuff, Droid, OpenClaw, Hermes Agent
- Pi, Kimchi Coding, Reasonix, Kimi CLI, Kimi Work
- Qwen CLI, Roo Code, Kilo, Mux, Kilo CLI
- Crush, Goose, Antigravity, Antigravity CLI, Antigravity IDE Extension
- Zed, Kiro, Trae, Warp/Oz, Cline, Gajae-Code
- Grok Build, Jcode, MiMo Code, Xiaomi MiMo AI
- Command Code, Junie, ZCode, OpenCodeReview
- CodeBuddy, WorkBuddy, Devin CLI, Devin Desktop
- Augment Code, Synthetic, Cherry Studio
- LM Studio, Unsloth Studio, Hindsight
- fx, Oh My Pi, Muse Code, Aside, Mistral Vibe
- Proma, BB, Qoder, Capy, Raven, Empryo
- Devin Cloud, Factory Cloud

### B. 快速命令速查表

```bash
# 基本命令
tokscale                    # 啟動 TUI
tokscale --light            # 輕量級表格模式
tokscale --json             # JSON 輸出模式
tokscale --today            # 今日統計

# 篩選與分組
tokscale --client claude    # 特定客戶
tokscale --week             # 過去一週
tokscale --group-by model   # 按模型分組
tokscale --merge-worktrees  # 合併 git worktrees

# 定價與查詢
tokscale pricing MODEL      # 查詢定價
tokscale pricing list-overrides    # 檢視自訂定價

# 進階功能
tokscale graph --output FILE    # 圖表數據輸出
tokscale sessions --json        # 會話詳細資訊
tokscale usage --json           # 訂閱使用量
tokscale report                 # 任務歸屬報告
tokscale submit                 # 提交至排行榜
```

### C. 配置設定項目

```json
{
  "colorPalette": "blue",           // TUI 主題
  "glyphs": "auto",                 // Glyph 政策
  "includeUnusedModels": false,     // 顯示零 token 模型
  "defaultClients": ["opencode"],   // 預設客戶列表
  "usage": {
    "disabledProviders": ["copilot"] // 禁用的提供者
  },
  "scanner": {
    "extraScanPaths": {}            // 額外的掃描路徑
  }
}
```

## 總結

本技術報告提供了 Tokscale 的完整安裝、測試與驗證流程。Tokscale 是一款功能強大的 AI 編碼代理 token 追蹤工具，支援多種平台和進階分析功能。

**關鍵要點：**

1. **快速安裝**：使用 `npx tokscale@latest` 即可開始使用
2. **開發環境**：需要 Node.js/Bun 和可選的 Rust 工具鏈
3. **Native 模組**：提供 10 倍性能提升，需從源碼編譯
4. **功能豐富**：支援 60+ 平台、定價查詢、任務歸屬報告等
5. **社群功能**：可提交使用數據至排行榜

**建議實踐：**

- 生產環境建議使用預編譯的二進制檔案
- 開發環境建議使用 `bun run cli` 進行本地測試
- 定期更新定價快取以獲得準確的 cost 計算
- 使用 `--json` 模式整合至 CI/CD 流程

**版本**: Tokscale v4.x.x  
**報告生成時間**: 2026-12-19  
**最後更新**: 2026-12-19
