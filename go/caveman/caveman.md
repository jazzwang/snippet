# Caveman 技術報告

**日期：** 2026-12-15  
**來源：** https://github.com/juliusbrussee/caveman  
**版本：** v5.1.0

## 摘要

Caveman 是一個 AI 程式碼代理（AI Coding Agent）優化工具，透過「少說少讀」原則減少 AI 模型的 token 消耗。其核心技術包括：

1. **Say Less（少說）**：AI 回答更精簡，代碼保持完整
2. **Read Less（少讀）**：壓縮 AI 讀取的檔案、日誌、測試輸出
3. **Auto**：自動選擇最佳模型與 effort 等級
4. **Blocks**：代碼模式，重複運用的腳本只寫一次
5. **Browse**：壓縮網頁內容
6. **Waste Fixes**：找出 token 消耗並修正

### 效能數據

| 測試 | 結果 |
|------|------|
| Adobe Research CAVEWOMAN 研究 | 8 個模型、5 個數據集，成本降低 **1.4~2.4×** |
| Elastic Elasticsearch Labs | **63.6%** 更少回應 token，"Zero information loss" |
| JetBrains 86 個實戰任務 | 無明顯品質損失 (p = 0.82)，8.5% 更少輸出 token |
| Caveman 5.0 Read Less | **42.9%** 更便宜的會話，32/32 任務全部通過 |

## 一、系統需求

- **Node.js** 22.13+（CLI 核心功能）
- **npm** 12+ 或 **Bun**
- 支援的 AI 代理：Claude Code、Gemini CLI、Codex、Cursor、OpenCode、Pi、Hermes、OpenClaw 等 30+ 個

## 二、安裝步驟

### 2.1 快速安裝（推薦）

#### 2.1.1 macOS / Linux / WSL / Git Bash

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash
```

#### 2.1.2 Windows（PowerShell 5.1+）

```powershell
irm https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.ps1 | iex
```

> **注意：** PowerShell 執行策略可能需要調整：
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
> ```

### 2.2 預覽安裝

安裝前預覽會執行的命令：

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash -s -- --dry-run
```

### 2.3 單一代理安裝

#### 2.3.1 Claude Code（自動啟動）

```bash
claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman
```

#### 2.3.2 Gemini CLI（自動啟動）

```bash
gemini extensions install https://github.com/JuliusBrussee/caveman
```

#### 2.3.3 Codex（自動啟動）

```bash
npx -y github:JuliusBrussee/caveman -- --only codex
```

#### 2.3.4 Cursor（自動啟動）

```bash
npx -y github:JuliusBrussee/caveman -- --only cursor
```

#### 2.3.5 其他代理（需手動啟用）

```bash
# Windsurf（每會話啟動）
npx skills add JuliusBrussee/caveman -a windsurf -g

# Cline（每會話啟動）
npx skills add JuliusBrussee/caveman -a cline -g

# OpenClaw（自動啟動）
npx -y github:JuliusBrussee/caveman -- --only openclaw
```

### 2.4 手動安裝（無 curl | bash）

```bash
# 複製倉庫
git clone https://github.com/JuliusBrussee/caveman.git
cd caveman

# 預覽所有命令
node installer/install.js --dry-run --all

# 查看所有支援的代理
node installer/install.js --list

# 安裝所有偵測到的代理
node installer/install.js --all
```

### 2.5 安裝參數說明

| 參數 | 說明 |
|------|------|
| `--all` | 預設安裝 + `--with-init`（專案本地規則檔案） |
| `--minimal` | 僅安裝插件/擴充套件，無 hook 或規則 |
| `--only <id>` | 單一代理安裝，可重複使用 |
| `--dry-run` | 列印所有命令，不實際執行 |
| `--with-init` | 在當前專案加入永久生效的規則檔案 |
| `--with-mcp-shrink` | 註冊 `caveman-shrink` MCP Proxy（選配） |
| `--no-hooks` | 強制關閉所有 hook 安裝 |
| `--force` | 即使已安裝也重新執行 |
| `--uninstall` | 移除所有安裝 |

## 三、測試步驟

### 3.1 確認安裝狀態

```bash
# 查看所有偵測到的代理
node installer/install.js --list

# 檢查 CLI 版本
caveman --version
```

預期輸出：約 30 行，顯示支援的代理列表，已偵測的會被標記。

### 3.2 測試 Claude Code

#### 3.2.1 啟動會話

打開 Claude Code，輸入 `/caveman` 啟用。

#### 3.2.2 測試回答格式

問一個技術問題：

```
What is closures in JS?
```

**預期回答特徵：**

- 直接回答，無問候語或重複
- 每個句子一個概念
- 技術術語保持完整
- 代碼、路徑、錯誤訊息一字不改

#### 3.2.3 檢查狀態旗標

```bash
cat "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-active"
```

**預期輸出：**
```
caveman
```

### 3.3 測試其他代理

#### 3.3.1 Gemini CLI

```bash
echo "What is React hooks?" | gemini
```

啟動 Gemini CLI，輸入 `/caveman` 或 `caveman mode`。

#### 3.3.2 Codex

啟動 Codex，輸入 `$caveman` 啟用。

#### 3.3.3 Cursor

打開 Cursor Agents Window，或輸入 `/caveman`。

## 四、驗證步驟

### 4.1 基本功能驗證

#### 4.1.1 檢查狀態欄

Claude Code 狀態欄底部應顯示橙色 `[CAVEMAN]`。

#### 4.1.2 測試停用功能

在任一代理中輸入：

```
stop caveman
```

確認 AI 回答恢復正常格式。

#### 4.1.3 檢查會話狀態檔案

```bash
# 查看所有會話狀態
ls "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-sessions/"

# 檢查當前激活狀態
cat "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-active"
```

### 4.2 效能驗證

#### 4.2.1 測試 Read Less（少讀）

```bash
# 壓縮測試輸出
caveman shrink -- pnpm test

# 壓縮大型檔案
caveman compress -- path/to/large/file.json
```

**預期：** 大幅減少 token 數量，同時保持資訊完整性。

#### 4.2.2 測試 Blocks（代碼模式）

創建一個測試腳本：

```bash
cat > test-summary.mjs << 'EOF'
#!/usr/bin/env node
const { execSync } = require('child_process');
try {
  const result = execSync('pnpm test', { encoding: 'utf8' });
  console.log(result);
} catch (error) {
  console.error(error.stdout);
  process.exit(1);
}
EOF
```

AI 應該自動使用 `test-summary` 命令而非重複執行原始命令。

#### 4.2.3 測試 Browse

```bash
# 壓縮網頁內容
caveman browse https://example.com
```

**預期：** 大幅減少網頁 token 消耗。

### 4.3 完整會話驗證

#### 4.3.1 測試完整開發流程

```bash
# 啟動新會話
claude

# 輸入需求
"Create a React component that fetches data from an API and displays it"

# 預期：AI 以 caveman 風格回答，token 消耗減少
```

#### 4.3.2 測試 Auto 功能（需先登入）

```bash
# 登入 Caveman Cloud
caveman login

# Auto 功能應在模型選擇器中顯示
```

**預期：** Auto 自動選擇最佳模型與 effort 等級。

## 五、故障排除

### 5.1 Claude Code 未啟用

#### 5.1.1 檢查代理是否偵測到

```bash
node installer/install.js --list
```

若 `claude` 未顯示，表示 `claude` 命令未加入 PATH。

#### 5.1.2 檢查 hook 是否安裝

```bash
cat ${CLAUDE_CONFIG_DIR:-$HOME/.claude}/settings.json | grep -A 5 hooks
```

應包含 `caveman-activate.js` 和 `caveman-mode-tracker.js`。

#### 5.1.3 重新執行安裝

```bash
node installer/install.js --force
```

#### 5.1.4 檢查 SessionStart hook 是否執行

```bash
# 手動測試 hook
node ${CLAUDE_CONFIG_DIR:-$HOME/.claude}/hooks/caveman-activate.js < /dev/null

# 檢查狀態旗標檔案
cat ${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-active
```

### 5.2 Windows hook 失敗

#### 5.2.1 使用 PowerShell 而非 Git Bash

```powershell
irm https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.ps1 | iex
```

#### 5.2.2 檢查 PowerShell 版本

```powershell
$PSVersionTable.PSVersion
```

**要求：** PowerShell 5.1+

#### 5.2.3 調整執行策略

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### 5.3 settings.json 損毀

#### 5.3.1 檢查備份

```bash
cat ${CLAUDE_CONFIG_DIR:-$HOME/.claude}/settings.json.bak
```

#### 5.3.2 手動修復

若無備份，從 shell history 或 version control 還原。

### 5.4 管理環境無法安裝 hook

使用僅規則檔案路徑：

```bash
# 技能安裝無 hook
node installer/install.js --only cursor --no-hooks

# 或僅專案本地規則
node src/tools/caveman-init.js --only cursor
```

## 六、更新

### 6.1 Claude Code

```bash
claude plugin update caveman@caveman
```

### 6.2 其他代理

| 代理 | 更新命令 |
|------|----------|
| Gemini CLI | `gemini extensions update` |
| npx skills add | 重新執行相同命令 |
| Hooks / rule files | 重新執行安裝器 |
| caveman CLI | `npm install -g @caveman-ai/cli@latest` |

### 6.3 通用更新

```bash
# 重新執行安裝器（安全，僅覆寫擁有者檔案）
npx -y github:JuliusBrussee/caveman
```

## 七、移除安裝

### 7.1 完整移除

```bash
npx -y github:JuliusBrussee/caveman -- --uninstall
```

**注意：** 此命令需在 `npm uninstall -g @caveman-ai/cli` 之前執行。

### 7.2 移除後手動清理（如需要）

```bash
# 移除技能
npx skills remove JuliusBrussee/caveman -g

# 移除歷史記錄
rm -f ${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-history.jsonl

# 移除會話狀態
rm -rf ${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-sessions/
rm -f ${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-active*
```

## 八、隱私與安全

### 8.1 安裝器不發回遠端

安裝器僅寫入本地：

- `$CLAUDE_CONFIG_DIR`（預設 `~/.claude/`）
- 各代理的 config 位置
- 當前工作目錄（僅 `--with-init`）
- `$CODEX_HOME`（如偵測到 Codex）
- `~/.omp/caveman-plugin/`（如使用 OMP）

### 8.2 CLI 通訊

CLI 預設啟用通訊，可透過 `caveman telemetry off` 停用。

### 8.3 完整資料流向

詳細說明請參閱：[SECURITY.md](https://github.com/JuliusBrussee/caveman/blob/main/SECURITY.md)

## 九、參考文件

- [安裝指南](https://github.com/JuliusBrussee/caveman/blob/main/INSTALL.md)
- [Windows 安裝手冊](https://github.com/JuliusBrussee/caveman/blob/main/docs/install-windows.md)
- [技術架構](https://github.com/JuliusBrussee/caveman/blob/main/docs/technical/architecture.md)
- [Trim-2 技術](https://github.com/JuliusBrussee/caveman/blob/main/docs/technical/trim-2.md)
- [Auto 模型選擇](https://github.com/JuliusBrussee/caveman/blob/main/docs/AUTO-BENCHMARK.md)
- [Proxy 與 Provider](https://github.com/JuliusBrussee/caveman/blob/main/docs/technical/proxy-and-providers.md)

## 十、授權

- **主程式碼：** Apache-2.0
- **MIT 許可：** LICENSE-MIT

*報告撰寫日期：2026-12-15*
