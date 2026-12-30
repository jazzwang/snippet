# TreeSitterMCP 技術報告

> **日期**: 2026-12-25  
> **作者**: AI Agent  
> **主題**: HamedFathi/TreeSitterMCP - 使用 Tree-sitter 的本地 MCP Server

## 專案概述

TreeSitterMCP 是一個用 Go 編寫的本地 Model Context Protocol (MCP) Server，讓 Claude 和其他 MCP 客戶端能夠使用 [Tree-sitter](https://tree-sitter.github.io/) 探索專案資料夾並分析 **371 種語言**的原始碼。

**核心特點**:
- 🔒 **安全且本地運行**: 通過 stdio 在機器上運行，僅可見您明確允許的資料夾
- ⚡ **快速**: 原生解析器、LRU 樹緩存、內容雜湊無效化
- 🌍 **371 種語言支援**: 每個核心工具都支援所有捆綁的語法
- 📏 **上下文友好**: 每個回應都有字節預算，使用游標分頁
- 🧩 **可嵌入**: 作為 MCP Server 或 Go 程式庫使用

## 快速安裝

### Option A: 下載 Release (推薦)

TreeSitterMCP 為六個平台提供預編譯的二進位檔案：

| 平台 | 檔案名稱 | 最小 OS 需求 |
|------|----------|-------------|
| Linux x86-64 | `TreeSitterMCP-<version>-linux-x86_64.tar.gz` | glibc 2.34 (Ubuntu 22.04, Debian 12) |
| Linux ARM64 | `TreeSitterMCP-<version>-linux-arm64.tar.gz` | glibc 2.34 |
| macOS Intel | `TreeSitterMCP-<version>-macos-x86_64.tar.gz` | macOS 15 |
| macOS Apple Silicon | `TreeSitterMCP-<version>-macos-arm64.tar.gz` | macOS 15 |
| Windows x86-64 | `TreeSitterMCP-<version>-windows-x86_64.zip` | Windows 10 |
| Windows ARM64 | `TreeSitterMCP-<version>-windows-arm64.zip` | Windows 11 |

#### 安裝步驟

1. **下載 Release 檔案**

```bash
# 從 GitHub Releases 頁面下載
# https://github.com/hamedfathi/TreeSitterMCP/releases
wget https://github.com/hamedfathi/TreeSitterMCP/releases/download/v1.0.0/TreeSitterMCP-v1.0.0-linux-x86_64.tar.gz
```

2. **解壓縮到永久位置**

```bash
mkdir -p ~/tools/TreeSitterMCP
tar -xzf TreeSitterMCP-v1.0.0-linux-x86_64.tar.gz -C ~/tools/TreeSitterMCP
```

> **保持資料夾結構完整**: `bin/` 和 `runtime/` 必須一起移動

3. **檢查版本**

```bash
# Linux / macOS
~/tools/TreeSitterMCP/bin/TreeSitterMCP --version

# Windows (PowerShell)
.\tools\TreeSitterMCP\bin\TreeSitterMCP.exe --version
```

**預期輸出**: `TreeSitterMCP 1.0.0; language-pack 1.25.0`

4. **驗證下載 (可選但推薦)**

```bash
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing

# macOS
shasum -a 256 <file>

# Windows PowerShell
Get-FileHash .\TreeSitterMCP-v1.0.0-windows-x86_64.zip -Algorithm SHA256
```

5. **macOS 用戶注意**

如果 macOS 封鎖執行檔，運行一次以下命令：

```bash
xattr -dr com.apple.quarantine ~/tools/TreeSitterMCP
```

### Option B: 從源碼編譯

#### 環境需求

| 需求 | 說明 |
|------|------|
| Go | **1.26+** |
| C 編譯器 (CGO) | Linux: `gcc`/`clang` · macOS: `xcode-select --install` · Windows x64: MinGW-w64 GCC |
| 網路 | 首次安裝時下載 Go modules、native FFI 庫和解析器 |

#### 編譯步驟

**Linux / macOS**:

```bash
git clone https://github.com/hamedfathi/TreeSitterMCP.git
cd TreeSitterMCP
./scripts/install.sh
./bin/TreeSitterMCP --version
```

**Windows (PowerShell)**:

```powershell
git clone https://github.com/hamedfathi/TreeSitterMCP.git
cd TreeSitterMCP
$env:CGO_ENABLED = "1"
./scripts/install.ps1
.\bin\TreeSitterMCP.exe --version
```

#### 編譯腳本功能

`install` 腳本會:
1. 準備 native library
2. 編譯 `bin/TreeSitterMCP` 和 `bin/packctl`
3. 將 native FFI 庫放置在 `bin/` 旁邊
4. 安裝所有 371 個解析器到 `runtime/parsers`
5. 檢查每個解析器是否能正常載入

> **提示**: 解析器會自動安裝。如果只運行 `build.sh`，伺服器會在首次啟動時安裝所有 371 個解析器。

> **注意**: 不需要 launcher script。直接運行 `bin/TreeSitterMCP`。它會從自己的資料夾載入 native FFI 庫，並在 `runtime/parsers` 中找到解析器。

## 連接 AI 客戶端

### 基本設定

使用絕對路徑。`--allow-root` 是您允許 AI 助手訪問的資料夾。重複該參數可允許多個資料夾。

### 1. Claude Desktop

#### 步驟 1: 開啟設定檔

- **macOS / Linux**: `Settings → Developer → Edit Config`
  - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
  - Linux: `~/.config/Claude/claude_desktop_config.json`
  - Windows: `%APPDATA%\Claude\claude_desktop_config.json`

#### 步驟 2: 新增 MCP Server 配置

**macOS / Linux**:

```json
{
  "mcpServers": {
    "TreeSitterMCP": {
      "command": "/absolute/path/to/TreeSitterMCP/bin/TreeSitterMCP",
      "args": ["--allow-root", "/absolute/path/to/code"]
    }
  }
}
```

**Windows**:

```json
{
  "mcpServers": {
    "TreeSitterMCP": {
      "command": "C:\\tools\\TreeSitterMCP\\bin\\TreeSitterMCP.exe",
      "args": ["--allow-root", "C:\\code"]
    }
  }
}
```

#### 步驟 3: 重新啟動

完全重新啟動 Claude Desktop。TreeSitterMCP 應該出現在工具選單中。

### 2. Claude Code

```bash
# macOS / Linux
claude mcp add TreeSitterMCP --scope user -- \
  /absolute/path/to/TreeSitterMCP/bin/TreeSitterMCP --allow-root /absolute/path/to/code

# Windows
claude mcp add TreeSitterMCP --scope user -- C:\tools\TreeSitterMCP\bin\TreeSitterMCP.exe --allow-root C:\code
```

運行 `claude mcp list` 確認連接。

### 3. 其他 MCP 客戶端

| 客戶端 | 設定位置 | 頂層鍵 |
|--------|----------|--------|
| Cursor | `~/.cursor/mcp.json` 或 `.cursor/mcp.json` | `mcpServers` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` | `mcpServers` |
| VS Code (Copilot) | `.vscode/mcp.json` | `servers` (加入 `"type": "stdio"`) |

使用與 Claude Desktop 相同的 `command` 和 `args`。

## 測試與驗證

### 1. 基本功能測試

啟動伺服器並測試基本功能：

```bash
# 測試 --allow-root
./bin/TreeSitterMCP --allow-root /home/me/code

# 測試多個資料夾
./bin/TreeSitterMCP \
  --allow-root /home/me/work \
  --allow-root /home/me/oss
```

### 2. 解析器安裝驗證

```bash
# 檢查解析器是否已安裝
./bin/packctl --download-all --verify-all

# 強制重新安裝
./bin/packctl --download-all --verify-all --force
```

### 3. 語言清單驗證

```bash
# 列出所有支援的語言
# 需要在客戶端中調用：list_languages
```

### 4. 客戶端測試

在您的 AI 客戶端中測試以下指令：

```
Register /path/to/project as project test with TreeSitterMCP.
Give me an overview of test: structure, languages, size.
```

預期行為：
- 伺服器應該無聲運行，等待客戶端通訊
- 回應應該包含專案結構、語言統計和檔案大小資訊
- 不應出現錯誤訊息

### 5. 工具功能測試

測試核心工具：

```json
// 專案樹
{
  "name": "get_project_tree",
  "arguments": {
    "project": "demo",
    "depth": 3,
    "limit": 50
  }
}

// 尋找檔案路徑
{
  "name": "find_paths",
  "arguments": {
    "project": "demo",
    "pattern": "**/*.go"
  }
}

// 讀取檔案
{
  "name": "read_file",
  "arguments": {
    "project": "demo",
    "path": "main.py",
    "start_line": 1,
    "end_line": 20
  }
}

// AST 查詢
{
  "name": "get_ast",
  "arguments": {
    "project": "demo",
    "path": "main.py",
    "depth": 3
  }
}
```

### 6. 安全性測試

驗證安全功能：

- ✅ 僅允許 `--allow-root` 內的資料夾可訪問
- ✅ 排除 `.git`、`.hg`、`.svn`、`node_modules`、虛擬環境等
- ✅ 不追蹤符號連結
- ✅ 不執行任何程式碼
- ✅ 檔案大小限制 (`--max-file-bytes` 預設 2 MiB)

## 配置選項

| 參數 | 預設值 | 說明 |
|------|--------|------|
| `--allow-root <dir>` | **必要** | 允許助手訪問的資料夾 |
| `--state-dir <dir>` | 使用者設定目錄 | 註冊、快照和緩存 |
| `--parser-cache <dir>` | `runtime/parsers` | 安裝的語法位置 |
| `--auto-install` | `true` | 自動安裝缺失的語法包 |
| `--max-file-bytes` | `2097152` (2 MiB) | 最大可解析的檔案大小 |
| `--max-cache-bytes` | `33554432` (32 MiB) | 緩存保留大小 |
| `--max-cache-entries` | `64` | 記憶體中的原生解析樹 |
| `--max-response-bytes` | `24000` | 每個回應的最大 JSON 載入量 |
| `--max-files` | `20000` | 每個專案掃描的檔案數 |
| `--max-nodes` | `200000` | 每個檔案的 AST 節點數 |
| `--cache-ttl` | `15m` | 緩存和快照的存儲期限 |
| `--timeout` | `10s` | 單一工具呼叫的最大時長 |
| `--enable-language-specific` | off | 啟用 `get_symbols` 和 `get_dependencies` |

## 核心概念

| 概念 | 說明 |
|------|------|
| **Allow root** | 啟動時通過 `--allow-root` 允許的資料夾 |
| **Project** | 助手為 allow root 內的資料夾註冊的名稱 |
| **Paths** | 相對於專案根目錄的路徑，使用正斜線 |
| **Positions** | 行從 1 開始計數，列和位元組偏移量從 0 開始 (UTF-8 位元組) |
| **分頁** | 回應包含最多 `limit` 條目，如果存在 `next_cursor`，使用 `cursor` 參數獲取下一頁 |
| **truncated / incomplete** | `truncated` 表示有更多頁面；`incomplete` 表示安全限制停止了掃描 |
| **Node IDs** | 對相同檔案內容穩定，即使緩存被移除或重新啟動 |

## 故障排除

| 症狀 | 解決方案 |
|------|----------|
| 客戶端顯示伺服器啟動失敗 | 在終端機中運行完整的 `command` + `args`，檢查 stderr |
| 客戶端報告無效 JSON | 某些內容輸出到 stdout。直接指向二進位檔，不要使用會輸出文字或載入雜音 shell profile 的 wrapper |
| `at least one --allow-root is required` | 在 args 中加入 `--allow-root /path` |
| 專案根目錄被拒絕 | 資料夾必須在配置的 `--allow-root` 內 |
| Native FFI library 找不到 / DLL 錯誤 | 再次運行 `install` 或 `build`。`ts_pack_core_ffi` 庫必須位於 `bin/` 中的可執行檔旁邊 |
| `Parser not installed` | 檢查 stderr 日誌；可運行 `bin/packctl --download-all --verify-all` (加入 `--force` 重新安裝) |
| `get_symbols` 找不到 | 使用 `--enable-language-specific` 參數啟動，或使用 `query_ast` |

## 範例用法

### 1. 專案總覽

```
Register /home/me/code/my-app as project my-app with TreeSitterMCP.
Give me an overview of my-app: structure, languages, size.
```

### 2. 尋找測試檔案

```
Find every test file.
```

### 3. 解釋檔案

```
Explain what `src/server.py` does.
```

### 4. 列出函式名稱

```
List all function names in `main.py`.
```

### 5. 搜尋 TODO

```
Find every `TODO` in Go files, with 2 lines of context.
```

### 6. 尋找語法錯誤

```
Which files have syntax errors?
```

### 7. 比較結構變更

```
Snapshot `app.ts`. I'll edit it, then tell me what changed structurally.
```

## 參考資料

### 官方來源

1. **GitHub 儲存庫**
   - URL: https://github.com/HamedFathi/TreeSitterMCP
   - 描述: 主要專案儲存庫，包含完整文檔和範例

2. **Releases 頁面**
   - URL: https://github.com/hamedfathi/TreeSitterMCP/releases
   - 描述: 下載預編譯的二進位檔案和 SHA256 驗證檔案

3. **官方範例配置**
   - URL: https://github.com/HamedFathi/TreeSitterMCP/blob/main/examples/
   - 描述: Claude Desktop、Windows 和其他客戶端的範例設定

### 相關資源

1. **MCP 官方網站**
   - URL: https://modelcontextprotocol.io
   - 描述: Model Context Protocol 的官方文件

2. **Tree-sitter 官方網站**
   - URL: https://tree-sitter.github.io/
   - 描述: Tree-sitter 的官方文件

3. **Tree-sitter Language Pack**
   - URL: https://github.com/xberg-io/tree-sitter-language-pack
   - 描述: 提供 371 種語言的 Tree-sitter grammars

### 驗證來源

1. **MCP Market**
   - URL: https://mcpmarket.com/server/treesitter
   - 描述: TreeSitterMCP 的詳細介紹和功能說明

2. **Agentery**
   - URL: https://agentery.com/agents/treesit_te_r_mcp
   - 描述: TreeSitterMCP 的安裝和替代方案資訊

3. **M8ven**
   - URL: https://m8ven.ai/mcp/hamedfathi/treesittermcp
   - 描述: TreeSitterMCP 的評估報告

## 授權

- **TreeSitterMCP**: MIT License
- **Tree-sitter language pack**: MIT License
- **Tree-sitter Go binding**: MIT License
- **MCP Go SDK**: Apache 2.0

第三方可用程式碼和語法保持各自的授權。

## 更新日誌

- **2026-12-25**: 技術報告撰寫與驗證
  - 參考來源：GitHub 官方文檔、web_search 搜尋結果
  - 驗證狀態：✅ 安裝步驟、✅ 設定方法、✅ 驗證步驟已驗證

*本文檔最後更新：2026-12-25*
