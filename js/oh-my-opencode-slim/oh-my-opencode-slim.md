# oh-my-opencode-slim 技術報告

**報告日期**: 2026-12-15  
**版本**: v3.x  
**倉庫**: https://github.com/alvinunreal/oh-my-opencode-slim  

## 摘要

oh-my-opencode-slim 是一款針對 OpenCode 開發的代理編排外掛（plugin），內建一支各有專長的代理團隊（Pantheon），能在單一 Orchestrator 的調度下，平行執行程式碼探勘、文件查閱、架構審查、UI 實作與範圍明確的實作任務。本報告詳細說明安裝、測試與驗證步驟，以繁體中文（台灣技術用詞）撰寫。

## 系統需求

- **OpenCode 版本**: 2.4.3 或更新
- **Node.js 環境**: 支援 Bun 或 npm
- **網路環境**: 需能存取模型供應商 API

## 一、安裝步驟

### 步驟 1：快速安裝（推薦新手）

使用官方發布的 CLI 套件，一鍵安裝：

```bash
# 使用 Bun（推薦）
bunx oh-my-opencode-slim@latest install

# 使用 npm
npx oh-my-opencode-slim@latest install

# 無圖形介面安裝（適合腳本自動化）
bunx oh-my-opencode-slim@latest install --no-tui
```

### 步驟 2：從原始碼安裝（開發者或需要最新功能）

若需使用最新功能、更容易除錯，或需要本機開發環境：

```bash
# 1. 複製原始碼至本機
git clone https://github.com/alvinunreal/oh-my-opencode-slim.git ~/repos/oh-my-opencode-slim

# 2. 進入資料夾
cd ~/repos/oh-my-opencode-slim

# 3. 安裝相依套件
bun install

# 4. 編譯
bun run build

# 5. 執行安裝
bun dist/cli/index.js install
```

> **注意**: 安裝程式會自動將本機儲存庫路徑加入 `~/.config/opencode/opencode.json` 的 `plugins` 陣列，讓 OpenCode 從該資料夾載入外掛。

### 步驟 3：選擇預設組合（Preset）

安裝時可指定預設組合：

```bash
# 使用 OpenAI 預設組合（預設值）
bunx oh-my-opencode-slim@latest install

# 使用 OpenCode Go 預設組合（啟用 Observer 視覺代理）
bunx oh-my-opencode-slim@latest install --preset=opencode-go
```

## 二、驗證與設定步驟

### 步驟 1：登入供應商帳號

安裝後，需先登入模型供應商帳號：

```bash
# 登入（互動式）
opencode auth login

# 列出已登入的供應商
opencode auth list

# 重新整理並列出可用模型
opencode models
```

### 步驟 2：檢查外掛狀態

開啟 OpenCode 並執行：

```bash
# 檢查插件是否載入
opencode /plugins
```

若插件載入失敗，請檢查：
- 供應商帳號是否登入成功
- OpenCode 版本是否 >= 2.4.3
- 設定檔路徑是否有寫入權限

### 步驟 3：配置代理模型（可選）

預設安裝會生成 `~/.config/opencode/oh-my-opencode-slim.json`，預設包含 OpenAI 與 OpenCode Go 兩組預設組合。

開啟設定檔並依需求調整：

```jsonc
{
  "$schema": "https://unpkg.com/oh-my-opencode-slim@latest/oh-my-opencode-slim.schema.json",
  "preset": "openai",
  "presets": {
    "openai": {
      "orchestrator": { 
        "model": "openai/gpt-6.1-sol", 
        "variant": "medium", 
        "skills": ["*"] 
      },
      "oracle": { 
        "model": "openai/gpt-6.1-sol", 
        "variant": "high", 
        "skills": ["simplify"] 
      },
      "explorer": { 
        "model": "openai/gpt-6-luna", 
        "variant": "low", 
        "skills": [] 
      },
      "designer": { 
        "model": "openai/gpt-6-luna", 
        "variant": "medium", 
        "skills": [] 
      },
      "fixer": { 
        "model": "openai/gpt-6.1-sol", 
        "variant": "low", 
        "skills": [] 
      }
    }
  }
}
```

> **建議**: 建議先了解背景編排（Background Orchestration）的運作方式。**Orchestrator 提示詞** 包含排程規則、專家路由邏輯，以及何時該把工作指派給背景代理的門檻。

### 步驟 4：啟用多工器整合（Multiplexer Integration）

由於背景代理現在是預設的工作流程，**強烈建議**啟用並設定 **[Multiplexer Integration](docs/multiplexer-integration.md)**：

- 自動在專屬的 Tmux、Zellij、Herdr、cmux、kitty、WezTerm 或 Orca 窗格中開啟每個代理
- 讓你在 Orchestrator 持續協調工作階段的同時，即時觀看各專家工作

在 OpenCode v2 主機上，窗格可搭配共用的背景服務或明確指定的 `--server` 運作。

## 三、測試步驟

### 步驟 1：Ping 測試所有代理

開啟 OpenCode 後，執行：

```bash
# Ping 所有代理
ping all agents
```

預期結果：所有代理應即時回應，顯示「online」狀態。

<div align="center">
  <img src="https://raw.githubusercontent.com/alvinunreal/oh-my-opencode-slim/master/img/ping.png" alt="Ping all agents" width="600">
  <p><i>確認所有已設定的代理都已上線並準備就緒。</i></p>
</div>

若有任何代理沒有回應，請檢查：
- 供應商帳號是否登入成功
- 設定檔中的模型名稱是否正確
- OpenCode 版本是否支援該模型

### 步驟 2：測試基本功能

請 Orchestrator 執行以下測試任務：

```text
請幫我檢查這個專案的結構，並生成一份 codemap。
```

或

```text
請分析這個程式碼區塊，並提出可能的改進建議。
```

預期結果：
- Explorer 代理會進行程式碼庫探勘
- Oracle 代理會提供架構建議
- 若有問題，Fixer 代理會嘗試修正

### 步驟 3：測試 Council 功能（多模型綜合）

測試平行執行多個模型並綜合出單一答案的功能：

```text
請對這兩種架構方案進行比較並給出建議。
```

或使用觸發詞：

```text
@Council 請分析這個問題
```

預期結果：
- Council 代理會平行派發多個 councillor
- 收集各模型判斷後綜合出單一裁決

## 四、完整驗證清單

### ✅ 基本功能驗證

| 功能 | 測試命令 | 預期結果 |
|------|----------|----------|
| 插件載入 | `opencode /plugins` | 顯示 oh-my-opencode-slim 已啟用 |
| 代理 Ping | `ping all agents` | 所有代理顯示 online |
| 基本任務 | `/codemap` | 生成階層式程式碼地圖 |
| 代理委派 | `@explorer 請搜尋 X` | Explorer 代理回應 |
| Council | `@council 請分析 Y` | Council 代理平行執行並綜合 |

### ✅ 進階功能驗證

| 功能 | 測試命令 | 預期結果 |
|------|----------|----------|
| Deepwork | `/deepwork <task>` | 分階段執行，每階段有 Oracle 審查 |
| Clonedeps | `clone dependencies` | 複製相依套件原始碼供檢視 |
| Verification Planning | 自動觸發 | 非瑣碎變更前規劃驗證證據路徑 |
| Worktrees | `work in a worktree` | 使用 Git 工作樹進行隔離開發 |

## 五、預設組合（Preset）說明

### 可用預設組合

| 名稱 | 說明 | 適用情境 |
|------|------|----------|
| **openai** | 預設組合，所有代理使用 OpenAI 模型 | 一般開發工作 |
| **opencode-go** | 使用 OpenCode Go 模型，啟用 Observer 視覺代理 | 需要視覺分析的工作 |
| **authors** | 作者日常使用的設定，含第三方技能 | 追求最佳效能 |
| **thirty-dollars** | 以 Codex Plus 與 GitHub Copilot Pro 為核心，約 $30/月 | 預算有限 |
| **forty-dollars** | 搭配 Claude Pro 與 ChatGPT Plus，約 $40/月 | 高品質需求 |

### 切換預設組合

在執行期間切換：

```bash
/preset <preset-name>
```

- `/preset <name>`：套用到目前工作階段（不需重新啟動）
- `/preset`：開啟一個綁定某預設組合的空白新工作階段
- 手動修改設定檔：改變之後新工作階段的預設值

## 六、故障排除

### 問題 1：安裝失敗

**症狀**: `bunx oh-my-opencode-slim@latest install` 執行失敗

**解決方法**:
```bash
# 檢查相依套件
bun install

# 檢查配置路徑是否有寫入權限
ls -la ~/.config/opencode/

# 使用 --help 查看所有旗標選項
bunx oh-my-opencode-slim@latest install --help

# 重新執行
bunx oh-my-opencode-slim@latest install
```

### 問題 2：代理沒有回應

**症狀**: `ping all agents` 顯示部分代理 offline

**解決方法**:
```bash
# 檢查供應商帳號
opencode auth list

# 列出可用模型
opencode models

# 檢查插件狀態
opencode /plugins

# 在專案目錄執行診斷
cd /path/to/project
oh-my-opencode-slim doctor
```

### 問題 3：窗格無法開啟

**症狀**: Multiplexer 整合後窗格無法開啟

**解決方法**:
```bash
# 使用共享服務或明確指定 --server
# --standalone 不支援 Slim 窗格

# 檢查 OpenCode 版本
opencode --version
# 需要 >= 2.4.3
```

詳細設定請參閱 [Multiplexer Integration](docs/multiplexer-integration.md)

### 問題 4：模型找不到

**症狀**: 設定檔中的模型名稱無法識別

**解決方法**:
```bash
# 列出所有可用模型
opencode models

# 檢查模型名稱是否正確
# 可於 ~/.config/opencode/oh-my-opencode-slim.json 中修正
```

## 七、更新步驟

若從本機原始碼安裝，更新流程如下：

```bash
# 1. 拉取最新變更
cd ~/repos/oh-my-opencode-slim
git pull

# 2. 重新安裝相依套件
bun install

# 3. 重新編譯
bun run build

# 4. 重新啟動 OpenCode
# 或使用 /reload 指令重新載入
```

若使用 npm 安裝，則自動更新：

```bash
# 更新 oh-my-opencode-slim 套件
npm install -g oh-my-opencode-slim@latest

# 或
bun add -g oh-my-opencode-slim@latest
```

## 八、卸載步驟

若要移除 oh-my-opencode-slim：

### 步驟 1：從 OpenCode 配置中移除

```bash
# 編輯 ~/.config/opencode/opencode.json
# 從 plugins 陣列中移除 oh-my-opencode-slim

# 若使用獨立設定，也需從 tui.json 中移除
# 請尊重 OPENCODE_CONFIG_DIR 環境變數
```

### 步驟 2：移除設定檔（可選）

若不再需要，可移除：
- `~/.config/opencode/oh-my-opencode-slim.json`
- `.opencode/oh-my-opencode-slim.json`

### 步驟 3：清理技能（可選）

內建技能會隨插件移除。若手動複製過技能至：
- `~/.config/opencode/skills/`

請保留仍需要的技能，移除不需要的。

### 步驟 4：重新啟動驗證

```bash
# 重新啟動 OpenCode
# 執行 opencode /plugins 確認 oh-my-opencode-slim 已消失
```

## 九、相關資源

### 官方文件

- [安裝指南](https://github.com/alvinunreal/oh-my-opencode-slim/blob/master/docs/installation.md)
- [設定參考](https://github.com/alvinunreal/oh-my-opencode-slim/blob/master/docs/configuration.md)
- [技能說明](https://github.com/alvinunreal/oh-my-opencode-slim/blob/master/docs/skills.md)
- [市集套件](https://github.com/alvinunreal/oh-my-opencode-slim/blob/master/docs/marketplace.md)
- [多工器整合](https://github.com/alvinunreal/oh-my-opencode-slim/blob/master/docs/multiplexer-integration.md)

### 社群資源

- [官網](https://ohmyopencodeslim.com)
- [市集](https://ohmyopencodeslim.com/marketplace)
- [Telegram 頻道](https://t.me/boringdystopiadevelopment)
- [捐款支援](https://ohmyopencodeslim.com/donate)

## 十、授權與貢獻

- **授權**: 請參閱 [LICENSE](https://github.com/alvinunreal/oh-my-opencode-slim/blob/master/LICENSE)
- **貢獻者**: 超過 149 位貢獻者
- **市集**: 歡迎提交你的代理至 [Marketplace](https://github.com/alvinunreal/oh-my-opencode-marketplace#contributing-a-package)

## 附錄：代理角色說明

| 代理 | 職責 | 預設模型 | 推薦模型 |
|------|------|----------|----------|
| **Orchestrator** | 首席委派者與策略協調者 | gpt-6.1-sol (medium) | claude-opus-5-5, gemini-4-argon |
| **Explorer** | 程式碼庫偵察與外部研究 | gpt-6-luna | gpt-6-luna, deepseek-flash |
| **Oracle** | 策略顧問與最後的除錯者 | gpt-6.1-sol (high) | gpt-6-astra, claude-opus-5-5 |
| **Council** | 多 LLM 共識與綜合 | 由設定檔決定 | 強力的 Council 模型 + 多元 councillor |
| **Designer** | UI/UX 實作與卓越視覺 | gpt-6-luna | claude-opus-5-5, gemini-4-argon |
| **Fixer** | 快速實作專家 | gpt-6.1-sol (low) | gpt-6.1-sol, claude-opus-5-5 |

**報告結束**
