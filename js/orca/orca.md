# Orca

> Orca is the ADE for working with a fleet of parallel agents. Run any coding agent with your own subscription. Available on desktop, mobile and VPS.

- Git repo
  - https://github.com/stablyai/orca
- Website
  - https://onorca.dev/
- Document
  - https://www.onorca.dev/docs

## 2026-08-07

- 2026-07-23
  - Orca ADE：三個 AI agent 各跑各的、沒人指揮？兩萬星指揮塔用你自己的訂閱收編它們
  - https://vocus.cc/article/6a5cbc25fd897800010c10fc

## 2026-12-16

> [!NOTE]
> run bash("date -I"). 根據 "https://github.com/stablyai/orca" 內容，用繁體中文（台灣技術用詞）撰寫一篇技術報告，含 step-by-step 安裝、測試、驗證步驟，存成 "js/orca/orca-lab.md" .

```
Date:       2026/12/16 下午10:54:31
Models:     llama.cpp/unsloth/qwen3.5-9b
Messages:   1 user, 6 assistant, 6 tool results
Tool Calls: 6
Tokens:     ↑14k ↓3.3k R79k
Cost:       $0.000
```

## Orca Lab 技術報告

**日期**: 2026-12-16
**版本**: 1.0
**編譯**: Orca AI Development Environment 技術文檔

### 摘要

Orca 是 Stably AI 開發的開源 AI Agent 開發環境（Agent Development Environment），提供一個整合式的桌面應用程式，讓使用者能夠同時運行的多個 CLI Agent（如 Claude Code、Codex、Cursor、Grok 等），並支援平行工作區（worktree）管理、自動化工具、Git 整合以及遠端串連功能。

本文檔提供 step-by-step 的安裝、測試與驗證步驟，協助使用者快速上手套用 Orca。

### 系統需求

Orca 支援以下平台：

- **macOS**: 13.4+（Apple Silicon 或 Intel 架構）
- **Windows**: 10/11（x64 或 ARM64）
- **Linux**: Debian/Ubuntu（需要 AppStore 或 AppImage）

### 第一部分：安裝步驟

#### 1.1 macOS 安裝

##### 方式一：Homebrew（推薦）

```bash
## 安裝 Orca（務必使用完整的 tap 路徑）
brew install --cask stablyai/orca/orca

## 驗證安裝
brew list orca
```

**注意**: 務必使用 `stablyai/orca/orca` 完整路徑，因為單獨的 `orca` 是無關的 Plotly 套件。

##### 方式二：直接下載

1. 訪問 [orca.dev/download](https://orca.dev/download) 或 GitHub Releases
2. 下載對應平台的 `.dmg` 檔案：
   - Apple Silicon: `orca-macos-arm64.dmg`
   - Intel: `orca-macos-x64.dmg`
3. 將 `Orca.app` 拖曳到 Application 資料夾

##### 方式三：RC 版本（預發行版）

```bash
## 安裝 RC 版本（與 stable 版會衝突，需要先卸載 stable）
brew install --cask stablyai/orca/orca@rc
```

#### 1.2 Windows 安裝

1. 訪問 [orca.dev/download](https://orca.dev/download) 或 GitHub Releases
2. 下載 Windows 安裝程式 `orca-windows-setup.exe`
3. 執行安裝程式，依照說明進行安裝
4. 安裝程式會自動將 Orca 加入使用者 `PATH`

#### 1.3 Linux 安裝

##### 方式一：AppImage（通用，推薦）

```bash
## 下載 AppImage（從 GitHub Releases 或 orca.dev/download）
wget https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage

## 設定執行權限
chmod +x Orca-*.AppImage

## 執行
./Orca-*.AppImage
```

**注意**: AppImage 是唯一能自我更新的版本。`.deb` 與 `.rpm` 版本只會提示更新，不會自動執行。

##### 方式二：APT 套件（Debian/Ubuntu）

```bash
## 加入 APT 儲存庫
curl -1sLf 'https://dl.cloudsmith.io/public/edvin/orca-apt/setup.deb.sh' | sudo bash

## 安裝 Orca
sudo apt install orca-desktop
```

##### 方式三：.deb 套件

```bash
## 從 GitHub Releases 下載 .deb
wget https://github.com/stablyai/orca/releases/latest/download/orca-desktop_*.deb

## 安裝
sudo dpkg -i orca-desktop_*.deb
sudo apt-get install -f
```

**命名說明**: Linux 的 `.deb` 與 `.rpm` 套件命名為 `orca-ide`，而非 `orca`，這是因為 GNOME Orca（Ubuntu 預設的螢幕閱讀器）已佔用 `/usr/bin/orca`。

#### 1.4 包管理器（Arch Linux）

```bash
## 安裝 Orca（AUR）
yay -S stably-orca-bin

## 或從原始碼構建
yay -S stably-orca-git
```

### 第二部分：首次啟動與初始設定

#### 2.1 確認 CLI 已正確安裝

開啟終端機，執行：

```bash
## macOS
command -v orca

## Linux / Windows
orca --version
```

預期輸出應為 Orca 的 CLI 版本資訊。

#### 2.2 首次啟動應用程式

1. 啟動 Orca 桌面應用程式
2. 應用程式會要求授予工作區目錄存取權
3. Orca 會提供自動匯入設定選項（如 `~/.claude`、`~/.codex`）

#### 2.3 連接 AI Agent

進入設定頁面：

```
Settings → Agents
```

1. 選擇要連接的 Agent 提供者
2. 輸入 API Key 或指定本地 CLI 路徑（如 Claude Code、Codex、Grok、Gemini、Cursor CLI 等）
3. 確認所有需要的 Agent 都能正常連線

#### 2.4 設定 Orca CLI

```
Settings → General → Orca CLI
```

1. 註冊 Orca CLI 到設定
2. 確認 CLI 能連接到 Orca 運時環境

### 第三部分：測試步驟

#### 3.1 建立第一個工作區

1. 在 Orca 側邊欄點擊「Add Repo」
2. 指向一個本地 Git 存庫（Orca 會自動讀取存庫的 Git 狀態）
3. 預設分支會自動設定為基礎參考（base ref）

#### 3.2 創建工作樹（Worktree）

1. 在 Repo 名稱旁點擊 `+` 號
2. 輸入任務名稱（如 `fix-login-race`，若留空則 Orca 會以海洋生物命名）
3. 工作區會立即啟動

#### 3.3 測試 Agent 對話

1. 在工作區中開始與 Agent 對話
2. 測試基本指令：
   - 檔案探索
   - 程式碼編輯
   - Git 整合
   - 錯誤診斷

#### 3.4 測試 CLI 功能

開啟終端機，執行以下命令：

```bash
## 檢查版本
orca --version

## 檢查狀態（需先啟動 Orca 應用程式）
orca status --json

## 創建工作樹（需 Orca 正在運行）
orca worktree create "test-task"

## 查看工作樹
orca worktree list

## 啟動 Agent 終端
orca terminal --agent claude

## 分享 HTML/Markdown 工件
orca artifact share

## 設定自動化工具
orca automation schedule --name "weekly-triage" --prompt "Run weekly code review"
```

#### 3.5 測試遠端串連（可選）

Orca 支援遠端串連到 SSH 主機或雲端 VM：

```bash
## 啟動 Orca Serve（遠端伺服器）
orca serve

## 在遠端主機執行
## 或使用 SSH 串連
```

### 第四部分：驗證步驟

#### 4.1 驗證桌面應用程式

- [ ] Orca 桌面應用程式正常啟動
- [ ] 能成功連接到已安裝的 AI Agent（如 Claude Code、Codex）
- [ ] 能正確讀取 Git 存庫資訊

#### 4.2 驗證 CLI

執行以下驗證命令：

```bash
## 驗證 CLI 已正確安裝
which orca  # macOS
orca --version

## 驗證 CLI 能連接到 Orca 運時環境
orca status --json

## 驗證工作樹管理功能
orca worktree list

## 驗證自動化工具
orca automation list
```

#### 4.3 驗證工作樹功能

1. 創建多個工作樹
2. 確認每個工作樹都有獨立的工作環境
3. 測試在多個工作樹中同時運行 Agent
4. 確認工作樹之間不會互相干擾

#### 4.4 驗證 Agent 整合

測試以下 Agent 的整合：

- [ ] Claude Code
- [ ] Codex
- [ ] Grok
- [ ] Cursor
- [ ] GitHub Copilot
- [ ] 其他 CLI Agent

#### 4.5 驗證 Git 整合

1. 測試從 diff 產生 commit message
2. 測試產生 Pull Request
3. 測試處理 failing checks
4. 測試 PR review comments

### 第五部分：常見問題排除

#### 5.1 Homebrew 安裝錯誤

**問題**: `brew install orca` 安裝了錯誤的套件

**解決**: 使用完整 tap 路徑
```bash
brew install --cask stablyai/orca/orca
```

#### 5.2 Linux CLI 路徑問題

**問題**: 找不到 `orca` 命令

**說明**: Linux 版本使用 `orca-ide` 而非 `orca`
```bash
## 檢查 CLI 路徑
which orca-ide

## 執行命令
orca-ide --version
```

#### 5.3 macOS 首次啟動安全警告

**問題**: macOS 第一次啟動時出現安全警告

**說明**: Orca 應用程式已簽署並驗證，這是 Electron 應用程式的正常行為。可以點擊「仍然打開」以繼續使用。

#### 5.4 升級現有安裝

```bash
## macOS
brew upgrade --cask stablyai/orca/orca

## Linux AppImage
## 下載新版本並替換舊版本

## Windows
## 直接執行新的安裝程式
```

### 第六部分：資源連結

- **官方網站**: https://orca.dev
- **下載頁面**: https://orca.dev/download
- **GitHub**: https://github.com/stablyai/orca
- **中文文檔**: https://docs.orca.ai/zh
- **Discord**: https://discord.gg/fzjDKHxv8Q

### 附錄：支援的 Agent 列表

Orca 支援以下 CLI Agent：

- Claude Code
- Codex
- Grok
- Cursor
- GitHub Copilot
- Muse
- DeepSeek Harness
- ZCode
- OpenCode
- MiMo Code
- Amp
- OpenClaude
- Antigravity
- Pi
- oh-my-pi
- Hermes Agent
- Devin
- Goose
- Auggie
- Autohand Code
- Charm
- Cline
- CodeBuddy
- Codebuff
- Freebuff
- Command Code
- Continue
- Droid
- Kilocode
- Kimi
- Kiro
- Mistral Vibe
- Qwen Code
- Rovo Dev
- 及其他任何 CLI Agent

### 參考

1. [Orca 官方安裝文檔](https://orca.dev/docs/install)
2. [Orca 中文說明](https://github.com/stablyai/orca/blob/main/docs/readme/README.zh-CN.md)
3. [Orca CLI 參考](https://orca.dev/docs/cli/reference)
4. [GitHub Releases](https://github.com/stablyai/orca/releases)

*本文檔最後更新：2026-12-16*

