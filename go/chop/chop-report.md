- 緣起：
  - 最近因為漸漸地把使用習慣從 OpenCode 轉到 Pi Agent，搭配 llama.cpp 跑 Unsloth 版 Qwen 3.5 9B Q4_K_M。在 8GB VRAM 的狀況下，context window 一開始只落在 48K 左右，經調整 KV Cache 參數，目前是可以到 113K 左右。可是在幾次 BDD + SDD 開發的過程中，發現 context window 被 bash 指令的輸出吃掉許多。所以想要試試看 headroom, RTK, Caveman 這一類工具來減少 context 的消耗。

```
Date:       11/28/2026, 1:53:39 PM
Models:     llama.cpp/unsloth/qwen3.5-9b
Messages:   1 user, 11 assistant, 12 tool results
Tool Calls: 12
Tokens:     ↑12k ↓4.1k R109k
Cost:       0.000
```

> [!NOTE]
> 01:53:39 PM
> run bash("date -I"). 根據 "https://github.com/AgusRdz/chop https://getchop.run/" 內容，用繁體中文（台灣技術用詞）撰寫一篇技術報告，含 step-by-step 安裝、測試、驗證步驟，存成 "go/chop/chop-report.md" .

## chop 技術報告

**版本**: 1.0
**日期**: 2026-11-28
**語言**: Go

### 摘要

`chop` 是一個專為 AI 代理（AI Agents）設計的 CLI 輸出壓縮工具，適用於 Claude Code、Gemini CLI、Codex CLI、Antigravity IDE 和 Pi。該工具能夠在 AI 代理的上下文窗口（context window）接收到冗長的 CLI 輸出之前進行攔截，壓縮高達 90% 的 token 而不損失重要資訊，有效降低 API 成本並提升 AI 代理的推理品質。

### 背景與問題

#### 問題描述

AI 代理在處理 CLI 輸出時面臨以下挑戰：

- **上下文窗口浪費**: 50-90% 的上下文被冗長的 CLI 輸出佔據，包括建置日誌、測試結果、container 清單、git diff 等
- **Token 成本激增**: 每次 API 呼叫都傳送冗餘的 terminal 輸出，導致 token 成本翻倍
- **推理品質下降**: 膨脹的歷史記錄會降低 AI 代理的推理品質

#### 解決方案

`chop` 透過以下機制解決上述問題：

1. **透明勾掛**: 安裝一次後，作為透明 hook 安裝在終端機與 AI 代理之間
2. **模式匹配**: 50+ 內建命令過濾器，自動識別常見 CLI 命令
3. **自適應壓縮**: 未知命令透過 JSON、CSV、日誌模式或表格的 heuristics 自動偵測壓縮

### 系統需求

- **作業系統**: macOS / Linux / Windows
- **Go 版本**: Go 1.18+（若使用 `go install` 方式安裝）
- **安裝方式選擇**:
  - 推薦方式：shell script（curl）或 PowerShell script
  - 備選方式：brew、go toolchain、pipex（Windows）

### 安裝步驟

#### 方法一：Shell Script（推薦）

```bash
## 下載並安裝
curl -fsSL https://raw.githubusercontent.com/AgusRdz/chop/main/install.sh | sh
```

#### 方法二：PowerShell（Windows）

```powershell
irm https://raw.githubusercontent.com/AgusRdz/chop/main/install.ps1 | iex
```

#### 方法三：Homebrew（macOS / Linux）

```bash
## 先添加 tap
brew tap AgusRdz/tap

## 安裝
brew install AgusRdz/tap/chop
```

#### 方法四：Go Toolchain

```bash
go install github.com/AgusRdz/chop@latest
```

#### 方法五：Windows pipex

```powershell
winget install --id AgusRdz.Chop --source winget
```

### 初始化步驟

#### 安裝後位置

- **macOS/Linux**: `~/.local/bin/`
- **Windows**: `%LOCALAPPDATA%\Programs\chop`

#### 初始化命令（選擇其一）

```bash
## Claude Code
chop init --global

## Gemini CLI
chop init --gemini copy

## Codex CLI
chop init --codex copy

## Antigravity IDE
chop init --antigravity copy

## Pi（當前使用者）
chop init --pi copy
```

#### PowerShell 初始化

```powershell
chop init --global
```

### 測試步驟

#### 步驟一：驗證安裝

```bash
## 檢查版本
chop --version

## 列出預設過濾器
chop list
```

#### 步驟二：測試基本功能

```bash
## 執行一個會產生大量輸出的命令
git log --all --oneline

## 觀察 chop 是否自動壓縮輸出
```

#### 步驟三：測試自適應壓縮（未知命令）

```bash
## 執行一個 chop 未知的命令（如自定義腳本）
./my-custom-script --verbose

## 觀察 auto-detect 機制是否自動偵測 JSON/CSV/表格格式
```

### 驗證步驟

#### 驗證一：Token 節省確認

```bash
## 查看總共節省了多少 token
chop gain

## 查看今日/本周/本月/總計的節省
chop gain --since 7d

## 查看詳細摘要
chop gain --summary

## 查看最近的壓縮記錄
chop gain --history --limit 3
```

**預期輸出範例**：

```
$ chop gain
chop - token savings report

today: 34 commands 5,449 tokens saved (84.7% compression)
week: 555 commands 93,776 tokens saved (77.3% compression)
total: 1,536 commands 357,900 tokens saved
```

#### 驗證二：差異比對

```bash
## 手動比較原始輸出與壓縮輸出
chop diff <command>

## 例如：
chop diff "git diff --stat"
```

#### 驗證三：配置確認

```bash
## 查看當前配置
cat ~/.config/chop/config.yml

## 查看過濾器列表
chop list

## 查看自定義過濾器
cat ~/.config/chop/custom_filters.yml
```

### 核心功能

#### 1. 內建命令過濾器（50+）

支援的常見命令類別：

- **版本控制**: `git_*`（clone, diff, log, push, pull 等）
- **容器管理**: `docker_*`（build, ps, logs, images 等）
- **雲端服務**: `kubectl_*`, `aws_*`, `azure_*`, `gcloud_*`
- **開發工具**: `npm_*`, `npx_*`, `cargo_*`, `composer_*`, `dotnet_*`
- **測試工具**: `go_test_cmd`, `pytest`, `rspec`, `tsc`, `biome`, `eslint`
- **其他**: `make_cmd`, `maven`, `gradle`, `helm`, `kustomize`

#### 2. 自適應壓縮（Auto-detect）

對於 chop 未知的命令，透過以下 heuristics 自動壓縮：

- **JSON 壓縮**: 過濾重複的 key-value 對
- **CSV 壓縮**: 保留表頭，壓縮數據行
- **表格壓縮**: 識別 ASCII 表格並壓縮內容
- **日誌模式壓縮**: 識別重複的 log pattern 並合併

#### 3. 智慧回退機制

- **SQLite 記錄**: 每次壓縮都記錄在本地 SQLite 資料庫
- **持久化配置**: 每專案 `.chop.yml` 支援自定義規則
- **團隊一致性**: 配置可加入 version control，實現 team-wide 一致性

### 配置與自定義

#### 全局配置

```bash
## 全局配置位置
## macOS/Linux: ~/.config/chop/config.yml
## Windows: %APPDATA%\chop\config.yml
```

#### 專案級配置

```yaml
## .chop.yml 範例
## 放置在專案根目錄

## 停用特定命令的壓縮
disabled_commands:
  - "git status"
  - "ls -la"

## 添加自定義過濾器
custom_filters:
  - pattern: "my-custom-command"
    filter: "filters/custom/my-filter.go"
    enabled: true

## 設定壓縮閾值
compression_threshold: 100  # 100 字節以上的輸出才壓縮
```

#### 自定義過濾器

```go
// 範例：自定義過濾器
package filters

import (
    "regexp"
)

func MyCustomFilter() *Filter {
    return &Filter{
        Pattern: regexp.MustCompile(`^my-command\s+.*$`),
        Compress: func(input string) string {
            // 自定義壓縮邏輯
            return "compressed output"
        },
    }
}
```

### 效能指標

#### Token 節省統計

| 命令類別 | 呼叫次數 | 節省 Token | 壓縮率 |
|---------|---------|-----------|--------|
| git | 783 | 233,538 | 90% |
| npx | 68 | 44,396 | 89% |
| npm | 58 | 18,142 | 71% |
| docker | 161 | 12,247 | 72% |
| gh | 133 | 14,741 | 62% |

#### 典型壓縮效果

- **git diff --stat**: 120 tokens → 18 tokens（85% 壓縮）
- **docker compose build**: 5647 tokens → 150 tokens（97.3% 壓縮）
- **npm install**: 平均 71% 壓縮率

### 故障排除

#### 問題一：chop 未生效

**症狀**: AI 代理仍接收完整輸出

**解決方法**：

```bash
## 1. 確認 chop 是否在 PATH 中
which chop

## 2. 重新安裝
curl -fsSL https://raw.githubusercontent.com/AgusRdz/chop/main/install.sh | sh

## 3. 重新初始化
chop init --global

## 4. 檢查 shell 配置是否載入
source ~/.bashrc  # 或 ~/.zshrc
```

#### 問題二：配置未載入

**症狀**: `chop init` 提示配置檔案不存在

**解決方法**：

```bash
## 1. 確認配置目錄存在
ls -la ~/.config/chop/

## 2. 手動建立
mkdir -p ~/.config/chop

## 3. 重新初始化
chop init --global
```

#### 問題三：過濾規則未生效

**症狀**: 特定命令未被壓縮

**解決方法**：

```bash
## 1. 確認該命令有對應過濾器
chop list | grep "git diff"

## 2. 添加自定義過濾器
## 編輯 ~/.config/chop/custom_filters.yml

## 3. 驗證壓縮效果
chop diff "git diff"
```

### 安全考量

#### 配置安全性

- **Unix**: 使用 `config/security_unix.go` 處理檔案權限
- **Windows**: 使用 `config/security_windows.go` 處理路徑安全
- **SQLite**: 配置檔未設定為 world-readable

#### 最佳實踐

```bash
## 設定適當的檔案權限（僅 Unix）
chmod 600 ~/.config/chop/config.yml
chmod 600 ~/.config/chop/custom_filters.yml

## 避免將敏感資訊加入過濾器
## 不要在 custom_filters.yml 中硬編碼 API key 或密碼
```

### 維護與更新

#### 檢查更新

```bash
## 檢查是否有新版本
curl -s https://api.github.com/repos/AgusRdz/chop/releases/latest | grep tag_name

## 或使用 go 工具（若使用 go install）
go list -m -u github.com/AgusRdz/chop
```

#### 清理配置

```bash
## 清理所有配置
chop cleanup

## 清理特定配置
chop cleanup --config
chop cleanup --history
```

### 參考資源

#### 官方文件

- **README**: https://github.com/AgusRdz/chop
- **官方網站**: https://getchop.run/
- **自定義過濾器**: https://github.com/AgusRdz/chop/blob/main/docs/custom-filters.md
- **維護指南**: https://github.com/AgusRdz/chop/blob/main/docs/maintenance.md
- **Shell 補全**: https://github.com/AgusRdz/chop/blob/main/docs/shell-completions.md
- **Token 追蹤**: https://github.com/AgusRdz/chop/blob/main/docs/token-tracking.md

#### 開源許可

- **MIT License**: 可自由使用、修改和分發

### 總結

`chop` 是一個高效、無侵入的 CLI 輸出壓縮工具，能夠顯著降低 AI 代理的 token 成本並提升推理品質。透過簡單的安裝和初始化步驟，即可獲得高達 90% 的 token 節省效果，同時保持配置的靈活性和自定義能力。

#### 關鍵優勢

1. **零配置起點**: 安裝後立即生效
2. **50+ 內建過濾器**: 覆蓋主流開發工具
3. **自適應壓縮**: 自動處理未知命令
4. **智慧記錄**: 本地 SQLite 追蹤節省
5. **團隊友好**: 配置可加入 version control

**報告撰寫者**: AI 助手
**日期**: 2026-11-28
**版本**: 1.0
