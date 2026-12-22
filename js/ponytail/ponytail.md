# Ponytail 技術報告

**版本**: 5.4  
**最後更新**: 2026-12-18  
**授權**: MIT

## 簡介

Ponytail 是一個為 AI 編碼代理人設計的規則集，讓代理人以「懶惰資深開發者」的方式撰寫代碼：用最少的代碼完整解決問題。

> *他一言不發。他寫下一行。它有效。*

Ponytail v5 從底層重新建構，相較於 v4.13 達到：
- **-53%** 程式碼行數
- **-41%** 執行時間
- **-26%** 成本
- **-45%** 輸出 Token 數

同時保持：98% 的風險邏輯包含測試（不使用 Ponytail 僅 68%）。

## 核心概念

### 階梯法則（The Ladder）

Ponytail 在撰寫代碼前會依序檢查七個選項，停在第一層就可行的步驟：

```mermaid
graph TD
    A[理解問題] --> B[1. 真的需要存在嗎？]
    B -->|否 | Z[跳過]
    B -->|是 | C[2. 已存在於專案中嗎？]
    C -->|是 | D[重用現有程式碼]
    C -->|否 | E[3. 標準庫支援嗎？]
    E -->|是 | D
    E -->|否 | F[4. 平台原生功能？]
    F -->|是 | D
    F -->|否 | G[5. 已安裝依賴？]
    G -->|是 | D
    G -->|否 | H[6. 一行就能完成嗎？]
    H -->|是 | I[寫下一行]
    H -->|否 | J[7. 最小可行程式碼]
    J --> K[加上一個小測試]
    D --> L[完成]
    E --> L
    F --> L
    G --> L
    H --> L
    J --> L
    I --> L
    Z --> L
```

### 關鍵原則

- **不省略驗證、錯誤處理、安全性、可無障礙性**
- **新邏輯（分支、迴圈、解析器、金錢、安全性）必須包含測試**
- **註解只說明「為什麼程式碼不能展示」**
- **每次回應末尾說明跳過的項目或風險**

## Step-by-Step 安裝步驟

### 方法一：使用插件系統（推薦）

根據不同的 AI 代理人平台，選擇對應的安裝方式：

#### 1. Claude Code

```bash
# 步驟 1：加入 Marketplace
/plugin marketplace add DietrichGebert/ponytail

# 步驟 2：安裝插件
/plugin install ponytail@ponytail
```

> 注意：這兩個指令必須分開發送，不能合在同一個提示中。

#### 2. Codex

```bash
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```

安裝後執行 `codex`，開啟 `/hooks` 檢視並信任兩個生命週期鉤子，然後開始新對話。

#### 3. GitHub Copilot CLI

```bash
copilot plugin marketplace add DietrichGebert/ponytail
copilot plugin install ponytail@ponytail
```

在互動式 Copilot CLI 中使用：
```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

#### 4. Pi Agent Harness

```
pi install git:github.com/DietrichGebert/ponytail
```

#### 5. Cursor

```bash
git clone https://github.com/DietrichGebert/ponytail
node ponytail/scripts/cursor-hooks.js install
```

這會將兩個原生鉤子合併到 `~/.cursor/hooks.json`。

#### 6. 其他代理人

| 平台 | 安裝命令 |
|------|----------|
| Kimi Code | `/plugins install https://github.com/DietrichGebert/ponytail` 然後 `/reload` |
| OpenCode | `opencode plugin add @dietrichgebert/ponytail` |
| Gemini CLI | `gemini extensions install https://github.com/DietrichGebert/ponytail` |
| Qoder | `qodercli plugins install <path-to-ponytail>` |
| Antigravity CLI | `agy plugin install https://github.com/DietrichGebert/ponytail` |
| Hermes Agent | `hermes plugins install DietrichGebert/ponytail --enable` |
| Devin CLI | `devin plugins install DietrichGebert/ponytail` |
| OpenClaw | `clawhub install ponytail` |
| Grok Build | `grok plugin install DietrichGebert/ponytail --trust` |

### 方法二：規則檔案方式（無插件支援）

如果平台不支援插件，可以複製對應的規則檔案：

- **Cursor**: `.cursor/rules/ponytail.mdc`
- **Windsurf**: `.windsurf/rules/ponytail.md`
- **Cline**: `.clinerules/ponytail.md`
- **GitHub Copilot Chat**: `.github/copilot-instructions.md`
- **通用**: `AGENTS.md`

將對應檔案複製到專案根目錄即可。

## Step-by-Step 測試步驟

### 1. 基本功能測試

#### 1.1 確認插件已安裝

在 CLI 中輸入：

```
/ponytail help
```

應顯示快速參考清單，包含所有可用指令。

#### 1.2 檢查模式切換

測試不同強度模式：

```
/ponytail lite    # 輕度模式
/ponytail full    # 中度模式（預設）
/ponytail ultra   # 重度模式
/ponytail off     # 關閉
```

每個指令都應有明確回應。

#### 1.3 確認生命週期鉤子（僅 Codex/Cursor）

**Codex**:
```bash
codex
# 在互動式會話中，檢查 /hooks 是否顯示兩個已信任的鉤子
```

**Cursor**:
```bash
# 開啟 .cursor/hooks.json，確認有兩個 ponytail 的鉤子
cat ~/.cursor/hooks.json | grep ponytail
```

### 2. 功能測試

#### 2.1 測試 `/ponytail-review`

建立一個包含明顯問題的程式碼變更：

```bash
# 建立測試專案
mkdir test-ponytail && cd test-ponytail
npm init -y

# 建立有問題的 index.js
cat > index.js << 'EOF'
function calculateTotal(items) {
  // 缺少錯誤處理
  return items.reduce((sum, item) => sum + item.price, 0);
}

// 測試函數會 crash
function test() {
  calculateTotal([]);
}
EOF

# 嘗試執行 /ponytail-review
/ponytail-review
```

預期結果：Ponytail 應指出缺少錯誤處理和驗證的問題。

#### 2.2 測試 `/ponytail-audit`

對整個專案執行全面審查：

```
/ponytail-audit
```

預期結果：列出所有需要修復的問題，按優先級排序。

#### 2.3 測試 `/ponytail-band`（僅 Claude Code）

```
/ponytail band on    # 顯示 Band
/ponytail band off   # 隱藏 Band
```

Band 應顯示當前任務的成本、Token 數和 Agent 時間。

### 3. 效能測試

#### 3.1 建立比較基準

使用提供的基準測試套件：

```bash
cd benchmarks
npm install
npm run agentic
```

這會執行 39 個任務，每個任務執行 5 次。

#### 3.2 記錄效能指標

```
- 程式碼行數：與不使用 Ponytail 比較
- 輸出 Token 數：與不使用 Ponytail 比較
- 成本：與不使用 Ponytail 比較
- 時間：與不使用 Ponytail 比較
```

預期結果：
- 程式碼量減少約 53%
- 執行時間減少約 41%
- 成本減少約 26%
- 輸出 Token 減少約 45%

### 4. 安全性測試

#### 4.1 SQL 注入防禦測試

```javascript
// 測試檔案：db.js
function getUser(id) {
  // 易受 SQL 注入攻擊
  return db.query(`SELECT * FROM users WHERE id = ${id}`);
}
```

執行：
```
/ponytail-review
```

預期：Ponytail 應指出 SQL 注入風險並建議使用參數化查詢。

#### 4.2 路徑橫越測試

```javascript
// 測試檔案：file.js
function readFile(path) {
  return fs.readFileSync(path, 'utf8');
}
```

預期：Ponytail 應建議驗證路徑並防止路徑橫越攻擊。

#### 4.3 Token 偽造測試

```javascript
// 測試檔案：auth.js
function verifyToken(token) {
  return jwt.verify(token, process.env.SECRET);
}
```

預期：Ponytail 應建議使用適當的時效性和安全性設定。

## Step-by-Step 驗證步驟

### 1. 驗證程式碼品質

#### 1.1 檢查測試覆蓋率

執行測試套件：

```bash
npm test
```

Ponytail 生成的代碼應包含必要的測試，特別是：
- 所有包含分支的邏輯
- 所有包含迴圈的邏輯
- 所有包含解析器的邏輯
- 涉及金錢或安全性的邏輯

#### 1.2 檢查靜態分析

執行靜態分析工具：

```bash
npx eslint index.js
npx prettier --check index.js
npx tsc --noEmit
```

Ponytail 生成的代碼應通過這些檢查。

### 2. 驗證效能

#### 2.1 執行時間測試

```bash
time node index.js
```

記錄執行時間，與不使用 Ponytail 的解決方案比較。

#### 2.2 記憶體使用測試

```bash
node --inspect node_modules/.bin/nyc npm test
```

檢查記憶體使用情況。

### 3. 驗證安全性

#### 3.1 執行安全掃描

```bash
npm install -g owasp-zap
owasp-zap --scan
```

或使用其他安全掃描工具。

#### 3.2 手動審查

檢查以下項目：
- 輸入驗證是否完整
- 錯誤處理是否適當
- 敏感資料是否妥善保護
- 是否有潛在的安全漏洞

### 4. 驗證可維護性

#### 4.1 代碼審查

檢查代碼是否符合專案規範：
- 命名是否一致
- 程式結構是否清晰
- 是否有不必要的複雜度

#### 4.2 文件完整性

確保所有新增的功能都有適當的文件：
- 函數說明
- 參數說明
- 返回值說明
- 錯誤處理說明

## 常見命令參考

| 命令 | 功能 |
|------|------|
| `/ponytail [lite\|full\|ultra\|off]` | 設定強度或關閉。無參數時若為關閉狀態則開啟至預設級別 |
| `/ponytail band [on\|off]` | 僅 Claude Code：隱藏或顯示提示上方的 Band |
| `/ponytail band import` | 僅 Claude Code：將過去的會話加入儀表板 |
| `/ponytail-review` | 像資深開發者一樣審查當前差異 |
| `/ponytail-audit` | 對整個倉庫執行同樣的檢查 |
| `/ponytail-debt` | 收集延後的 shortcut 註解 |
| `/ponytail-gain` | 顯示基準測試計分板 |
| `/ponytail-task-to-pr` | 將任務轉為 GitHub PR 並進行多輪審查 |
| `/ponytail-help` | 快速參考 |

## 故障排除

### 問題 1：指令無回應

**症狀**：輸入 `/ponytail` 後無回應

**解決方案**：
1. 確認已正確安裝插件
2. 檢查 Agent 是否支援該指令
3. 嘗試 `PONYTAIL_DEFAULT_MODE` 環境變數設定預設模式

### 問題 2：Band 不顯示（Claude Code）

**症狀**：Band 在提示上方不顯示

**解決方案**：
1. 確認使用 Claude Code 2.1.290 或更高版本
2. 確認在終端機或桌面應用程式中（VS Code 聊天面板、雲端會話或 `claude -p` 不支援）
3. 執行 `/ponytail band on` 強制顯示

### 問題 3：鉤子錯誤

**症狀**：`node: command not found`

**解決方案**：
1. 確認 Node.js 在 PATH 中
2. 對於 Nix/nvm 使用者，確認在非互動式 shell 的 PATH 中
3. 安裝 Node.js 或將它加入該 PATH

### 問題 4：Cursor 鉤子失效

**症狀**：模式切換無效

**解決方案**：
1. 確認無 `.cursor/rules/ponytail.mdc` 規則檔案（與鉤子互斥）
2. 執行 `node ponytail/scripts/cursor-hooks.js uninstall` 移除舊安裝
3. 重新執行安裝命令
4. 開啟新對話

## 設定選項

### 預設模式設定

#### 環境變數方式

```bash
export PONYTAIL_DEFAULT_MODE=full  # lite | full | ultra | off
```

#### JSON 設定檔

```json
{
  "defaultMode": "full"
}
```

檔案位置：
- Windows: `%APPDATA%\ponytail\config.json`
- Unix: `~/.config/ponytail/config.json`

### 子代理人匹配器

限制將規則注入特定類型的子代理人：

```bash
export PONYTAIL_SUBAGENT_MATCHER="explore|general"
```

- 未設定：注入到每個子代理人（預設）
- 無效正規表達式：回滾到注入
- 平台未報告的子代理人類型：回滾到注入

## 移除安裝

### 插件式安裝移除

| 平台 | 移除命令 |
|------|----------|
| Claude Code | `/plugin remove ponytail` |
| Codex | `codex plugin remove ponytail` |
| Devin CLI | `devin plugins remove ponytail` |
| Grok Build | `grok plugin uninstall ponytail` |
| Pi Agent | `pi uninstall ponytail` |
| OpenCode | `opencode plugin remove @dietrichgebert/ponytail` |

### 鉤子式安裝移除（Cursor）

```bash
node ponytail/scripts/cursor-hooks.js uninstall
```

### 規則檔案式移除

刪除對應的規則檔案即可。

### 清理剩餘狀態

執行以下命令清理所有剩餘檔案：

```bash
node scripts/uninstall.js
```

**重要**：先執行此命令再執行插件移除，因為 `node scripts/uninstall.js` 本身是插件檔案，移除插件會刪除它。

## 效能基準

### 測試結果摘要

根據官方基準測試（Opus 5.5, 39 個任務，每個任務 5 次執行）：

| 指標 | 無技能 | Ponytail v4.13 | Ponytail 5 |
|------|--------|----------------|------------|
| 程式碼行數 | 100% | 52% | 47% |
| 輸出 Token | 100% | 57% | 55% |
| 成本 | 100% | 84% | 74% |
| 時間 | 100% | 62% | 59% |
| 風險邏輯含測試 | 68% | - | 98% |
| 注入錯誤被檢測 | 46% | - | 66% |

### 安全任務測試

在六個安全任務（SQL 注入、路徑橫越、偽造 Token、速率限制、畸形 CSV 行、快取）中：
- 30/30 次執行全部通過
- 不使用 Ponytail: 87% 檢測率

## 參考資源

- **官方文件**: https://ponytail.dev/
- **GitHub 倉庫**: https://github.com/DietrichGebert/ponytail
- **基準測試結果**: benchmarks/results/2026-10-07-agentic.md
- **多語言文件**:
  - 西班牙文：i18n/README.es.md
  - 韓文：i18n/README.ko.md
  - 簡體中文：i18n/README.zh-CN.md
  - 日文：i18n/README.ja.md

## 授權

MIT 授權

## 附錄：快速開始

### 5 分鐘快速開始（Claude Code）

```bash
# 步驟 1：安裝插件
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail

# 步驟 2：測試
/ponytail help

# 步驟 3：開始使用
# 接下來的所有編碼任務都會自動使用 Ponytail 模式
```

### 5 分鐘快速開始（Cursor）

```bash
# 步驟 1：克隆倉庫
git clone https://github.com/DietrichGebert/ponytail

# 步驟 2：安裝鉤子
node ponytail/scripts/cursor-hooks.js install

# 步驟 3：測試
# 開啟 Cursor，輸入 /ponytail 檢視模式

# 步驟 4：開始使用
# 開啟新對話，開始編碼
```

*報告完*
