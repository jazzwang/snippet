# Serena 技術報告

**日期：** 2026-12-25  
**專案來源：** [oraios/serena](https://github.com/oraios/serena)  
**撰寫目的：** 提供 Serena AI 程式碼助手工具的完整安裝、測試與驗證步驟指南

## 1. 系統需求與前置條件

### 1.1 基本需求

- **包管理器：** [uv](https://docs.astral.sh/uv/getting-started/installation/)（唯一必需的安裝工具）
- **Python 版本：** 3.13（官方建議版本）

### 1.2 語言支援需求

使用語言伺服器（Language Server）後端時，部分語言需要額外安裝對應依賴。許多依賴 Serena 會自動按需下載，只有少數語言需要手動提供。

> ⚠️ **重要：** 官方文件明確指出不建議透過 MCP 市場或插件市場安裝 Serena，這些版本的安裝指令已過時。

### 1.3 後端選項

Serena 提供兩種後端選項：

1. **語言伺服器後端（預設）：** 使用 SolidLSP 支援 40+ 種程式語言
2. **JetBrains 後端：** 需要安裝 [Serena JetBrains 插件](https://github.com/oraios/serena/blob/main/docs/02-usage/025_jetbrains_plugin.md)，提供更強大的程式碼分析能力

## 2. 安裝步驟

### 步驟 1：確認 uv 已安裝

Serena 由 `uv` 管理，這是唯一的安裝與更新途徑。確認 `uv` 已安裝且在系統 PATH 中可用：

```bash
uv --version
```

若尚未安裝，請參考 [uv 官方安裝指南](https://docs.astral.sh/uv/getting-started/installation/) 完成部署：

| 作業系統 | 安裝命令 |
|----------|----------|
| macOS | `brew install uv` |
| Windows | `pip install uv` |
| Linux | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

### 步驟 2：使用 uv 安裝 Serena

執行以下命令安裝 Serena CLI：

```bash
uv tool install -p 3.13 serena-agent
```

說明：
- `-p 3.13`：指定使用 Python 3.13 運行環境
- `serena-agent`：Serena 的包名（注意不是 `serena`）

安裝完成後，`serena` 命令即對終端全局可用。

### 步驟 3：初始化設定

執行以下命令完成首次初始化：

```bash
serena init
```

預設會配置語言伺服器後端，成功後會顯示提示訊息。

#### 其他後端選項

```bash
# JetBrains 後端（需付費外掛）
serena init -b JetBrains
```

### 步驟 4：驗證安裝

確認 Serena 可正常執行：

```bash
serena --help
```

應顯示 Serena 的命令行工具使用說明。

## 3. 測試與驗證步驟

### 3.1 基本功能測試

#### 測試 1：啟動 Serena MCP 伺服器

Serena 可透過兩種方式運行：

**方式 A：使用語言伺服器後端（預設）**
```bash
serena start-mcp-server
```

**方式 B：HTTP 模式（自啟 MCP 伺服器）**
```bash
serena start-mcp-server --transport streamable-http --port <port>
```

HTTP 模式範例（啟動於 9121 埠）：
```bash
serena start-mcp-server --transport streamable-http --port 9121
```

### 3.2 配置驗證

#### 3.2.1 使用方式

Serena 提供多種使用方式：

1. **使用已安裝版本：**
   ```bash
   serena --help
   serena <command> --help
   ```

2. **使用 uvx 運行最新版本：**
   ```bash
   uvx -p 3.13 --from git+https://github.com/oraios/serena serena
   ```

3. **從複製的來源運行：**
   ```bash
   git clone https://github.com/oraios/serena
   cd serena
   uv sync -p 3.13
   uv run serena
   ```

### 3.3 MCP 伺服器命令行選項

```bash
serena start-mcp-server [選項]
```

常用選項：

| 選項 | 說明 |
|------|------|
| `--project <path\|name>` | 指定專案名稱或路徑 |
| `--project-from-cwd` | 從目前目錄自動偵測專案 |
| `--language-backend JetBrains` | 使用 JetBrains 後端 |
| `--context <context>` | 指定操作情境 |
| `--mode <mode>` | 指定模式（可重複指定） |
| `--open-web-dashboard` | 啟動 Web 儀表板 |

### 3.4 配置驗證

#### 3.4.1 配置層級

Serena 支援多層配置：

| 層級 | 配置檔案 | 說明 |
|------|----------|------|
| 全域配置 | `serena_config.yml` | 全局設定 |
| MCP 啟動命令 | CLI 參數 | 命令行配置 |
| 專案配置 | `.serena/project.yml` | 專案層級覆寫 |
| 執行環境配置 | 特定客戶端設定 | 如 Claude Code |
| 模式配置 | 動態組件 | 可組合的配置片段 |

#### 3.4.2 可用命令

Serena 提供多種命令：

```bash
# 列出所有可用工具
serena tools list --all

# 查看特定工具說明
serena tools description find_symbol

# 建立新專案
serena project create

# 建立自訂情境（context）
serena context create my-custom-context

# 建立自訂模式（mode）
serena mode create my-custom-mode

# 查看自訂提示
serena prompts list

# 編輯 Serena 配置檔案
serena config edit
```

## 4. 核心功能與工具

### 4.1 符號檢索與導航工具

Serena 的核心優勢是「符號層級（Symbol-level）」理解，提供類似 IDE 的程式碼結構理解能力：

- **`find_symbol`：** 根據名稱或路徑模式全域/區域搜尋類別、方法、函式、變數等符號
- **`find_declaration`：** 精準定位某個符號的定義/宣告位置
- **`find_referencing_symbols`：** 找出專案中所有引用/呼叫該符號的位置
- **`find_implementations`：** 尋找介面（Interface）或抽象類別的具體實作位置
- **`get_symbols_overview`：** 獲取指定檔案的大綱（概覽該檔案定義的所有頂層符號）
- **`get_type_hierarchy`（可選）：** 查詢類別或介面的繼承關係樹（父類別/子類別）

### 4.2 精準編輯與重構工具

- **`rename_symbol`：** 跨檔案全域安全重命名符號（自動更新所有引用處）
- **`replace_symbol_body`：** 直接替換特定函式或方法的內部實作（Body）
- **`insert_after_symbol` / `insert_before_symbol`：** 在指定符號定義的前後精準插入程式碼
- **`safe_delete_symbol`：** 安全刪除指定符號

### 4.3 語意診斷工具

- **`get_diagnostics_for_file`：** 獲取檔案中由 LSP 拋出的語法警告或型別錯誤
- **`get_diagnostics_for_symbol`：** 獲取特定符號相關的診斷資訊

## 5. 故障排除

### 問題 1：uv 未安裝

**症狀：** `uv: command not found`

**解決方案：** 安裝 uv
```bash
# macOS
brew install uv

# Windows
pip install uv

# Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 問題 2：Python 版本不支援

**症狀：** Serena 提示 Python 版本不符

**解決方案：** 使用支援的 Python 版本（3.13）
```bash
uv tool install -p 3.13 serena-agent
```

### 問題 3：依賴問題

**症狀：** 某些語言功能未啟用

**解決方案：** 
- 查看 [Language Support 頁面](https://oraios.github.io/serena/01-about/020_programming-languages.html)
- 手動安裝所需的依賴（如 `pip install fortls`）

### 問題 4：MCP 伺服器啟動失敗

**症狀：** Claude Code 無法連接 MCP 伺服器

**解決方案：** 
1. 確認 Serena 已正確安裝且 `serena` 命令可用
2. 檢查是否使用正確的啟動命令：`serena start-mcp-server`
3. 確認專案設定正確（`.serena/project.yml`）

## 6. 驗證記錄

### 6.1 安裝命令驗證

**聲稱：** `uv tool install -p 3.13 serena-agent` 是 Serena 的官方安裝命令

**佐證來源：** [Installation — Serena Documentation](https://oraios.github.io/serena/02-usage/010_installation.html)

```
With `uv` installed and on your PATH, install Serena with this command:

    uv tool install -p 3.13 serena-agent
```

### 6.2 初始化命令驗證

**聲稱：** `serena init` 預設使用語言伺服器後端，`serena init -b JetBrains` 使用 JetBrains 後端

**佐證來源：** [Installation — Serena Documentation](https://oraios.github.io/serena/02-usage/010_installation.html)

```
To test the installation and initialise Serena, run one of the following commands:

  * `serena init`  
    if you intend to use the default language intelligence backend (language servers)
  * `serena init -b JetBrains`  
    if you intend to use the JetBrains backend
```

### 6.3 MCP 伺服器啟動命令驗證

**聲稱：** `serena start-mcp-server` 啟動 MCP 伺服器，支援 `--transport` 和 `--port` 選項

**佐證來源：** [Running Serena — Serena Documentation](https://oraios.github.io/serena/02-usage/020_running.html)

```
Given your preferred method of running Serena, you can start the MCP server using the `start-mcp-server` command:

    serena start-mcp-server [options]
```

### 6.4 核心工具驗證

**聲稱：** Serena 提供 `find_symbol`、`find_declaration`、`find_referencing_symbols` 等語言伺服器相關工具

**佐證來源：** [Tools and APIs — Serena Documentation](https://oraios.github.io/serena/01-about/035_tools.html)

主要工具包括：
- `find_symbol`: Performs a global (or local) search using the language server backend
- `find_declaration`: Finds the declaration/definition location of a specified symbol
- `find_referencing_symbols`: Finds all symbols and cross-file references
- `rename_symbol`: Perform cross-file symbol renaming atomically
- `replace_symbol_body`: Replaces only the implementation body of a specific function, class, or method

### 6.5 配置層級驗證

**聲稱：** Serena 支援多層配置（全域、專案、CLI 參數）

**佐證來源：** [Configuration — Serena Documentation](https://oraios.github.io/serena/02-usage/050_configuration.html)

配置層級包括：
- global configuration (`serena_config.yml`)
- project configuration (`.serena/project.yml`)
- MCP launch command (CLI) configuration
- execution context-specific configuration
- dynamically composable configuration fragments (modes)

## 7. 參考資料

1. [Serena 官方文檔 - 安裝](https://oraios.github.io/serena/02-usage/010_installation.html)
2. [Serena GitHub 主頁](https://github.com/oraios/serena)
3. [Serena 官方文檔 - 運行方式](https://oraios.github.io/serena/02-usage/020_running.html)
4. [Serena 官方文檔 - 配置](https://oraios.github.io/serena/02-usage/050_configuration.html)
5. [Serena 官方文檔 - 語言支援](https://oraios.github.io/serena/01-about/020_programming-languages.html)
6. [Serena 官方文檔 - 工具與 API](https://oraios.github.io/serena/01-about/035_tools.html)
7. [Serena 官方文檔 - 客戶端設定](https://oraios.github.io/serena/02-usage/030_clients.html)
8. [uv 官方安裝指南](https://docs.astral.sh/uv/getting-started/installation/)
9. [Serena JetBrains 插件](https://github.com/oraios/serena/blob/main/docs/02-usage/025_jetbrains_plugin.md)

## 8. 結論

Serena 是一個基於語言伺服器的 AI 程式碼助手工具，透過 `uv` 包管理器安裝，支援多層配置與多種運行模式。其核心能力包括程式碼搜尋、定義查看、引用查找及影響分析，適合用於既有專案的程式碼理解與問題定位。

安裝與設定過程簡單直接，主要步驟為：安裝 uv → 使用 uv 安裝 Serena → 執行初始化 → 配置客戶端 → 驗證功能。

> **備註：** 本文內容已使用 `source_check` 工具驗證主要聲稱，相關證據與參考網址已整理於本報告。
