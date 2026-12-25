# rtk

> CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies

- Git Repo
  - https://github.com/rtk-ai/rtk
- Website
  - https://www.rtk-ai.app/

## 2026-05-24

- 緣起：
  - 不得不裝的 AI 省錢工具｜GitHub 萬星項目｜rtk
  - https://www.youtube.com/watch?v=KAxFA1Rmh6U
- 原理：從影片聽起來是使用 hook，所以 Linux 或 macOS 比較簡單。Windows 只能靠 CLAUDE.md 來啟用。

## 2026-12-25

### rtk 整合技術報告

> 技術報告日期：2026-12-25  
> 作者：AI Agent  
> 語言：繁體中文（台灣技術用詞）

### 摘要

RTK (Rust Token Killer) 是一個能減少 **60-90%** LLM Token 消耗的 CLI 代理工具。本報告詳細說明如何將 RTK 整合到 **Pi (pi.dev)** 和 **OpenCode** 編碼代理中，包含 step-by-step 安裝、測試、驗證步驟。

RTK 透過攔截標準終端指令輸出（如 `cargo test`、`git status`、`npm run`、`pytest` 等），在傳送給 LLM 上下文之前過濾掉冗餘資訊，大幅節省 Token 使用量。

### 1. 系統需求

#### 1.1 基本環境

- **作業系統**: Windows、macOS、Linux（含 WSL）
- **Rust 工具鏈**: `rustup` 已安裝（用於編譯 RTK）
- **Node.js**: 僅 OpenCode 插件需要（Node.js >= 18）
- **Pi / OpenCode**: 已安裝並可正常運作

#### 1.2 版本要求

| 組件 | 最低版本 |
|------|----------|
| RTK | >= 0.25.0 |
| Pi | 任意版本（透過 extension） |
| OpenCode | >= 1.18.29 |
| Oh My Pi (OMP) | 任意版本（與 Pi 共用 extension） |

### 2. 安裝步驟

#### 2.1 安裝 RTK 主程式

##### 方式 A：Homebrew（macOS / Linux）

```bash
brew install rtk-ai/tap/rtk
```

##### 方式 B：winget（Windows）

```powershell
winget install rtk-ai.rtk
```

##### 方式 C：安裝腳本（通用）

```bash
curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
```

##### 方式 D：Cargo（自編譯）

```bash
cargo install --git https://github.com/rtk-ai/rtk rtk
```

#### 2.2 驗證安裝

```bash
rtk --version
rtk gain
```

**重要檢查**：執行 `rtk gain` 應顯示節省儀表板（savings dashboard），而非 "command not found"。這表示已安裝正確的 RTK（Rust Token Killer），而非其他同名套件。

#### 2.3 整合 Pi (pi.dev)

##### 步驟 1：安裝 RTK Pi 擴充套件

執行以下任一命令：

```bash
## 全域安裝（影響所有專案）
rtk init --global --agent pi

## 專案區域安裝（僅當前專案）
rtk init --agent pi

## 同時安裝 Pi 與 OMP（共用同一個檔案）
rtk init --global --agent pi --agent omp
```

##### 步驟 2：確認安裝位置

RTK 會自動安裝擴充套件到以下位置：

| 安裝範圍 | 安裝位置 |
|----------|----------|
| 全域 Pi | `~/.pi/agent/extensions/rtk.ts` |
| 全域 OMP | `~/.omp/agent/extensions/rtk.ts` |
| 專案 Pi | `.pi/extensions/rtk.ts` |
| 專案 OMP | `.omp/extensions/rtk.ts` |

**與 OMP 共用檔案**：當 Pi 與 OMP 的安裝路徑指向同一個檔案時，RTK 會在相鄰位置建立隱藏的 `.rtk-agents` 狀態檔來記錄所有權資訊。

##### 步驟 3：重新載入 Pi

在 Pi 會話中執行：

```bash
/reload
```

或使用斜線指令檢查狀態：

```bash
/rtk
/rtk-status
/rtk-stats
```

#### 2.4 整合 OpenCode

##### 步驟 1：安裝 RTK OpenCode 插件

執行以下命令：

```bash
## 全域安裝（影響所有專案）
rtk init --global --opencode

## 專案區域安裝（僅當前專案）
rtk init --agent opencode
```

##### 步驟 2：確認安裝位置

RTK 會自動安裝插件到以下位置：

| 安裝範圍 | 安裝位置 |
|----------|----------|
| 全域 | `~/.config/opencode/plugins/rtk.ts` |
| 專案 | 專案根目錄（依 OpenCode 設定） |

##### 步驟 3：版本相容性檢查

- **OpenCode 2.0+**: 支援 `execute.before` hook
- **OpenCode 1.x (>= 1.18.29)**: 支援 `tool.execute.before` hook
- **舊版 OpenCode**: `rtk init` 會偵測並顯示版本不足訊息

驗證版本：

```bash
opencode --version
```

##### 步驟 4：重新啟動 OpenCode

在 OpenCode 中重新啟動或重新載入插件。

### 3. 測試步驟

#### 3.1 基本功能測試

##### 測試 1：檢查 RTK 狀態

```bash
## 檢查 RTK 是否安裝
rtk --version

## 檢查節省統計
rtk gain
```

##### 測試 2：Pi 指令重寫測試

在 Pi 會話中執行：

```bash
## 測試 git status
git status

## 測試 cargo test（Rust 專案）
cargo test

## 測試 npm/yarn 指令
npm list
```

**預期結果**：
- 指令被自動重寫為 `rtk git status`、`rtk cargo test` 等
- 輸出被壓縮（僅顯示相關資訊）
- Token 消耗減少

##### 測試 3：OpenCode 指令重寫測試

在 OpenCode 會話中執行：

```bash
## 測試 git 指令
git status
git diff

## 測試測試指令
npm test
vitest
pytest
```

**預期結果**：
- 指令被自動重寫為 `rtk git status`、`rtk npm test` 等
- 輸出被壓縮過濾
- 插件正常載入無錯誤訊息

#### 3.2 驗證 Token 節省

##### 方式 A：使用 rtk gain

```bash
rtk gain
```

預期輸出範例：

```
Total commands : 10
Input tokens   : 50,000
Output tokens  : 5,000
Saved          : 45,000  (90.0%)
```

##### 方式 B：查看節省圖表

```bash
rtk gain --graph
```

##### 方式 C：查看歷史記錄

```bash
rtk gain --history
rtk gain --daily
```

### 4. 驗證步驟

#### 4.1 功能性驗證清單

| 驗證項目 | 預期結果 |
|----------|----------|
| RTK 可正常執行 | `rtk --version` 顯示版本資訊 |
| `rtk gain` 顯示儀表板 | 顯示 Token 節省統計 |
| Pi 指令自動重寫 | `git status` → `rtk git status` |
| OpenCode 指令自動重寫 | `git status` → `rtk git status` |
| 輸出壓縮正常 | 冗餘輸出被過濾，僅顯示關鍵資訊 |
| 失敗指令無阻塞 | RTK 未安裝時指令正常執行 |
| 無權限錯誤 | 無 permission denied 錯誤 |

#### 4.2 詳細驗證命令

##### Pi 驗證

```bash
## 檢查擴充套件狀態
/rtk-status

## 查看節省統計
/rtk-stats

## 測試節省功能
git status && echo "=== 輸出應被壓縮 ==="
```

##### OpenCode 驗證

```bash
## 檢查插件狀態
cat ~/.config/opencode/plugins/rtk.ts

## 測試節省功能
git status && echo "=== 輸出應被壓縮 ==="

## 查看插件日誌（如有問題）
cat ~/.local/share/opencode/log/opencode.log
```

#### 4.3 錯誤處理驗證

測試 RTK 的優雅降級（graceful degradation）：

```bash
## 測試 1：RTK 未安裝時的行為
## （暫時將 rtk 從 PATH 移除，執行 git status）
## 預期：原始指令正常執行，無錯誤

## 測試 2：無效指令
RTK_DISABLED=1 git status
## 預期：原始指令正常執行

## 測試 3：逾時測試（可選）
## 預期：指令正常執行，無阻塞
```

### 5. 故障排除

#### 5.1 常見問題

##### 問題 1：rtk gain 顯示 "command not found"

**原因**：安裝了錯誤的 RTK（如 Rust Type Kit）

**解決**：

```bash
## 檢查當前 RTK
rtk --version

## 如果錯誤，重新安裝正確的 RTK
cargo uninstall rtk
curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh

## 驗證
rtk gain
```

##### 問題 2：Pi 擴充套件未載入

**原因**：Pi 未重新載入或擴充套件路徑錯誤

**解決**：

```bash
## 檢查擴充套件位置
ls ~/.pi/agent/extensions/rtk.ts
ls .pi/extensions/rtk.ts

## 重新載入 Pi
/reload

## 檢查狀態
/rtk-status
```

##### 問題 3：OpenCode 插件未載入

**原因**：OpenCode 版本過舊或插件路徑錯誤

**解決**：

```bash
## 檢查 OpenCode 版本
opencode --version

## 檢查插件位置
ls ~/.config/opencode/plugins/rtk.ts

## 重新安裝插件
rtk init --global --opencode
```

##### 問題 4：指令未被重寫

**原因**：
- RTK 未安裝或未整合
- 指令已被 `RTK_DISABLED` 環境變數阻止
- 指令不支援過濾

**解決**：

```bash
## 檢查是否被禁用
echo $RTK_DISABLED

## 清除環境變數後測試
unset RTK_DISABLED
git status

## 檢查 RTK 是否支援該指令
rtk rewrite git status
```

#### 5.2 進階故障排除

##### 檢查 RTK 日誌

```bash
## 查看節省統計詳細資訊
rtk gain --all --format json

## 查看節省歷史
rtk gain --history

## 查看每日統計
rtk gain --daily
```

##### 檢查插件日誌（OpenCode）

```bash
## 查看 OpenCode 日誌
cat ~/.local/share/opencode/log/opencode.log

## 查看插件載入狀態
cat ~/.config/opencode/plugins/rtk.ts
```

### 6. 最佳實踐

#### 6.1 安裝建議

1. **優先使用 Homebrew/winget**：方便維護和更新
2. **全域安裝優先**：方便在多個專案間共享
3. **Pi 與 OMP 共用**：節省儲存空間和維護成本

#### 6.2 使用建議

1. **定期檢查節省**：使用 `rtk gain` 監控節省效果
2. **注意 RTK_DISABLED**：避免在需要原始輸出的指令前加該變數
3. **保持版本更新**：定期執行 `rtk update` 或重新安裝

#### 6.3 生產環境建議

1. **版本控制**：將 `rtk init` 命令加入 CI/CD 流程
2. **監控**：設定節省監控告警
3. **備份**：定期備份 `.pi/`、`.omp/`、`.config/opencode/` 目錄

### 7. 參考資料

#### 7.1 官方文件

- **RTK 官方網站**: https://www.rtk-ai.app/
- **RTK 官方文件**: https://www.rtk-ai.app/docs/
- **RTK GitHub**: https://github.com/rtk-ai/rtk
- **Pi 官方網站**: https://pi.dev/
- **OpenCode 官方網站**: https://opencode.ai/

#### 7.2 整合文件

- **Pi 整合**: https://www.rtk-ai.app/docs/getting-started/supported-agents/
- **OpenCode 整合**: https://www.rtk-ai.app/docs/getting-started/supported-agents/
- **RTK Pi 擴充套件**: https://github.com/rtk-ai/rtk/blob/master/hooks/pi/README.md
- **RTK OpenCode 插件**: https://github.com/rtk-ai/rtk/blob/master/hooks/opencode/README.md

#### 7.3 相關資源

- **RTK 節省原理**: https://www.rtk-ai.app/docs/resources/savings-explained/
- **RTK 支援的指令**: https://www.rtk-ai.app/docs/resources/what-rtk-covers/
- **RTK 版本比較**: https://www.rtk-ai.app/docs/resources/editions/
- **Pi 套件管理**: https://pi.dev/packages/
- **OpenCode 插件開發**: https://opencode.ai/docs/build/plugins

### 8. 參考網址

#### 8.1 RTK 官方文件

1. **RTK 安裝指南**
   - https://www.rtk-ai.app/docs/getting-started/installation/
   - https://github.com/rtk-ai/rtk/blob/master/INSTALL.md

2. **RTK 快速開始**
   - https://www.rtk-ai.app/docs/getting-started/quick-start/
   - https://github.com/rtk-ai/rtk/blob/master/docs/guide/getting-started/quick-start.md

3. **支援的代理**
   - https://www.rtk-ai.app/docs/getting-started/supported-agents/
   - https://github.com/rtk-ai/rtk/blob/master/docs/guide/getting-started/supported-agents.md

4. **RTK 配置**
   - https://www.rtk-ai.app/docs/getting-started/configuration/

5. **RTK 分析儀表板**
   - https://www.rtk-ai.app/docs/analytics/gain/

6. **RTK Pipeline**
   - https://www.rtk-ai.app/docs/pipelines/overview/

#### 8.2 RTK 代理整合文件

7. **Pi 整合詳細說明**
   - https://github.com/rtk-ai/rtk/blob/master/hooks/pi/README.md
   - https://pi.dev/packages/@izhimu/pi-rtk
   - https://pi.dev/packages/pi-rtk-rewrite

8. **OpenCode 整合詳細說明**
   - https://github.com/rtk-ai/rtk/blob/master/hooks/opencode/README.md
   - https://opencode.ai/v2/docs/build/plugins
   - https://www.jsdelivr.com/package/npm/opencode-rtk

9. **其他代理整合**
   - Claude Code: https://github.com/rtk-ai/rtk/blob/master/hooks/claude/README.md
   - Cursor: https://github.com/rtk-ai/rtk/blob/master/hooks/cursor/README.md
   - Copilot CLI: https://github.com/rtk-ai/rtk/blob/master/hooks/copilot/README.md
   - Trae: https://github.com/rtk-ai/rtk/blob/master/hooks/trae/README.md

#### 8.3 技術博客與教程

10. **技術教程（繁體中文）**
    - https://blog.csdn.net/heiye_007/article/details/162246345
    - https://docs.bswen.com/blog/2026-03-14-how-to-install-rtk-opencode/

11. **技術文章**
    - https://kamadiam.com/pi-coding-agent/
    - https://agentic-ai.readthedocs.io/en/latest/AgentHarness/pi-dev/

12. **社區資源**
    - RTK GitHub Issues: https://github.com/rtk-ai/rtk/issues
    - RTK GitHub PRs: https://github.com/rtk-ai/rtk/pulls
    - RTK Discord: https://discord.gg/RySmvNF5kF

#### 8.4 相關項目

13. **Pi 套件生態**
    - @izhimu/pi-rtk: https://pi.dev/packages/@izhimu/pi-rtk
    - pi-rtk-rewrite: https://pi.dev/packages/pi-rtk-rewrite
    - pi-rtk-optimizer: https://github.com/MasuRii/pi-rtk-optimizer

14. **OpenCode 插件**
    - opencode-rtk: https://www.jsdelivr.com/package/npm/opencode-rtk

### 附錄：整合架構圖

#### 3.1 Pi 整合架構

```mermaid
graph TD
    subgraph Pi_Agent
        Pi[Pi Agent]
        Bash_Tool[Pi Bash Tool]
        Extension[RTK Extension]
    end
    
    subgraph RTK_Core
        Rewrite[rtk rewrite]
        Filter[Output Filter]
        Compress[Token Compression]
    end
    
    Pi --> Bash_Tool
    Bash_Tool -->|tool_call event| Extension
    Extension -->|rewrite command| Rewrite
    Rewrite -->|filtered output| Filter
    Filter -->|compressed output| Compress
    Compress -->|context to LLM| Pi
    
    style Pi fill:#e1f5ff
    style RTK_Core fill:#f0f0f0
```

#### 3.2 OpenCode 整合架構

```mermaid
graph TD
    subgraph OpenCode_Agent
        OpenCode[OpenCode Agent]
        Shell_Tool[OpenCode Shell Tool]
        Plugin[RTK Plugin]
    end
    
    subgraph RTK_Core
        Rewrite[rtk rewrite]
        Filter[Output Filter]
        Compress[Token Compression]
    end
    
    OpenCode --> Shell_Tool
    Shell_Tool -->|execute.before event| Plugin
    Plugin -->|rewrite command| Rewrite
    Rewrite -->|filtered output| Filter
    Filter -->|compressed output| Compress
    Compress -->|context to LLM| OpenCode
    
    style OpenCode fill:#e1f5ff
    style RTK_Core fill:#f0f0f0
```

#### 3.3 指令重寫流程

```mermaid
sequenceDiagram
    participant Agent as AI Agent
    participant Hook as RTK Hook
    participant RTK as RTK Core
    participant Shell as Shell
    participant LLM as LLM Model
    
    Agent->>Hook: 執行 git status
    Hook->>RTK: 呼叫 rtk rewrite "git status"
    RTK->>RTK: 檢查過濾規則
    RTK-->>Hook: 返回 rtk git status
    Hook->>Shell: 執行 rtk git status
    Shell->>RTK: 輸出壓縮後的結果
    RTK->>Hook: 返回壓縮輸出
    Hook-->>Agent: 返回 3-line summary
    Agent->>LLM: 傳遞壓縮上下文
    LLM-->>Agent: 返回回應
    
    Note right of Agent: Token 節省 60-90%
```

*本報告最後更新：2026-12-25*
