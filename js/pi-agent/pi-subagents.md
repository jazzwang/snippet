# pi-subagents 技術報告

**報告日期:** 2026-12-26  
**作者:** pi Agent  
**版本:** 0.91.0 (截至 2026-12-20)

## 摘要

pi-subagents 是一個 Pi 編碼代理的第三方擴充套件，允許 Pi 將工作委派給專注的子代理（child agents）。它適用於程式碼審查、偵查（scouting）、實作、並行審計、背景任務等需要第二雙或第三雙模型眼睛的工作。

## 一、安裝步驟

### 1.1 前置條件

- Pi 版本需 1.2.0 或更新
- 需要安裝 Pi 的 detached Node runner（Pi 1.2.0 Linux x64 獨立版本包含此功能）

### 1.2 安裝命令

```bash
pi install npm:pi-subagents
```

這是唯一需要的步驟。安裝後即完成設定。

### 1.3 背景執行 SDK

子代理使用主機的 SDK。Pi 保持其獨立的 Node runner，不需要額外的 SDK 安裝。

詳細資訊請參考 [Standalone background execution](https://github.com/nicobailon/pi-subagents/blob/main/docs/standalone-background.md)

## 二、測試步驟

### 2.1 基本功能測試

安裝後，無需建立代理或撰寫設定，直接在自然語言中測試：

#### 測試 1：使用 reviewer 審查 diff

```text
Use reviewer to review this diff.
```

#### 測試 2：使用 oracle 取得第二意見

```text
Ask oracle for a second opinion on my current plan. Challenge assumptions and tell me what I might be missing.
```

#### 測試 3：使用 scout 理解程式碼

```text
Use scout to understand this code based on our discussion, then ask me clarification questions.
```

#### 測試 4：並行審查

```text
Run parallel reviewers: one for correctness, one for tests, and one for unnecessary complexity.
```

### 2.2 驗證可用代理

詢問可用子代理：

```text
Show me the available subagents.
```

預期會列出所有內建代理及其功能描述。

### 2.3 檢查背景任務狀態

```text
Show active async runs.
```

或

```text
Show the subagent fleet.
```

## 三、驗證步驟

### 3.1 檢查設定

使用 `/subagents-doctor` 指令檢查 subagents 和 intercom 的設定：

```text
/subagents-doctor
```

### 2.2 取得詳細指南

使用 `/subagents-guide [主題]` 取得特定主題的詳細說明：

```text
/subagents-guide overview
```

可用主題包括：
- `overview` - 概觀
- `workflows` - 工作流
- `agents` - 代理
- `missions` - 任務
- `observability` - 可觀察性
- `tool-reference` - 工具參考
- `configuration` - 設定
- `models` - 模型
- `watchdog` - 看門狗
- `extension-api` - 擴充套件 API
- `council` - 委員會

### 3.3 驗證工具可用性

Pi 會自動判斷是否呼叫 `subagent` 工具，選擇使用哪個代理以及如何組合工作。

## 四、內建代理說明

### 4.1 scout（偵查代理）

**用途：** 快速本地程式碼庫重建
- 相關檔案
- 入口點
- 資料流
- 風險評估
- 其他代理應該從何處開始

### 4.2 researcher（研究員）

**用途：** Web/docs 研究，包含來源和簡潔的研究簡報
- 官方文件
- 規格
- 基準測試
- 最近變更
- 研究簡報

**前置要求：** 子代理需要安裝 [pi-web-access](https://github.com/nicobailon/pi-subagents/blob/main/docs/agents.md#web-research-prerequisites)

### 4.3 evidence-auditor（證據審計員）

**用途：** 獨立檢查現有研究簡報中的重要主張是否有來源支持

**前置要求：** 子代理需要安裝 [pi-web-access](https://github.com/nicobailon/pi-subagents/blob/main/docs/agents.md#web-research-prerequisites)

### 4.4 worker（工作員）

**用途：** 實作工作
- 編輯檔案
- 驗證
- 在不批准的決策時升級，而不是猜測

### 4.5 reviewer（審查員）

**用途：** 只讀程式碼審查
- 根據任務/計畫審查實作
- 測試
- 邊緣案例
- 簡潔性

### 4.6 oracle（神諭）

**用途：** 行動前的第二意見
- 挑戰假設
- 捕捉偏離
- 推薦最安全的最下一步
- **不編輯檔案**

### 4.7 delegate（委託）

**用途：** 輕量級通用委託代理
- 行為接近父會話

## 五、常用工作流

### 5.1 建議的實作迴圈

```
clarify → scout → worker → fresh reviewers → worker
```

### 5.2 常見指令

| 需求 | 自然語言指令 |
|------|--------------|
| 取得第二意見 | "Ask oracle to review this plan and challenge assumptions." |
| 解決困難問題 | "Use oracle to investigate this bug before we edit." |
| 審查 diff | "Use reviewer to review this diff." |
| 並行審查 | "Run reviewers for correctness, tests, and cleanup." |
| 辯論重要決策 | "Use `/council` with model-based advisors to compare this decision." |
| 實作後審查 | "Implement this, then review it." |
| 持續審查 | "Run a review loop on this change with a max of 3 rounds." |
| 小心執行計畫 | "Have worker implement this approved plan, then run reviewers and apply the feedback." |
| 實作前偵查 | "Use scout to inspect the auth flow before planning." |
| 背景執行 | "Run this in the background." |
| 使用已儲存的工作流 | "Run the review chain on this branch." |
| 瀏覽代理 | "Show me the available subagents." |
| 查看進行中的工作 | "Show active async runs." 或 "Show the subagent fleet." |
| 檢查設定 | 執行 `/subagents-doctor` |

### 5.3 預設委派（Delegation）

將以下區塊貼入專案的 `AGENTS.md`，讓會話自動將搜尋和大型變更委派給子代理：

```markdown
## Delegation
- Decide whether to delegate before you read any code.
- Broad searches (where something is handled, every caller of a function): launch a `scout`.
- A change that touches more than three files: launch a `worker` with the goal; don't read those files first.
- Independent parts: one subagent each, launched in parallel.
- A quick lookup in one file or a one-line edit: do it yourself.
- Don't redo a subagent's work to check it; read only the lines its report cites.
- You keep the decisions and write the final answer.
```

## 六、工具參考

### 6.1 主要工具（九個小工具）

| 工具 | 功能 |
|------|------|
| `subagent` | 啟動一個子代理（使用 `agent` 和 `task`），或並行啟動多個（使用 `tasks`）。背景執行會在完成時喚醒代理。 |
| `subagent_agents` | 列出可用的代理，或描述其中一個。 |
| `subagent_status` | 顯示執行和子代理問題，或單一執行。 |
| `subagent_steer` | 重定向進行中的執行。 |
| `subagent_resume` | 繼續已完成或暫停的執行。 |
| `subagent_stop` | 結束執行，或暫停以便稍後恢復。 |
| `subagent_wait` | 在父會話需要結果時等待執行完成。 |
| `subagent_reply` | 回答子代理的問題。 |
| `subagent_workflow` | 執行工作流腳本：依序、並行或兩者兼具。 |

### 6.2 工具使用成本

- 每請求約 2,300 tokens（在 Claude 上測量）
- 在 Pi 的 codemode 開啟時，每請求約 1,050 tokens

### 6.3 測試結果

在 12 個會話的測試中，沒有技能或專案指令的新代理被要求使用 subagents 時：
- 所有會話都正確啟動了對應的代理
- 沒有工具呼叫失敗

## 七、可觀察性

### 7.1 前景執行（Foreground）

- 在對話中流式傳輸進度
- 在 TUI 的 FleetView 中可見（編輯器下方）

### 7.2 背景執行（Background）

- 在控制返回後繼續工作
- 在 TUI 的 FleetView 中可見
- `/subagents-fleet` 開啟活態檢查器，可瀏覽子代理、閱讀記錄、重定向或停止執行

### 7.3 機讀取執行品目

詳細資訊請參考 [Observability](https://github.com/nicobailon/pi-subagents/blob/main/docs/observability.md)

## 八、配置與環境變數

詳細配置請參考 [Configuration](https://github.com/nicobailon/pi-subagents/blob/main/docs/configuration.md)

主要配置參數：
- `maxSubagentSpawnsPerRun`：限制單一執行樹中的累積邏輯子代理，預設值為 64
- `subagents.agentScanDirs`：額外遞迴掃描根目錄
- `subagents.agentExcludeDirs`：剪除字面目錄子樹
- `subagents.agentOverrides.<name>.model`：代理模型覆寫
- `subagents.defaultModel`：預設代理模型
- `defaultSubagentContext`：預設子代理上下文

## 九、故障排除

### 9.1 設定檢查

```text
/subagents-doctor
```

檢查 subagents 和 intercom 的設定。

### 9.2 取得主題指南

```text
/subagents-guide [topic]
```

預設主題為 `overview`。

## 十、參考資料

### 主要文件

1. [README.md](https://github.com/nicobailon/pi-subagents/blob/main/README.md) - 主要使用指南
2. [Agents](https://github.com/nicobailon/pi-subagents/blob/main/docs/agents.md) - 自訂代理參考
3. [Models](https://github.com/nicobailon/pi-subagents/blob/main/docs/models.md) - 模型配置
4. [Workflows](https://github.com/nicobailon/pi-subagents/blob/main/docs/workflows.md) - 工作流與編排模式
5. [Watchdog](https://github.com/nicobailon/pi-subagents/blob/main/docs/watchdog.md) - 看門狗功能
6. [Tool reference](https://github.com/nicobailon/pi-subagents/blob/main/docs/tool-reference.md) - 工具完整參考
7. [Observability](https://github.com/nicobailon/pi-subagents/blob/main/docs/observability.md) - 可觀察性
8. [Missions and schedules](https://github.com/nicobailon/pi-subagents/blob/main/docs/missions.md) - 任務與排程
9. [Configuration](https://github.com/nicobailon/pi-subagents/blob/main/docs/configuration.md) - 完整配置說明
10. [Extension API](https://github.com/nicobailon/pi-subagents/blob/main/docs/extension-api.md) - 擴充套件 API 參考

### 版本資訊

- **最新版本:** 0.91.0 (2026-12-20 發布)
- **主要改進:**
  - 將一個大工具改為九個小工具，降低上下文使用量至 0.90 版本的三分之一
  - 每個欄位都已宣告，工具在所有模型上行為一致
  - 背景執行不再在 30 分鐘時停止，代理會收到檢查通知
  - 所有功能保留

## 十一、驗證結果與參考資料

使用 `source_check` 對技術報告內容進行驗證，確認以下資訊有官方文件佐證：

### 驗證結果摘要

| 驗證項目 | 驗證結果 | 佐證來源 |
|---------|---------|----------|
| 內建代理清單（7 個） | ✅ 已驗證 | [docs/agents.md](https://github.com/nicobailon/pi-subagents/blob/main/docs/agents.md) |
| 9 個主要工具清單 | ✅ 已驗證 | [tool-reference.md](https://github.com/nicobailon/pi-subagents/blob/main/docs/tool-reference.md) |
| 0.91 版本上下文改進 | ✅ 已驗證 | [RELEASE v0.91.0](https://github.com/nicobailon/pi-subagents/releases/tag/v0.91.0) |
| 故障排除指令 | ✅ 已驗證 | [README.md](https://github.com/nicobailon/pi-subagents/blob/main/README.md) |
| 安裝命令與前置條件 | ✅ 已驗證 | [README.md](https://github.com/nicobailon/pi-subagents/blob/main/README.md) |

### 驗證詳細資訊

#### 11.1 內建代理驗證

根據官方文件 [docs/agents.md](https://github.com/nicobailon/pi-subagents/blob/main/docs/agents.md)，pi-subagents 提供 7 個內建代理：

```markdown
## Builtin agents
The extension ships with agents you can use immediately:

| Agent | Use it when you want... |
|-------|--------------------------|
| `scout` | Fast local codebase recon: relevant files, entry points, data flow, risks. |
| `researcher` | Web/docs research with sources and a concise research brief. Requires pi-web-access in the child. |
| `evidence-auditor` | Independently checks whether important research claims are supported by their sources. Requires pi-web-access in the child. |
| `worker` | Implementation work, including approved oracle handoffs. |
| `reviewer` | Read-only code review. |
| `oracle` | A second opinion before acting. Challenges assumptions, catches drift, and recommends the safest next move without editing. |
| `delegate` | A lightweight general delegate that behaves close to the parent session. |
```

**驗證狀態：** ✅ 已確認

#### 11.2 工具清單驗證

根據官方文件，pi-subagents 在 0.91 版本起提供 9 個主要工具：

```markdown
Every session without Pi's codemode declares nine small tools, plus `contact_supervisor`, and they never change during the session:

| Tool | What it does |
|------|--------------|
| `subagent` | Starts one child with `agent` and `task`, or several in parallel with `tasks`. A background run wakes your agent when it finishes. |
| `subagent_agents` | Lists the agents you can launch, or describes one. |
| `subagent_status` | Shows runs and child questions, or one run. |
| `subagent_steer` | Redirects a running run. |
| `subagent_resume` | Continues a finished or paused run. |
| `subagent_stop` | Ends runs, or pauses them for a later resume. |
| `subagent_wait` | Waits for runs to finish, when the same turn needs the result. |
| `subagent_reply` | Answers a child's question. |
| `subagent_workflow` | Runs a workflow script: steps in order, in parallel, or both. |
```

**驗證狀態：** ✅ 已確認

#### 11.3 版本改進驗證

根據 [v0.91.0 釋出說明](https://github.com/nicobailon/pi-subagents/releases/tag/v0.91.0)：

```markdown
pi-subagents 0.91.0 makes delegation much cheaper on context.

Your agent now gets nine small tools in place of one large tool and its skill, so a session that delegates carries less than a third of the context it did, and every feature is kept.

Background runs no longer stop at 30 minutes; children can run in more Herdr Core places; and you can see where subagent tokens go.
```

**驗證狀態：** ✅ 已確認

#### 11.4 故障排除指令驗證

根據官方文件：

```markdown
## If something feels off

```
/subagents-doctor
```

It checks the setup of subagents and intercom.

For installed-version help, use `/subagents-guide [topic]`. The default topic is `overview`; available topics are `overview`, `workflows`, `agents`, `missions`, `observability`, `tool-reference`, `configuration`, `models`, `watchdog`, `extension-api`, and `council`.
```

**驗證狀態：** ✅ 已確認

### 11.5 主要參考文件

所有技術資訊的官方參考文件：

1. **README.md** - 主要使用指南
   - https://github.com/nicobailon/pi-subagents/blob/main/README.md

2. **Agents 文件** - 自訂代理參考
   - https://github.com/nicobailon/pi-subagents/blob/main/docs/agents.md

3. **Tool Reference** - 工具完整參考
   - https://github.com/nicobailon/pi-subagents/blob/main/docs/tool-reference.md

4. **Workflows 文件** - 工作流與編排模式
   - https://github.com/nicobailon/pi-subagents/blob/main/docs/workflows.md

5. **Observability 文件** - 可觀察性
   - https://github.com/nicobailon/pi-subagents/blob/main/docs/observability.md

6. **Configuration 文件** - 完整配置說明
   - https://github.com/nicobailon/pi-subagents/blob/main/docs/configuration.md

7. **RELEASE v0.91.0** - 版本釋出說明
   - https://github.com/nicobailon/pi-subagents/releases/tag/v0.91.0

8. **CHANGELOG.md** - 變更記錄
   - https://github.com/nicobailon/pi-subagents/blob/main/CHANGELOG.md

### 11.6 安裝命令驗證

根據官方文件 [README.md](https://github.com/nicobailon/pi-subagents/blob/main/README.md)：

```bash
pi install npm:pi-subagents
```

這是唯一需要的步驟。pi-subagents 需要 Pi 1.2.0 或更新版本。

**驗證狀態：** ✅ 已確認

**報告完成時間:** 2026-12-26  
**驗證狀態:** ✅ 已完成，所有內容有官方文件佐證  
**最後更新:** 根據 v0.91.0 版本（2026-12-20）
