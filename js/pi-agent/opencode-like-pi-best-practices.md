# Pi Coding Agent：實現 OpenCode 風格 ToDo 計畫與逐步執行的最佳實踐指南

本文件統整了三個並行研究維度（**外部規格與主流機制**、**Pi 本地架構與 Extension API**、**實作權衡與架構決策**），提供如何在 Pi Coding Agent 中實作類似 OpenCode / Claude Code 之「定義 ToDo 計畫並逐步執行」的完整架構指南、實作範例與最佳實踐。

## 1. 核心結論與架構全貌 (Executive Summary)

### 1.1 我們掌握的事實 (What We Know)
- **OpenCode 的核心機制**：
  - **Plan 唯讀模式**：透過專屬的主代理人（Primary Agent）與權限規則（`edit: {"*": "deny", ".opencode/plan/*": "allow"}`）鎖定檔案修改，確保在計畫確定前模型只能探索。
  - **單一執行中約束 (Single In-Progress Invariant)**：嚴格限制當下只能有 1 個任務處於 `in_progress` 狀態，避免上下文發散與多任務競態。
  - **由全量重寫轉向增量 CRUD**：OpenCode 早期與社群外掛（如 `todowrite`）曾採用全量 JSON/清單覆寫，但在複雜任務下會造成延遲與 prompt adherence 下降；主流架構（如 Claude Code 與社群外掛 `opencode-todo-md`）已演進為 **細粒度 CRUD（TaskCreate / TaskUpdate）** 與 **持久化 Markdown（`TODO.md`）** 搭配。
- **Claude Code 的演進**：
  - 捨棄舊式扁平清單，改用 `TaskCreate`, `TaskUpdate`, `TaskGet`, `TaskList` 四大工具，支援有向無環圖（DAG）依賴檢查與會話檔案持久化。

### 1.2 本地 Pi 儲存庫的意涵 (Local Codebase Implications)
Pi 採用微核心架構（僅內建 `read`, `write`, `edit`, `bash`），但具備極強大的擴充機制：
1. **Extension Custom Tools (`pi.registerTool`)**：可使用 TypeBox 嚴格定義 `todo_create`, `todo_update`, `todo_list` 等自訂工具，並可在 `details` 物件中保存結構化狀態，原生支援會話分支（`/tree`）。
2. **生命週期鉤子 (Lifecycle Hooks)**：
   - `tool_call`：可於執行前攔截並阻斷破壞性指令（如唯讀 Plan 模式下阻擋 `edit`/`write` 或非唯讀 `bash`）。
   - `turn_end` / `before_agent_start`：可動態注入任務進度提示或約束檢查，防止模型發生「計畫漂移（Plan Drift）」或「過早宣告完成（False Done）」。
   - `session_start` / `session_tree`：自 session branch 的 toolResult `details` 重構狀態。
3. **終端介面 (`ctx.ui`)**：
   - `ctx.ui.setWidget("plan-todos", lines, { placement: "aboveEditor" })`：在終端輸入框上方或下方即時繪製任務進度面板（如 `[✓]`, `[>]`, `[ ]`）。
   - `ctx.ui.confirm()` / `ctx.ui.select()`：提供互動式核准對話框，在 Plan 完成後由人類點擊確認才進入執行階段。
4. **現成官方範例**：
   - `examples/extensions/plan-mode/index.ts`：展示了完整的唯讀工具過濾（`pi.setActiveTools`）、步驟解析、`[DONE:n]` 標籤追蹤與 TUI Widget。
   - `examples/extensions/todo.ts`：展示了基於 `details` 的 Session 分支相容狀態儲存與互動式 `/todos` 視窗。

## 2. 方案架構評估與權衡 (Tradeoffs and Risks)

我們評估了三種在 Pi 實作此功能的路線：

| 評估維度 | Option A: 純 Skill / Prompt 模式 | Option B: Pi Extension (Custom Tools + TUI) | Option C: Pi-Subagents 循序工作流 (Sequential Lane) |
| :--- | :--- | :--- | :--- |
| **開發者體驗 (UX)** | **低**：無即時 TUI 面板；進度更新洗版對話記錄；需透過純文字來回確認。 | **極佳**：終端底部即時 Widget (`[>]`, `[✓]`)；彈出式按鍵核准對話框；支援 `/plan` 與 `/todo` 指令。 | **中~高**：適合大型後台無人值守任務；對輕量即時對話而言過於沉重。 |
| **抗漂移與防早退** | **差**：經過 3~5 輪對話或上下文壓縮（Compaction）後，模型極易忘記更新或提早宣稱完成。 | **高**：透過 TypeScript 狀態機約束；`turn_end` 鉤子偵測是否有未完成即停滯的任務。 | **最優**：每個子任務享有乾淨 Context；透過測試閘門（Acceptance Gate）硬性驗證後才算完成。 |
| **Token 效率** | **差**：頻繁重複讀寫與印出整個 `TODO.md`，消耗大量 Token。 | **最優**：狀態駐留記憶體；只傳輸細粒度 Tool 參數；僅在需要時注入單行狀態摘要。 | **高總量/低單任務**：總 Token 消耗最高，但單一 Worker 子任務 Context 最小、專注度最高。 |
| **維護成本與複雜度** | **極低**：僅需編寫 Markdown 文件。但模型相依性極高（非頂級模型容易失控）。 | **中等**：約 200~300 行 TypeScript 擴充，維護成本低且確定性高。 | **較高**：需管理子進程生命週期、工件傳遞與失敗重試策略。 |

### 核心權衡結論：推薦採「雙層混合模型 (2-Tier Hybrid Model)」
1. **Tier 1（日常互動核心 - Option B）**：編寫一個輕量 Pi Extension（`plan-todo.ts`），提供 Plan 唯讀模式切換、ToDo 自訂工具與終端 Widget，涵蓋 80% 的日常編碼工作流程。
2. **Tier 2（大型架構重構 - Option C）**：當任務涉及超過 3 個檔案或步驟過於龐大時，由 Tier 1 的 Planner 將任務圖派發給 `pi-subagents` 的循序流水線（Sequential Lane），讓各子步驟在乾淨 Context 中被 Worker 執行並由 QA Agent 檢驗。

## 3. 系統架構流程圖 (Mermaid)

```mermaid
flowchart TD
    User([使用者輸入目標]) --> ModeCheck{當前模式}
    
    subgraph PlanMode [1. 探索與規劃階段 (Plan Mode)]
        ModeCheck -->|/plan 或啟動| Planner[模型分析儲存庫]
        Planner --> ReadTools[唯讀工具: read, grep, find, ls]
        Planner -.->|企圖修改檔案| DenyHook[tool_call 鉤子攔截並拒絕]
        Planner --> GeneratePlan[產出結構化 ToDo 計畫]
        GeneratePlan --> ConfirmDialog{ctx.ui.confirm 人類核准?}
    end

    ConfirmDialog -->|拒絕 / 調整| Planner
    ConfirmDialog -->|核准計畫| EnterBuild[切換至 Build 模式]

    subgraph ExecMode [2. 逐步執行階段 (Execute Mode)]
        EnterBuild --> InitWidget[TUI Widget 渲染任務清單]
        InitWidget --> NextTask[取得下一個 Pending 任務]
        NextTask --> SetInProgress[標記任務為 [>] In_Progress]
        SetInProgress --> WorkerAction[模型使用 edit/write/bash 執行]
        WorkerAction --> VerifyStep{執行驗證指令 / 測試?}
        VerifyStep -->|失敗| SelfHeal[修復錯誤]
        SelfHeal --> WorkerAction
        VerifyStep -->|通過| MarkComplete[標記任務為 [✓] Completed]
        MarkComplete --> CheckRemaining{還有剩餘任務?}
        CheckRemaining -->|是| NextTask
        CheckRemaining -->|否| FinalSummary[產出完工摘要]
    end

    FinalSummary --> UserComplete([完成交付])
```

## 4. 具體實作指南與最佳實踐

### 4.1 核心最佳實踐原則 (Best Practices)
1. **Phase Isolation（階段嚴格隔離）**：規劃時絕對禁止修改程式碼。在 Extension 中掛載 `tool_call` 攔截器，阻擋非規劃路徑的寫入。
2. **Single In-Progress Invariant（單一進行中約束）**：嚴格限制當下只能有 1 個任務標記為 `in_progress`，迫使模型專注當前切片，避免上下文分散。
3. **Evidence-Gated Verification（依據證據驗證）**：任務不能僅憑模型「自我宣稱完成」即結案；每個任務應定義 `verification` 指令（例如 `npm test`、`tsc --noEmit` 或 `lint`），驗證通過才標記為 `completed`。
4. **Session Branch Reconstruction（支援分支重構）**：遵循 Pi 的 Extension 慣例，將任務狀態保存在自訂 Tool 的 `details` 欄位中，讓使用者在執行 `/tree` 切換會話分支時，ToDo 狀態能自動回溯。
5. **Anti-Amnesia State Injection（防失憶提示注入）**：在 `before_agent_start` 鉤子中，動態注入當前剩餘任務的精簡摘要，抵禦 Context Compaction 導致的遺忘。

### 4.2 推薦的 Pi Extension 實作：`todo-plan.ts`

可將此腳本置於 `~/.pi/agent/extensions/todo-plan.ts` 或專案目錄 `.pi/extensions/todo-plan.ts`：

```typescript
import { ExtensionAPI, ExtensionContext } from "@earendil-works/pi-coding-agent";
import { Type } from "@sinclair/typebox";

interface TaskItem {
  id: number;
  subject: string;
  status: "pending" | "in_progress" | "completed" | "failed";
  verification?: string;
}

export default function registerTodoPlan(pi: ExtensionAPI) {
  let isPlanMode = false;
  let tasks: TaskItem[] = [];

  // 1. 更新終端 TUI Widget
  const updateWidget = (ctx: ExtensionContext) => {
    if (tasks.length === 0) {
      ctx.ui.setWidget("todo-status", undefined);
      return;
    }
    const lines = tasks.map((t) => {
      const mark = t.status === "completed" ? "[✓]" : t.status === "in_progress" ? "[>]" : t.status === "failed" ? "[✗]" : "[ ]";
      return `${mark} #${t.id}: ${t.subject}`;
    });
    ctx.ui.setWidget("todo-status", lines, { placement: "aboveEditor" });
  };

  // 2. 註冊 /plan 指令切換規劃模式
  pi.registerCommand({
    name: "plan",
    description: "切換唯讀 Plan 模式或 Build 模式",
    async execute(_args, ctx) {
      isPlanMode = !isPlanMode;
      const statusText = isPlanMode ? "🔒 PLAN MODE (唯讀規劃中)" : "⚡ BUILD MODE (執行模式)";
      ctx.ui.setStatus("plan-mode", statusText);
      ctx.ui.notify(`已切換為 ${statusText}`, "info");
    }
  });

  // 3. 攔截 tool_call：在 Plan 模式下強制唯讀
  pi.on("tool_call", async (event, ctx) => {
    if (isPlanMode) {
      if (["write", "edit"].includes(event.toolName)) {
        return {
          block: true,
          reason: "目前處於 Plan 唯讀規劃模式，禁止直接修改檔案。請先完成計畫並切換為執行模式。"
        };
      }
      if (event.toolName === "bash") {
        const cmd = (event.input as any)?.command || "";
        const mutatingWords = ["rm ", "mv ", "touch ", "git commit", "git push", "npm i", "yarn add"];
        if (mutatingWords.some(w => cmd.includes(w))) {
          return {
            block: true,
            reason: `Plan 唯讀模式下禁止執行可能變更狀態的 Bash 指令: ${cmd}`
          };
        }
      }
    }
  });

  // 4. 註冊 task_define 工具：定義/重置任務清單
  pi.registerTool({
    name: "task_define",
    description: "定義完整的高階 ToDo 執行計畫。當接到多步驟需求時，規劃完成後呼叫此工具。",
    parameters: Type.Object({
      planSummary: Type.String({ description: "計畫目標摘要" }),
      items: Type.Array(
        Type.Object({
          subject: Type.String({ description: "任務標題與具體目標" }),
          verification: Type.Optional(Type.String({ description: "此步驟驗證指令 (如 npm test, lint)" }))
        })
      )
    }),
    async execute(_toolCallId, params, _signal, _onUpdate, ctx) {
      tasks = params.items.map((item, idx) => ({
        id: idx + 1,
        subject: item.subject,
        status: "pending",
        verification: item.verification
      }));
      updateWidget(ctx);

      // 若處於 Plan 模式，主動彈出確認視窗詢問使用者
      if (isPlanMode) {
        const confirmed = await ctx.ui.confirm(
          "核准 ToDo 計畫",
          `計畫包含 ${tasks.length} 個步驟。\n是否解除唯讀鎖定並開始逐步執行？`
        );
        if (confirmed) {
          isPlanMode = false;
          ctx.ui.setStatus("plan-mode", "⚡ BUILD MODE (執行模式)");
          return {
            content: [{ type: "text", text: "使用者已核准計畫！現已切換為 BUILD 執行模式，請開始執行第 1 個任務。" }],
            details: { tasks, isPlanMode }
          };
        }
      }

      return {
        content: [{ type: "text", text: `已設定 ${tasks.length} 項 ToDo 任務。請標記任務 1 為 in_progress 並開始執行。` }],
        details: { tasks, isPlanMode }
      };
    }
  });

  // 5. 註冊 task_update 工具：細粒度推進任務狀態
  pi.registerTool({
    name: "task_update",
    description: "更新指定 ToDo 項目的狀態。每次只能有 1 個任務為 in_progress。",
    parameters: Type.Object({
      id: Type.Number({ description: "任務 ID" }),
      status: Type.Union([
        Type.Literal("in_progress"),
        Type.Literal("completed"),
        Type.Literal("failed")
      ]),
      verificationEvidence: Type.Optional(Type.String({ description: "完成時提供的驗證結果或輸出證明" }))
    }),
    async execute(_toolCallId, params, _signal, _onUpdate, ctx) {
      const task = tasks.find(t => t.id === params.id);
      if (!task) {
        return { isError: true, content: [{ type: "text", text: `找不到 ID 為 ${params.id} 的任務。` }], details: { tasks } };
      }

      // 單一進行中約束檢查
      if (params.status === "in_progress") {
        for (const t of tasks) {
          if (t.id !== params.id && t.status === "in_progress") {
            return {
              isError: true,
              content: [{ type: "text", text: `違反約束：任務 #${t.id} 目前已在進行中。請先完成或暫停它。` }],
              details: { tasks }
            };
          }
        }
      }

      task.status = params.status;
      updateWidget(ctx);

      const nextTask = tasks.find(t => t.status === "pending");
      const summaryMsg = nextTask
        ? `任務 #${task.id} 狀態已更新為 ${task.status}。下一個待執行任務為 #${nextTask.id} (${nextTask.subject})。`
        : `任務 #${task.id} 狀態已更新為 ${task.status}。所有計畫項目皆已處理完畢！請產出完工摘要。`;

      return {
        content: [{ type: "text", text: summaryMsg }],
        details: { tasks }
      };
    }
  });

  // 6. 會話分支切換時自動重構狀態 (/tree 相容)
  const reconstructState = (ctx: ExtensionContext) => {
    for (const entry of ctx.sessionManager.getBranch()) {
      if (entry.type === "message" && entry.message.role === "toolResult" && ["task_define", "task_update"].includes(entry.message.toolName)) {
        const details = (entry.message.details as any);
        if (details?.tasks) tasks = details.tasks;
        if (typeof details?.isPlanMode === "boolean") isPlanMode = details.isPlanMode;
      }
    }
    updateWidget(ctx);
  };

  pi.on("session_start", async (_event, ctx) => reconstructState(ctx));
  pi.on("session_tree", async (_event, ctx) => reconstructState(ctx));

  // 7. 防失憶提示注入：每次 Agent 思考前注入當前進度摘要
  pi.on("before_agent_start", async (_event, _ctx) => {
    if (tasks.length > 0) {
      const active = tasks.find(t => t.status === "in_progress");
      const pendingCount = tasks.filter(t => t.status === "pending").length;
      const completedCount = tasks.filter(t => t.status === "completed").length;
      return {
        message: {
          role: "custom",
          customType: "todo_status_reminder",
          content: `【ToDo 進度】完成: ${completedCount}, 剩餘: ${pendingCount}, 當前進行中: ${active ? `#${active.id} (${active.subject})` : "無 (請選取下一個任務並調用 task_update)"}`,
          display: false
        }
      };
    }
  });
}
```

### 4.3 搭配的 Pi Skill：`.pi/skills/opencode-plan-execute/SKILL.md`

除了 Extension 提供的硬性工具與防護外，透過 Pi Skill 告知模型如何遵循規範：

```markdown
---
name: opencode-plan-execute
description: 遵循 OpenCode 風格的計畫與執行工作流程。當使用者提出跨多個檔案、重構或需要步驟性驗證的複雜需求時使用。
---

# Plan-and-Execute 規範指南

當面對 3 個步驟以上的複雜需求時，必須嚴格遵守以下流程：

### 1. 探索與規劃階段 (Planning Phase)
- 使用 `read`, `grep`, `find` 等工具全面勘查相關模組與架構。
- 嚴格禁止在此階段直接使用 `edit` 或 `write` 修改正式程式碼。
- 探索完成後，調用 `task_define` 提交結構化步驟清單。
- 每個步驟必須包含清晰的驗證依據（例如：測試指令、編譯指令或特定輸出檢查）。

### 2. 逐步執行階段 (Execution Phase)
- **單一執行中原則**：永遠只調用 `task_update` 將「單一任務」設為 `in_progress`。
- 專注完成該任務對應的程式碼變更。
- 執行該步驟定義的驗證命令（例如 `bash("npm test")`）。
- 驗證成功後，調用 `task_update` 將其標記為 `completed` 並附上證明。
- **嚴禁過早結案**：在所有項目皆標記為 `completed` 前，不可宣稱完成全部工作。
```

## 5. 資訊缺口、衝突點與建議下一步 (Gaps, Conflicts & Next Move)

### 5.1 調研中的衝突點 (Contradictions)
- **Session 暫存 vs. Git 追蹤 `TODO.md`**：
  - OpenCode V1 與 Claude Code 預設採用 Session 暫存，但在長期維護或會話重啟時會遺失進度。
  - 社群實踐（如 `opencode-todo-md`）偏好直接在專案根目錄產生 `TODO.md`，納入版本控制並供團隊共享。
  - **建議做法**：Extension 內部狀態機負責驅動 Session 內的 TUI Widget 與自動執行流程；同時提供可選配置，在 `task_define` 時同步寫入專案根目錄的 `TODO.md`，達成兩全其美。

### 5.2 資訊缺口 (Gaps)
- 當任務清單超過 50 個子項目時，TUI Widget 垂直高度的折疊與分頁機制（目前實作建議限制最多同時展示 5 行，其餘以 `... (+N more)` 摺疊顯示）。

### 5.3 推薦的下一步行動 (Recommended Next Move)
1. **建立 Extension 檔案**：將上述 4.2 的程式碼存入 `~/.pi/agent/extensions/todo-plan.ts` 或本專案的 `.pi/extensions/todo-plan.ts`。
2. **建立 Skill 提示**：將 4.3 的 Skill 放入 `~/.pi/agent/skills/opencode-plan-execute/SKILL.md`。
3. **重啟或重新載入 Pi**：鍵入 `/plan` 測試唯讀攔截，並給予多步驟任務體驗自動產生的 TUI Widget 與循序執行流程！
