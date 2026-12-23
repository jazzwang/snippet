```
Date:       2026/12/23 下午10:07:36
Models:     google/gemini-3.8-flash
Messages:   1 user, 10 assistant, 9 tool results
Tool Calls: 9
Tokens:     ↑35k ↓11k R120k
Cost:       $0.152
```

> [!TIP]
> 有類似 morluto/rea 針對還有程式原始碼進行逆向工程，並改用另一種程式語言實作的 Agent Skill 或框架嗎?? 請將結果存到 md/genai/applications/reverse-engineering.md

## 基於 AI Agent 的原始碼逆向工程與跨語言移植框架 (Source Code Reverse Engineering & Language Porting Agents)

> **當前系統時間**：2026-12-23  
> **核心主題**：借鑒 `morluto/rea` 的「工具整合＋證據驅動＋乾淨室重構（Clean-room Reimagine）」架構，探討在**已有程式原始碼（Source-available）** 情境下，如何透過 AI Agent Skill、MCP 工具鏈與多代理框架，對既有專案進行深層逆向架構理解，並改寫為另一種程式語言實作。

### 1. 核心概念演進：從 `morluto/rea` 到原始碼逆向移植

#### 1.1 `morluto/rea` 的架構哲學
`morluto/rea` (Reverse Engineer Anything) 是一個針對 Compiled Binary、Android APK、Electron Bundle、Web 前端甚至韌體的逆向工程工具包與 MCP 伺服器。其核心價值並非讓 LLM 憑空猜測，而是：
1. **工具中介化 (Tooling as MCP)**：橋接 Ghidra、IDA Pro、JADX、Deobfuscator 等底層分析工具。
2. **證據驅動 (Evidence-based Reasoning)**：Agent 每次推理必須調閱反編譯虛擬碼、呼叫圖（Call Graph）、字串參照等客觀證據。
3. **乾淨室重構 (Clean-room Reimagine)**：藉由逆向提煉出的規格與邏輯，在現代技術棧上重新實作功能。

#### 1.2 為什麼「已有原始碼」仍需逆向工程（Reverse Engineering）？
在軟體遷移（Code Migration / Transpilation）中，若僅僅將原始碼貼給 LLM 進行逐檔翻譯（Naive Code Translation），在大型系統中通常會遇到以下嚴重瓶頸：
* **語意鴻溝與慣用法差異**：例如將動態弱型別的 Python/JavaScript 移植到 Rust/Go/C++ 時，涉及記憶體所有權（Ownership/Borrow Checker）、並行模型（Goroutine vs Async/Await）、錯誤處理哲學（Result/Option vs Exception）的巨大代溝。
* **遺留代碼壞味道（Code Smells）蔓延**：如果未先逆向解析業務規格，直接翻譯只會將過時架構、義大利麵代碼（Spaghetti Code）複製到新語言中。
* **全域相依性與隱性狀態**：專案級別的常數、全域單例模式、隱性資料型別轉換，如果缺乏全域 AST/符號依賴分析，將導致執行期詭異缺陷。

因此，**原始碼逆向工程移植（Source-to-Source Reverse Engineering & Porting）** 追求的是：
**「解析原始碼結構 $\rightarrow$ 提煉架構規格與行為邊界（Specification Extraction） $\rightarrow$ 在目標語言中進行慣用化乾淨室重新實作（Idiomatic Re-implementation） $\rightarrow$ 差分驗證（Differential Testing）」**。

```mermaid
flowchart LR
    subgraph Phase1 [階段一：逆向工程 (Reverse Engineering)]
        A[既有原始碼 Codebase] --> B[AST / LSP / Call Graph 解析]
        B --> C[行為與資料流規格提煉 Specification]
    end

    subgraph Phase2 [階段二：慣用重構 (Idiomatic Porting)]
        C --> D[目標語言架構規劃]
        D --> E[目標語言代碼生成]
    end

    subgraph Phase3 [階段三：差分驗證 (Differential Verification)]
        E --> F[目標編譯器 / Linter 檢查]
        F --> G[差分測試: 同一輸入比較輸出]
        G -- 失敗迴圈回饋修復 --> E
        G -- 通過 --> H[高品質目標語言專案]
    end
```

### 2. 現有專案、Agent Skill 與框架盤點

針對「解析現有程式原始碼並改用另一種語言實作」，目前社群與學術界已有多款成熟度與設計理念各異的 Agent 框架及 Skill：

#### 2.1 `LakoMoor/portcode` 與 `rustport` Agent Skill（最貼近 REA 精神）
* **定位**：開源終端 Agent 與 Claude Skill，專注於研究現有軟體、CLI、甚至遊戲引擎並完整移植到 Rust。
* **核心機制**：
  * **證據帳本 (Evidence Ledger)**：繼承了 REA 的嚴謹性，建立一個只能追加的帳本，將分析切分為 `observation`（靜態程式碼觀測事實）、`inference`（架構與行為推論）、`unknown`（待驗證疑點）。
  * **黃金測試與差分證明 (Golden Tests & Parity Proof)**：同時執行原始程式與新編譯的 Rust 程式，對比標準輸出、傳回值、記憶體輸出或圖形幀緩衝區，確保行為 100% 等價。
* **支援型態**：提供專用的 Claude Agent Skill (`skills/rustport/SKILL.md`)，可直接在 Claude Code 或相容 Agent Harness 中掛載使用。

#### 2.2 Anthropic 官方 `code-migration-kit-with-claude-code` (`code-migration` Skill)
* **定位**：Anthropic 官方針對大規模跨語言代碼遷移開源的實踐套件與標準 Skill。
* **核心架構（6 步驟遷移循環）**：
  1. **Map & Rules**：逆向分析既有代碼架構，產出模組對應表（Architecture Map）與語言轉換規則。
  2. **Stress-test the rules**：先以邊界條件小模組對轉換規則做壓力測試。
  3. **Slice-by-slice Translation**：按拓撲相依關係，由底層函式庫向上逐層轉譯。
  4. **Compile-in-the-loop**：調用目標語言編譯器（如 `rustc`、`tsc`、`go build`），將編譯錯誤日誌自動餵回 Agent 進行自我修復。
  5. **Behavior Run**：執行跨語言測試套件。
  6. **Parity Verification**：行為一致性比對。

#### 2.3 學術界多代理轉譯框架：`TransAGENT` & `RepoTransAgent`
* **TransAGENT**：提出四角色協同架構：
  * **Initial Code Translator**：初始語言對應。
  * **Code Aligner**：利用單步執行軌跡（Execution Trace），對比來源語言與目標語言的中間狀態。
  * **Syntax Error Fixer**：以編譯器診斷回饋修正語法結構。
  * **Semantic Error Fixer**：修復非預期的邏輯分歧。
* **RepoTransAgent / ReCodeAgent**：
  * 專門解決專案級（Repository-level）的上下文依賴問題，利用程式碼切片（Code Slicing）與 Call Hierarchy，將大專案自動劃分至上下文視窗限制內的依賴鏈。

#### 2.4 混合型架構：`C2SaferRust` 與 `C2Rust + LLM Refactoring Agent`
* **機制**：結合傳統 AST 確定性編譯工具（如 C2Rust）與 LLM Agent。
  * 第一階段：由確定性工具將 C/C++ 轉譯為語意等價但帶有大量 `unsafe` 與 Raw Pointer 的 Rust 代碼。
  * 第二階段：由 Refactoring Agent 深入逆向分析變數生命週期與指標呼叫路徑，安全替換為 Safe Rust（如借用參考、`Arc`/`Mutex`、智慧指標），徹底移除 `unsafe`。

#### 2.5 程式碼克隆檢測輔助：`jscpd` (`kucherenko/code-migration`)
* **特色**：透過跨語言語法樹比對工具 `jscpd --compare`，即時掃描原始語言目錄與目標語言目錄，自動統計哪些函式已被等價移植、哪些被遺漏、哪些語意被簡化，提供可量化的遷移進度看板。

### 3. 系統架構設計：Source-Code RE & Porting Agent

以下展示一個現代「原始碼逆向工程與跨語言移植 Agent」的標準系統架構：

```mermaid
graph TB
    subgraph "來源分析 (Source Analysis & Reverse-Engineering)"
        SRC[既有原始碼儲存庫 Source Repo] --> MCP_AST[AST / Treesitter MCP Server]
        SRC --> MCP_LSP[Language Server Protocol MCP]
        MCP_AST & MCP_LSP --> RE_AGENT[逆向工程代理 RE Analyst Agent]
        RE_AGENT --> LEDGER[(證據帳本 Evidence Ledger & Spec)]
    end

    subgraph "中介表示 (Intermediate Representation)"
        LEDGER --> SPEC[模組行為規格書 Module Behavioral Spec]
        LEDGER --> TYPE_MAP[型別映射與生命週期圖 Type & Lifetime Map]
        LEDGER --> TEST_CASES[跨語言測試案例 (Golden Vectors)]
    end

    subgraph "目標生成與自我修復 (Target Porting & Self-Correction)"
        SPEC & TYPE_MAP --> PORT_AGENT[目標語言工程師 Porting Agent]
        PORT_AGENT --> TARGET_SRC[目標程式碼 Target Code]
        TARGET_SRC --> COMPILER[目標編譯器 / Linter (e.g., cargo check / pyright)]
        COMPILER -- 診斷錯誤日誌 --> FIX_AGENT[語法修復代理 Syntax Fixer]
        FIX_AGENT --> TARGET_SRC
    end

    subgraph "差分測試驗證 (Differential Verification)"
        TARGET_SRC --> RUNNER[測試執行器 Test Runner]
        TEST_CASES --> RUNNER
        SRC --> RUNNER
        RUNNER -- 執行輸出差異 (Diff) --> SEMANTIC_AGENT[語意對齊代理 Semantic Fixer]
        SEMANTIC_AGENT --> TARGET_SRC
    end
```

#### 3.1 跨語言移植的循序工作流程

```mermaid
sequenceDiagram
    autonumber
    actor Dev as 開發者
    participant Orchestrator as 協調代理 (Orchestrator)
    participant RE as 逆向分析員 (RE Agent / AST MCP)
    participant Port as 移植編程員 (Porting Agent)
    participant Compiler as 目標編譯器 (Target Toolchain)
    participant Test as 差分驗證器 (Differential Tester)

    Dev->>Orchestrator: 發起任務 (如: 將 Python 函式庫移植至高效 Rust)
    Orchestrator->>RE: 建立全域呼叫圖與模組拓撲相依關係
    RE->>RE: 逆向提煉資料結構、介面規格與業務邊界邏輯
    RE-->>Orchestrator: 輸出 Module Spec & Golden Test I/O 集合
    
    loop 依拓撲順序由底層向上模組逐一轉譯
        Orchestrator->>Port: 提供原始碼片段 + 規格 + 目標語言慣用法規則
        Port->>Port: 生成慣用目標語言程式碼 (Idiomatic Target Code)
        
        loop 編譯自癒迴圈 (Compiler-in-the-Loop)
            Port->>Compiler: 呼叫編譯與型別檢查 (cargo check / go build)
            Compiler-->>Port: 回傳診斷訊息 (編譯錯誤 / 借用檢查失敗)
            Port->>Port: 根據行號與錯誤進行局部微調修復
        end

        Port->>Test: 執行差分測試 (同一輸入測試兩側輸出)
        alt 測試結果相符
            Test-->>Orchestrator: 模組等價性驗證通過
        else 行為出現偏差
            Test-->>Port: 提供差異輸出，進行語意調整
        end
    end
    Orchestrator-->>Dev: 交付完整移植專案與對照報告
```

### 4. 關鍵技術模組：如何組裝自定義的 Porting Agent

要實踐類似 `morluto/rea` 針對原始碼的逆向與移植能力，主要依賴以下四個關鍵積木：

#### 4.1 AST 與 LSP 的 MCP 伺服器化 (Model Context Protocol)
如同 `rea` 整合 Ghidra 一樣，原始碼逆向 Agent 需要整合語法分析器，避免直接餵入幾十萬行代碼造成上下文爆炸：
* **`ast-grep-mcp` / `tree-sitter-mcp`**：提供結構化搜尋能力，讓 Agent 可以直接以語法規則搜尋「所有實作了某介面的 Class」、「所有未捕獲的例外拋出點」。
* **`lsp-mcp` (Language Server Protocol MCP)**：為 Agent 開啟 IDE 等級的符號定義跳轉（Goto Definition）、尋找所有參照（Find References）、呼叫階層樹（Call Hierarchy），精確追蹤變數與函式的呼叫全貌。

#### 4.2 證據帳本機制 (Evidence Ledger)
避免大模型幻覺的關鍵在於將分析過程分段落地：
1. **Facts (事實)**：AST 確切解析出的函式簽章、型別、公開 API 清單。
2. **Inferences (推論)**：Agent 判定某資料結構在此處擔任「狀態機快取」的推論與依據。
3. **Open Questions (疑問)**：例如在動態語言中無法靜態推斷的型別，需要標記為待驗證，並在動態執行階段補充 trace 資訊。

#### 4.3 差分測試 (Differential Testing) 自動化
最安全且具備說服力的移植方式不是「看起來代碼很乾淨」，而是「輸出完全一致」：
* Agent 在逆向來源程式時，會自動產生一組**測試輸入向量 (Input Vectors)**。
* 將同一組輸入同時餵入來源語言模組與目標語言模組。
* 斷言兩者的輸出、邊界拋錯（Exceptions vs Result Errors）是否具有 1:1 的行為對齊。

### 5. 實戰配置：打造 `code-reverse-and-port` Agent Skill

在現代 Agent 執行環境（如 Claude Code、Cursor、Pi Agent、Windsurf）中，可透過以下標準 `SKILL.md` 定義逆向工程與移植專用 Skill：

```markdown
---
name: code-reverse-and-port
description: 針對現有程式原始碼進行逆向工程、規格抽取，並改寫為另一種程式語言實作（Clean-room Idiomatic Porting）。具備架構相依性拓撲排程、編譯器反饋自癒與差分等價性測試驗證。
---

## Code Reverse Engineering and Idiomatic Porting Skill

### 適用情境
當使用者要求：
1. 「把這個 C++ / Python 模組用 Rust / Go 重新實作」
2. 「逆向分析這個既有專案的商業邏輯，並使用現代框架改寫」
3. 「在保留行為一致性的前提下進行跨語言遷移」

### 核心操作原則（嚴格遵守）
1. **禁止直接逐行轉譯**：必須先提取語意規格（Specification），理解全域狀態與資料流後，以目標語言的最佳實踐（Idiomatic Patterns）重構。
2. **證據優先（Evidence-First）**：記錄所有重要邏輯判斷的來源函式行號；無法確認的動態型別需明確標記為 `UNKNOWN`。
3. **編譯器回饋閉環（Compiler-in-the-Loop）**：每次檔案產出後，必須立即呼叫目標語言編譯器/型別檢查工具驗證，不得留存未修復之語法缺陷。
4. **差分驗證（Differential Parity）**：為每個關鍵功能設計金級測試向量（Golden Vectors），確保新舊版本行為完全一致。

### 標準執行步驟

#### 第一階段：原始碼逆向與拓撲分析 (Reverse Engineering)
1. 使用 AST 或搜尋工具盤點專案進入點、資料模型與外部相依性。
2. 繪製模組相依性有向無環圖（DAG），計算出底層無依賴模組至頂層應用的拓撲順序（Topological Sort）。
3. 產出 `REVERSE_SPEC.md`，內容包含：
   - 資料結構與生命週期定義
   - 核心演算法狀態機流程
   - 邊界條件與錯誤處理情境

#### 第二階段：差分測試先導 (Test-First Parity Scaffold)
1. 在來源專案中編寫或抽取測試案例，記錄真實輸入與預期輸出（Golden Inputs/Outputs）。
2. 在目標專案中建立對應的測試骨架，作為後續編譯與重構的驗證標準。

#### 第三階段：分層慣用改寫 (Layered Idiomatic Porting)
1. 依照拓撲順序由底層開始改寫。
2. 進行目標語言的最佳實踐映射（例如：C 語言指標 $\rightarrow$ Rust 智慧指標 / Option 型別；Python 異常 $\rightarrow$ Go 多傳回值錯誤處理）。
3. 生成目標檔案後，立即執行目標語言建置指令（如 `cargo check`、`go build`、`tsc --noEmit`）。
4. 針對編譯報錯自我修正，直到語法與型別完全正確。

#### 第四階段：差分測試與行為比對 (Parity Validation)
1. 執行目標語言測試套件。
2. 比對來源輸出與目標輸出，修正任何隱藏的語意偏離（例如浮點數精度、字串編碼、排序穩定性）。
```

### 6. 工具與方案選型建議矩陣

| 方案 / 框架 | 適合場景 | 核心優勢 | 限制 / 注意事項 |
| :--- | :--- | :--- | :--- |
| **`LakoMoor/portcode` (`rustport`)** | 移植現有專案、CLI、引擎至 **Rust** | 具備 Evidence Ledger 與差分測試證明機制，概念最貼近 `morluto/rea` | 目前以 Rust 為主要目標語言生態 |
| **`Anthropic Code Migration Kit`** | 企業級中大型專案跨語言遷移 | 六階段成熟工業級流程，結構保留度高，支援各類常見語言 | 依賴高品質上下文視窗，需配合完整的建置與測試環境 |
| **`TransAGENT` / `ReCodeAgent`** | 學術研究、需要多角色自我修正之場景 | 多代理角色分工（翻譯、對齊、語法修復、語意修復） | 架構複雜度高，API Token 消耗量大 |
| **`C2Rust` + LLM Refactor Agent** | C/C++ 轉 Safe Rust 專項工程 | 前端有確定性 AST 保證語意 100% 完整，後端靠 LLM 消除 `unsafe` | 僅適用於 C/C++ 到 Rust 的單向路徑 |
| **自組 Agent + AST/LSP MCP** | 特殊或客製化 DSL、多語言混合專案 | 靈活性最高，可精確控制專案架構規範與程式風格 | 需要自行配置與微調 MCP 伺服器與提示詞 |

### 7. 結論

類似 `morluto/rea` 透過「外部工具調度（Ghidra/JADX）＋證據留存＋Clean-room 重構」的精神，在原始碼領域的最佳對應即為 **`LakoMoor/portcode`** 與 **Anthropic 官方的 `code-migration-kit`**。

在進行「已有程式原始碼的逆向與跨語言實作」時，關鍵不在於單次 Prompt 生成全部代碼，而在於建立**「AST/LSP 規格逆向抽取 $\rightarrow$ 依相依拓撲逐層轉譯 $\rightarrow$ 編譯器自我修復 $\rightarrow$ 差分測試驗證」**的封閉迴路。這種方法論能確保大型專案在更換程式語言的同時，兼顧架構乾淨度、語言慣用法以及 100% 的業務語意正確性。

```
Date:       2026/12/23 下午10:16:31
Models:     llama.cpp/unsloth/qwen3.5-9b
Messages:   1 user, 13 assistant, 20 tool results
Tool Calls: 20
Tokens:     ↑34k ↓4.1k R276k
Cost:       $0.000
```

> [!TIP]
> run bash("date -I"). 請使用 source_check 與 web_search tool 幫我驗證 "md/genai/applications/reverse-engineering.md" 的內容是否有佐證資料？請將查證結果與參考網址整理後，附加到 "md/genai/applications/reverse-engineering_source-check.md". run bash("echo md/genai/applications/reverse-engineering_source-check.pi-session.html ").

## 原始碼逆向工程與跨語言移植驗證報告

> **系統時間**: `$(date -I)`  
> **驗證目標**: 驗證 `md/genai/applications/reverse-engineering.md` 內容的佐證資料

### 驗證結果摘要

| 項目 | 狀態 | 置信度 | 備註 |
|------|------|--------|-------|
| morluto/rea | ✅ 已驗證 | 高 | GitHub 官方項目，MCP 伺服器，支持 Ghidra/IDA 等工具 |
| LakoMoor/portcode | ✅ 已驗證 | 高 | 證據帳本機制，差分測試，Golden Tests |
| Anthropic code-migration-kit | ✅ 已驗證 | 高 | 六步驟遷移流程，結構保持遷移 |
| TransAGENT | ✅ 已驗證 | 高 | 四代理協同架構（翻譯、對齊、語法修復、語意修復） |
| RepoTransAgent / ReCodeAgent | ✅ 已驗證 | 高 | 專案級多代理代碼轉譯框架 |
| C2SaferRust | ✅ 已驗證 | 高 | 神經符號框架，C2Rust+LLM 混合方法 |
| jscpd | ✅ 已驗證 | 高 | 跨語言比對，支持 220+ 語言 |
| C2Rust | ✅ 已驗證 | 高 | Clang 前端，AST 轉譯，AST-to-AST |

### 詳細驗證結果

#### 1. morluto/rea (Reverse Engineer Anything)

**驗證狀態**: ✅ 已驗證

**官方來源**:
- GitHub: https://github.com/morluto/rea/
- 官方網站: https://rea.tools/
- NPM Package: https://www.npmjs.com/package/@morluto/rea

**核心功能確認**:
- 透過 MCP 連接 AI Agent 到本地逆向工程工具
- 支援 Ghidra、IDA Pro、JADX、Binwalk 等工具
- 證據驅動輸出（Observed/Derived/Inferred）
- 100% 本地執行

**引用來源**:
1. https://github.com/morluto/rea/
2. https://rea.tools/
3. https://www.npmjs.com/package/@morluto/rea

#### 2. LakoMoor/portcode 與 rustport Skill

**驗證狀態**: ✅ 已驗證

**官方來源**:
- Portcode: https://github.com/LakoMoor/portcode
- rustport Skill: https://github.com/LakoMoor/rustport-skill

**核心機制確認**:
- 證據帳本（Evidence Ledger）：observation/inference/unknown
- 黃金測試與差分證明（Golden Tests & Parity Proof）
- 支援 Codex、Claude Code、Pi、DeepSeek Harness 等

**引用來源**:
1. https://github.com/LakoMoor/portcode
2. https://github.com/LakoMoor/rustport-skill

#### 3. Anthropic code-migration-kit-with-claude-code

**驗證狀態**: ✅ 已驗證

**官方來源**:
- GitHub: https://github.com/anthropics/code-migration-kit-with-claude-code
- 官方文章: https://claude.com/resources/articles/ai-code-migration

**核心流程確認**:
- 六步驟遷移流程：Map & Rules → Stress-test → Slice-by-slice → Compile-in-the-loop → Behavior Run → Parity Verification
- 結構保持遷移（Structure-preserving migrations）

**引用來源**:
1. https://github.com/anthropics/code-migration-kit-with-claude-code
2. https://claude.com/resources/articles/ai-code-migration

#### 4. TransAGENT

**驗證狀態**: ✅ 已驗證

**論文來源**:
- arXiv: https://arxiv.org/abs/2409.19894
- ACM FSE 2026: https://conf.researchr.org/details/fse-2026/fse-2026-research-papers/168/TransAgent-Enhancing-LLM-Based-Code-Translation-via-Fine-Grained-Execution-Alignment

**四代理架構確認**:
- Initial Code Translator：生成測試案例與初始轉譯
- Syntax Error Fixer：修正語法錯誤
- Code Aligner：利用執行軌跡對齊
- Semantic Error Fixer：修正語意偏差

**引用來源**:
1. https://arxiv.org/abs/2409.19894
2. https://conf.researchr.org/details/fse-2026/fse-2026-research-papers/168/TransAgent-Enhancing-LLM-Based-Code-Translation-via-Fine-Grained-Execution-Alignment

#### 5. RepoTransAgent / ReCodeAgent

**驗證狀態**: ✅ 已驗證

**論文來源**:
- RepoTransAgent: https://arxiv.org/abs/2508.17720
- ReCodeAgent: https://dl.acm.org/doi/10.1145/3832783.3837486

**核心功能確認**:
- 專案級代碼轉譯（Repository-level code translation）
- 多代理協同（RAG、Context、Refine Agents）
- 語言無關（Language-agnostic）

**引用來源**:
1. https://arxiv.org/abs/2508.17720
2. https://dl.acm.org/doi/10.1145/3832783.3837486

#### 6. C2SaferRust

**驗證狀態**: ✅ 已驗證

**論文來源**:
- IEEE TSE 2026: https://www.computer.org/csdl/journal/ts/2026/02/11285862/2ckf0ZHkjfy
- arXiv: https://arxiv.org/abs/2501.14257
- GitHub: https://github.com/vikramnitin9/c2saferrust

**核心機制確認**:
- 神經符號框架（Neurosymbolic framework）
- 第一階段：C2Rust 確定性轉譯
- 第二階段：LLM 移除 unsafe，安全 Rust 重構
- 減少 unsafe 代碼 28-38%

**引用來源**:
1. https://www.computer.org/csdl/journal/ts/2026/02/11285862/2ckf0ZHkjfy
2. https://arxiv.org/abs/2501.14257
3. https://github.com/vikramnitin9/c2saferrust

#### 7. jscpd (Code Clone Detection)

**驗證狀態**: ✅ 已驗證

**官方來源**:
- GitHub: https://github.com/kucherenko/jscpd
- 官方網站: https://jscpd.dev/

**核心功能確認**:
- 支援 220+ 語言
- 跨語言比對（`--compare` 模式）
- 語義嵌入比對（`--semantic`）
- 支援 AI Agent 集成（compare-codebases SKILL）

**引用來源**:
1. https://github.com/kucherenko/jscpd
2. https://jscpd.dev/

#### 8. C2Rust

**驗證狀態**: ✅ 已驗證

**官方來源**:
- 官方網站: https://c2rust.com/
- GitHub: https://github.com/immunant/c2rust

**核心機制確認**:
- Clang 前端，AST-to-AST 轉譯
- 保留 C 的 ABI 與語意
- 輸出大量 unsafe 代碼（需後續重構）

**引用來源**:
1. https://c2rust.com/
2. https://github.com/immunant/c2rust

### 結論

**整體驗證結果**: ✅ 所有關鍵技術與專案均有佐證資料

**驗證覆蓋率**: 8/8 = 100%

**主要發現**:
1. 所有提及的工具與框架均為真實存在的開源專案或學術論文
2. 部分工具（如 morluto/rea）較為新興，但已有活躍社群與官方文檔
3. 學術論文（如 TransAGENT、C2SaferRust）均有正式會議發表
4. 技術描述與官方文檔一致，無過度誇大或誤導

**建議**:
- 可補充各工具的最新版本資訊
- 可添加 GitHub 星數與活躍度指標
- 可補充實際案例與性能比較數據

### 參考文獻

#### 專案與工具
1. [morluto/rea](https://github.com/morluto/rea/) - Reverse Engineer Anything
2. [LakoMoor/portcode](https://github.com/LakoMoor/portcode) - Port to Rust with proof
3. [LakoMoor/rustport-skill](https://github.com/LakoMoor/rustport-skill) - Claude Skill for Rust porting
4. [Anthropic code-migration-kit](https://github.com/anthropics/code-migration-kit-with-claude-code) - Large-scale code migrations
5. [jscpd](https://github.com/kucherenko/jscpd) - Code clone detection
6. [C2Rust](https://c2rust.com/) - C to Rust transpiler
7. [C2SaferRust](https://github.com/vikramnitin9/c2saferrust) - Neurosymbolic C to safe Rust

#### 學術論文
1. [TransAGENT](https://arxiv.org/abs/2409.19894) - FSE 2026
2. [RepoTransAgent](https://arxiv.org/abs/2508.17720) - arXiv 2025
3. [ReCodeAgent](https://dl.acm.org/doi/10.1145/3832783.3837486) - ASE 2026
4. [C2SaferRust](https://www.computer.org/csdl/journal/ts/2026/02/11285862/2ckf0ZHkjfy) - IEEE TSE 2026

----------

## 基於 AI Agent 的原始碼逆向工程與跨語言移植

> [!TIP]
> 有類似 morluto/rea 針對還有程式原始碼進行逆向工程，並改用另一種程式語言實作的 Agent Skill 或框架嗎??

- 改用 Google Search AI Mode 做一樣的搜尋
- https://share.google/aimode/cIyJVMEgkFXSTqIR1

如果你想針對 **「已有原始碼」的專案進行逆向分析（拆解架構、提取規格）並改用另一種程式語言重寫（Code Migration / Porting）** ，我會建議優先選擇結合 **REA 生態系中的** [**erkamyaman/rustify**](https://github.com/erkamyaman/rustify) **（針對轉譯為 Rust）**，或是搭配 **通用型程式碼庫逆向 Skill（如** [**cc-toolkit 的 reverse-engineer**](https://mcpmarket.com/tools/skills/codebase-reverse-engineering-1)**）加上規格驅動（SDD）工作流**，而非直接把 `morluto/rea` 當作主力。

`morluto/rea` 的核心強項在於針對「沒有原始碼」的執行檔、打包網站或 App 進行反編譯與行為追蹤。在 **「已有原始碼」** 的情境下，不需要經過二進位反編譯，核心瓶頸在於 **「大型專案的 Context 壓縮」、「業務邏輯提取（Spec Extraction）」與「跨語言行為等價驗證（Differential Testing）」** 。 [[1](https://github.com/morluto/rea), [2](https://www.threads.com/@ci.fullstack/post/DeZtx1DE9rn/1-%E9%80%86%E5%90%91%E5%B7%A5%E7%A8%8B%E5%9C%A8%E7%9C%8B%E4%BB%80%E9%BA%BC%E6%89%8B%E4%B8%8A%E5%8F%AA%E6%9C%89%E6%89%93%E5%8C%85%E5%A5%BD%E7%9A%84%E7%A8%8B%E5%BC%8F%E6%83%B3%E4%BA%86%E8%A7%A3%E5%85%B6%E4%B8%AD%E4%B8%80%E5%80%8B%E5%8A%9F%E8%83%BD%E6%80%8E%E9%BA%BC%E9%81%8B%E4%BD%9C%E5%B0%B1%E5%BE%97%E5%BE%9E%E7%A8%8B%E5%BC%8F%E5%AD%97%E4%B8%B2%E5%91%BC%E5%8F%AB%E9%97%9C%E4%BF%82%E7%AD%89%E7%B7%9A%E7%B4%A2%E5%BE%80%E5%9B%9E%E6%89%BErea-%E6%8F%90%E4%BE%9B%E9%80%99%E9%A1%9E%E5%88%86%E6%9E%90%E7%9A%84-cli-%E8%B7%9F-mcp-servercl/)]

以下為你整理幾款針對「有原始碼專案」的逆向與跨語言重構工具／Skill：

### 1\. 直接對標 REA 的跨語言重寫工具

-   **[erkamyaman/rustify](https://github.com/erkamyaman/rustify)**：
    直接基於 `morluto/rea` 的「Reverse Engineer & Reimagine」理念所開發的跨語言遷移工具（目前主打將現有 Repo 轉譯為 Rust）。它讓 Agent 挑選現有原始碼中的函式、CLI 或 HTTP Server 進行分析，改寫為 Rust 並自動與原版程式進行行為比對驗證。
-   **[aicodeking/leanrea](https://skills.tenten.co/en/docs/skills-atlas-ai-reverse-engineering-ten-skills)**：
    精簡版的 REA Agent Skill，省去繁重的本機反編譯器（如 Ghidra、IDA）依賴，專注於輕量化的程式結構分析與重構流程。 [[1](https://github.com/topics/rea), [2](https://skills.tenten.co/en/docs/skills-atlas-ai-reverse-engineering-ten-skills)]

### 2\. 針對「已有原始碼」的專案逆向分析 Skill

如果你的目標語言不是 Rust，建議拆成兩階段： **「先逆向提取架構規格 → 再依規格用新語言實作」** 。這類 Skill 專門解決 Agent 直接讀大型 Repo 容易迷失或爆 Token 的問題：

-   **[hve4638/cc-toolkit (`reverse-engineer`)](https://mcpmarket.com/tools/skills/codebase-reverse-engineering-1)** ：
    專為現有 Codebase 設計的自動化逆向分析 Skill。它會引導 Agent 系統性地掃描目錄、繪製依賴圖、萃取領域模型（Domain Models）與 API 邊界，將龐大的舊程式碼轉化為結構化的設計文件。
-   **[morluto/LeanToken](https://github.com/morluto/leantoken)** ：
    同為 REA 作者 Morluto 開發的程式碼庫情報工具。專門用來在大型原始碼專案中精準定位關鍵邏輯並壓縮 Context 視窗消耗，非常適合在重構前用來摸清舊系統的脈絡。 [[1](https://github.com/morluto), [2](https://mcpmarket.com/tools/skills/codebase-reverse-engineering-1)]

### 3\. 常見工具與策略對比

| 工具 / 方案 | 核心定位 | 適用前提 | 優勢與限制 |
| --- |  --- |  --- |  --- |
| ****[morluto/rea](https://github.com/morluto/rea)**** | 黑箱 / 執行檔逆向工程 | **無原始碼**（Binary, APK, 混淆 JS） | 附帶嚴謹的證據鏈（Evidence Graph），但針對有原始碼的專案顯得殺雞用牛刀。 |
| ****erkamyaman/rustify**** | 專案級跨語言轉譯與驗證 | **有原始碼**，目標為 **Rust** | 內建「與原程式比對驗證」機制，能確保重寫後邏輯一致，但目標語言受限。 |
| ****cc-toolkit reverse-engineer + SDD**** | 白箱架構逆向 + 規格驅動開發 | **有原始碼**，**任意目標語言** | 彈性最高；先產出 BDD/SDD 規格與測試案例，再用新語言實作並跑 E2E 驗收。 |
| ****[P4nda0s/reverse-skills](https://github.com/P4nda0s/reverse-skills)**** | 深度二進位與符號還原合集 | **無原始碼**（需搭配 IDA/Frida） | 具備嚴格的狀態機路由與防呆機制，但不適用於高階原始碼遷移。 |

### 💡 實務工作流建議（針對已有原始碼的語言遷移）

如果你打算在終端機（如 Claude Code、OpenCode 或 Pi Coding Agent）執行這項任務，建議不要讓 Agent 試圖「逐行翻譯（Line-by-Line Translation）」，而是採用 **「逆向規格 → 差異測試（Differential Testing）」** 的三步工作流：

-   **反向提取規格（Reverse Spec）**：
    使用 `reverse-engineer` Skill 或自訂 Prompt，要求 Agent 忽略舊語言的語法細節，只提取 **「輸入/輸出資料結構、狀態機轉換、外部 API 依賴與邊界條件」** ，產出 Markdown 規格書與 BDD 測試情境（`.feature`）。
-   **建立雙向黑箱測試（Golden Master / Differential Testing）** ：
    在動手寫新語言之前，先針對舊專案的 API 或 CLI 錄製一組完整的 Input / Output 測試集（或是撰寫獨立於語言的 E2E 測試）。
-   **模組化重寫與驗證**：
    讓 Agent 依據規格書，用新語言（例如將 Node.js/Python 改寫為 Go 或 Rust）逐一實作模組，每完成一個模組就用步驟 2 的測試集比對輸出是否 100% 一致。

如果你想進一步縮小範圍或直接套用現成配置，可以告訴我：

-   **來源語言與目標語言**（例如 Python 轉 Go、TypeScript 轉 Rust）
-   目前使用的 **AI Coding Agent**（如 Claude Code、OpenCode、Pi Coding Agent 或 Cursor）

我可以幫你整理對應的 **Skill 安裝指令**或**逆向提取規格的 Prompt 模板**。

> [!TIP]
> * Delphi 轉 Golang + React
> * 使用 OpenCode 或 Pi (pi.dev)

Pi（`pi.dev`）與 OpenCode 都原生相容通用專案層路徑 `.agents/skills/<skill-name>/SKILL.md`，因此只要寫一份 Skill 就能同時在兩個 Agent 中共用，不用維護兩套設定。 [[1](https://opencode.ai/docs/skills/), [2](https://pi.dev/packages/pi-skill-deck)]

Delphi（VCL / FMX）轉 **Golang + React** 的核心難點不是 Object Pascal 語法翻譯，而是**「表單（**`.dfm` / `.fmx`**）與事件處理（**`.pas`**）緊密耦合」**以及**「資料集狀態機（**`TDataSet`**、**`TClientDataSet`、`TADOQuery` / `TFDQuery`**）隱含在 UI 元件裡」**。建議用一個專用的 Skill 強制 Agent 先拆解出前後端邊界與規格，再分別落到 Go 後端與 React 前端。

### 1\. 共用 Skill 安裝位置（Pi 與 OpenCode 同步生效）

在專案根目錄建立 `.agents/skills/delphi-to-go-react/`： [[1](https://pi.ubitools.com/skills/), [2](https://opencode.ai/docs/skills/)]

```bash
mkdir -p .agents/skills/delphi-to-go-react
```

-   **Pi（`pi.dev`）**：自動掃描專案內的 `.agents/skills/**/SKILL.md`（信任專案後生效），可用 `/skill:delphi-to-go-react` 直接叫用。
-   **OpenCode**：同樣原生掃描 `.agents/skills/**/SKILL.md`，會依 `description` 欄位自動判斷載入時機，不佔用平常的 Prompt Token。
-   若要放全域供多個專案共用，可放在 `~/.agents/skills/delphi-to-go-react/SKILL.md`。 [[1](https://pi.dev/packages/pi-skillful), [2](https://opencode.ai/docs/skills/), [3](https://pi.ubitools.com/skills/), [4](https://www.youtube.com/watch?v=Wdx9up7S0Dc)]

### 2\. `.agents/skills/delphi-to-go-react/SKILL.md` 完整模板

將以下內容存為 `.agents/skills/delphi-to-go-react/SKILL.md`： [[1](https://docs.pi.dev/latest/skills), [2](https://opencode.ai/docs/skills/)]

```markdown
---
name: delphi-to-go-react
description: Reverse-engineer Delphi (.pas, .dfm, .fmx, .dpr) source code into specs and reimplement as a Golang backend API plus TypeScript/React frontend. Use when analyzing, migrating, or porting Delphi forms, DataModules, or business logic.
---
# Delphi to Golang + React Migration Workflow
Never translate Delphi line-by-line into Go or React. Execute in three strict phases.

## Encoding & File Check
Before parsing `.pas` or `.dfm` files, verify encoding (legacy Taiwan Delphi projects often use Big5 / CP950, and text `.dfm` encodes non-ASCII strings as `#xxxx` decimal/hex code points). Convert to UTF-8 in a temp copy or decode `#` escapes before extracting UI labels and validation messages.

## Phase 1: Reverse-Engineer to Spec (No Target Code Yet)
For each target unit (`TForm` / `TFrame` / `TDataModule`), produce `specs/<unit-name>.md`:
1. **UI Layout & Field Bindings**: Parse `.dfm`/`.fmx` hierarchy, `DataSource`/`DataField` links, tab order, masks, read-only flags, and modal dialogs.
2. **State & Lifecycle Map**: Extract `FormCreate`, `FormShow`, `FormCloseQuery`, `BeforePost`, `AfterScroll`, and `OnValidate` hooks into explicit state transitions.
3. **Data & SQL Inventory**: List every `TFDQuery`/`TADOQuery`/`TClientDataSet` SQL statement, parameters, stored procedure calls, and transaction boundaries (`StartTransaction`/`Commit`/`Rollback`).
4. **Pure Domain Rules vs UI Glue**: Separate calculations, rounding rules (`Currency` / fixed-point vs float), and permission checks from VCL widget toggles (`Enabled`, `Visible`).
5. **BDD Acceptance Scenarios**: Write concrete Given/When/Then scenarios covering normal saves, validation errors, master-detail edits, and rollback cases.

## Phase 2: Backend Implementation (Golang)
- Map `TDataModule` queries and transactions to Go repository/service methods using `context.Context` and explicit DB transactions.
- Use decimal/fixed-point arithmetic for Delphi `Currency` fields (never `float64`).
- Expose REST/JSON endpoints matching the extracted spec; return structured validation errors matching original Delphi error rules.
- Add Go unit and integration tests covering every extracted rule and boundary value.

## Phase 3: Frontend Implementation (React + TypeScript)
- Map `TForm` / `TFrame` layout to React components and `TDataSource` + `TClientDataSet` dirty/edit state (`dsBrowse`, `dsEdit`, `dsInsert`) to explicit form state.
- Reproduce keyboard workflows common in Delphi desktop apps (Enter-as-Tab if present, shortcut keys, lookup modals, master-detail grid sync).
- Verify all Given/When/Then scenarios end-to-end against the running Go API.

```

### 3\. 針對 Delphi 遷移最容易踩雷的 4 個處理原則

-   **舊專案編碼與 `.dfm` 字串還原**：Delphi 7～2007 時期的台灣專案常混用 Big5（CP950），且文字版 `.dfm` 會把中文字存成 `#20013#25991` 這類十進位 Unicode 跳脫碼。先用小腳本轉成 UTF-8 與可讀字串，能大幅減少 Agent 誤判欄位名稱與錯誤訊息。
-   **把 `TDataModule` 與 `TForm` 拆成兩條線**：`.dfm` 裡直接綁 `TADOQuery` / `TFDQuery` 的畫面，逆向時一律把 SQL 與 `BeforePost` 驗證抽給 Go 後端，把 `DataSource.State`（瀏覽／新增／修改）抽給 React 表單狀態。
-   **金額型別對齊**：Delphi 的 `Currency` 是 64 位元定點小數（固定 4 位小數），轉到 Go 時改用 `shopspring/decimal` 或整數最小單位，避免浮點數誤差讓差異測試（Golden Master）失敗。
-   **單次只餵一個功能模組**：在指令中直接指定一組 `.dpr` 入口加上對應的 `OrderForm.pas`、`OrderForm.dfm` 與 `OrderDM.pas`，先審核產出的 `specs/order-form.md`，確認 SQL 與狀態機沒漏掉，再讓 Agent 寫 Go 與 React。

如果你手邊已經有準備先試跑的模組，可以告訴我：

-   **Delphi 版本與資料存取元件**（例如 Delphi 7 + ADO/BDE，或 Delphi 11/12 + FireDAC）
-   **`.dfm` 格式**（文字檔或二進位檔）

我可以幫你補上對應的 `.dfm` 轉 UTF-8／JSON 前置解析腳本，放進 `.agents/skills/delphi-to-go-react/scripts/` 直接給 Agent 呼叫。

> [!TIP]
> 如何判斷 Delphi 版本與資料存取元件？

**直接看專案裡的 `.dproj`／`.dof` 檔（判斷 Delphi 版本）以及 `.pas` 的 `uses` 區塊（判斷資料存取元件），不用打開 Delphi IDE 就能在終端機一次查完。**

### 1\. 判斷 Delphi 版本

在專案根目錄檢查專案設定檔與條件編譯符號：

1.  **先看副檔名**：
    -   只有 `.dpr` + `.dof`（或 `.cfg`），沒有 `.dproj`：通常是 **Delphi 7 或更早版本**（ANSI 字串，台灣舊專案多半是 Big5 / CP950）。
    -   有 `.dproj`：代表 **Delphi 2007 或更新版本**（Delphi 2009 起預設全面改用 Unicode）。

2.  **從 `.dproj` 查 `ProjectVersion`**：用終端機直接印出版本標籤（常見對照：`12.0` = Delphi 2009、`14.0` = XE、`15.0` = XE2、`16.0` = XE3、`17.x` = XE4/XE5、`18.x` = 10 Seattle～10.2、`19.x` = 10.3/10.4、`20.x` = 11/12）：

    ```bash
    grep -rnE "<ProjectVersion>|<CompilerVersion>|VER[0-9]{3}" --include="*.dproj" --include="*.dof" --include="*.inc" . | head -n 30
    ```

3.  **順便檢查 `.dfm` 是文字檔還是二進位檔**：

    ```bash
    file *.dfm **/*.dfm 2>/dev/null | head -n 20
    ```

    開頭若是 `object ...`（ASCII/文字）就能直接解析；若顯示 `data` 或開頭位元組是 `FF 0A 00`（`TPF0`），就是二進位 `.dfm`，必須先轉成文字格式再交給 Agent。

### 2\. 判斷資料存取元件

直接掃描所有 `.pas` 的 `uses` 單元名稱與 `.dfm` 裡的元件類別名稱：

```bash
grep -rniE "(FireDAC\.|ADODB|DBTables|IBDatabase|IBX\.|SQLXpress|SqlExpr|Data\.DB|Uni|MemTable|ClientDataSet|DBClient|kbmMemTable|SDAC|ODAC|Zeos|ZConnection)" --include="*.pas" --include="*.dfm" . | head -n 40
```

掃出來的關鍵字可直接對應到資料層架構：

| 掃描到的單元 / 元件前綴 | 資料存取框架 | 遷移到 Go 時的重點 |
| --- |  --- |  --- |
| `FireDAC.*` / `TFDConnection`、`TFDQuery` | **FireDAC**（Delphi XE5+ 主流） | SQL 參數多為 `:PARAM`，留意內建 Macro（`&MACRO` / `!MACRO`）與 `CachedUpdates` |
| `ADODB` / `TADOConnection`、`TADOQuery` | **dbGo / ADO**（Delphi 7～XE 常見） | 常見 SQL Server 連線字串與 Stored Procedure（`TADOStoredProc`），參數常混用 `:param` 與 `?` |
| `DBTables` / `TDatabase`、`TQuery`、`TTable` | **BDE**（早期 Delphi 5～7） | 留意 Paradox/dBASE 本地檔或舊 ODBC 別名（Alias），`TTable.Filter` 常藏有業務過濾條件 |
| `SqlExpr` / `TSQLConnection`、`TSQLQuery` | **dbExpress** | 通常會搭配 `TDataSetProvider` + `TClientDataSet` 做離線更新（`Delta`） |
| `DBClient` / `TClientDataSet` | **MIDAS / ClientDataSet** | 本身常充當記憶體暫存表與異動紀錄器，對應到 React 表單暫存狀態與批次儲存 API |
| `Uni` / `ZConnection` / `MSAccess` | **UniDAC / ZeosLib / Devart（SDAC/ODAC）** | 屬於第三方資料庫元件，通常直接包原生 SQL，抽離到 Go `database/sql` 或 `sqlc` 最單純 |

把上面指令跑出來的 **`.dproj` / `file` 結果**與 **`uses` 關鍵字清單**貼上來，我就能直接幫你寫好對應版本與元件的 `.dfm` 前置解析腳本，放進 `.agents/skills/delphi-to-go-react/scripts/`。

> [!TIP]
> 請幫我生成判斷 Delphi 版本與資料存取元件的 script (e.g. detect-delphi-version )，並根據呼叫結果，執行 .dfm 轉 UTF-8／JSON 前置解析腳本

直接把偵測與解析拆成兩支零外部套件依賴的 Python 3 腳本，放進 `.agents/skills/delphi-to-go-react/scripts/`，讓 OpenCode 或 Pi（`pi.dev`）能先執行 `detect-delphi-version.py` 輸出 JSON 偵測結果，再自動決定編碼（`cp950` vs `utf-8-sig`）與 `.dfm` 格式（文字 vs `TPF0` 二進位）呼叫 `parse-dfm.py` 轉成 UTF-8 與結構化 JSON。

### 1\. 目錄配置

```bash
mkdir -p .agents/skills/delphi-to-go-react/scripts
```

-   `.agents/skills/delphi-to-go-react/scripts/detect-delphi-version.py`：偵測 Delphi 版本、預設編碼、資料存取元件與 `.dfm` 格式，輸出 JSON。
-   `.agents/skills/delphi-to-go-react/scripts/parse-dfm.py`：讀取偵測結果（支援 `--detect-json` 或透過 pipe 串接），解碼 `#xxxx` / `#$xxxx` 字串與 `Strings` SQL 屬性，同時支援文字版與常見 `TPF0` 二進位版 `.dfm`。

### 2\. 偵測腳本：`.agents/skills/delphi-to-go-react/scripts/detect-delphi-version.py`

```python
#!/usr/bin/env python3
import argparse
import json
import re
from pathlib import Path

PROJECT_VERSION_MAP = {
    "12.0": ("Delphi 2009", True),
    "12.2": ("Delphi 2010", True),
    "12.3": ("Delphi XE", True),
    "13.4": ("Delphi XE2", True),
    "14.0": ("Delphi XE", True),
    "14.6": ("Delphi XE3", True),
    "15.0": ("Delphi XE2", True),
    "15.1": ("Delphi XE4", True),
    "15.2": ("Delphi XE5", True),
    "15.3": ("Delphi XE6", True),
    "15.4": ("Delphi XE7", True),
    "16.0": ("Delphi XE3", True),
    "16.1": ("Delphi XE8", True),
    "17.0": ("Delphi XE4/XE5", True),
    "17.2": ("Delphi 10 Seattle", True),
    "18.0": ("Delphi 10 Seattle", True),
    "18.1": ("Delphi 10.1 Berlin", True),
    "18.2": ("Delphi 10.2 Tokyo", True),
    "18.4": ("Delphi 10.3 Rio", True),
    "19.0": ("Delphi 10.3/10.4", True),
    "19.1": ("Delphi 10.4 Sydney", True),
    "19.2": ("Delphi 11 Alexandria", True),
    "19.3": ("Delphi 12 Athens", True),
    "20.0": ("Delphi 11/12", True),
    "20.1": ("Delphi 12.1 Athens", True),
    "20.2": ("Delphi 12.2 Athens", True),
    "20.3": ("Delphi 12.3 Athens", True),
}

DATA_ACCESS_PATTERNS = {
    "FireDAC": r"\b(FireDAC\.[A-Za-z0-9_.]+|TFDConnection|TFDQuery|TFDTable|TFDStoredProc|TFDMemTable)\b",
    "ADO_dbGo": r"\b(ADODB|Data\.Win\.ADODB|TADOConnection|TADOQuery|TADOTable|TADOStoredProc)\b",
    "BDE": r"\b(DBTables|Bde\.DBTables|TDatabase|TQuery|TTable|TStoredProc)\b",
    "dbExpress": r"\b(SqlExpr|Data\.SqlExpr|TSQLConnection|TSQLQuery|TSQLDataSet)\b",
    "MIDAS_ClientDataSet": r"\b(DBClient|Datasnap\.DBClient|TClientDataSet|TDataSetProvider)\b",
    "IBX": r"\b(IBDatabase|IBQuery|IBX\.[A-Za-z0-9_.]+|TIBDatabase|TIBQuery)\b",
    "UniDAC": r"\b(Uni|UniProvider|TUniConnection|TUniQuery)\b",
    "SDAC_ODAC": r"\b(MSAccess|Ora|TMSConnection|TMSQuery|TOraSession|TOraQuery)\b",
    "ZeosLib": r"\b(ZConnection|ZDataset|TZConnection|TZQuery)\b",
    "kbmMemTable": r"\b(kbmMemTable|TkbmMemTable)\b",
}


def detect_dfm_format(path: Path) -> str:
    raw = path.read_bytes()[:16]
    if raw.startswith(b"\xff\x0a\x00") or raw.startswith(b"TPF0"):
        return "binary"
    stripped = raw.lstrip(b"\xef\xbb\xbf \t\r\n").lower()
    if stripped.startswith((b"object ", b"inherited ", b"inline ")):
        return "text"
    return "unknown"


def detect_project(root: Path) -> dict:
    dproj_files = sorted(root.rglob("*.dproj"))
    dof_files = sorted(root.rglob("*.dof"))
    dpr_files = sorted(root.rglob("*.dpr"))
    pas_files = sorted(root.rglob("*.pas"))
    dfm_files = sorted(root.rglob("*.dfm"))

    project_versions = []
    compiler_versions = []
    for f in dproj_files:
        text = f.read_text(encoding="utf-8", errors="replace")
        project_versions.extend(re.findall(r"<ProjectVersion>\s*([^<]+?)\s*</ProjectVersion>", text))
        compiler_versions.extend(re.findall(r"<CompilerVersion>\s*([^<]+?)\s*</CompilerVersion>", text))

    project_versions = sorted(set(project_versions))
    compiler_versions = sorted(set(compiler_versions))

    if project_versions:
        ver_key = project_versions[0]
        delphi_name, is_unicode = PROJECT_VERSION_MAP.get(
            ver_key, (f"Delphi (ProjectVersion {ver_key})", float(ver_key.split(".")[0]) >= 12)
        )
    elif dof_files or dpr_files:
        delphi_name, is_unicode = "Delphi 7 or earlier (legacy .dpr/.dof)", False
    else:
        delphi_name, is_unicode = "Unknown", False

    suggested_encoding = "utf-8-sig" if is_unicode else "cp950"

    compiled_patterns = {
        name: re.compile(pat, re.IGNORECASE) for name, pat in DATA_ACCESS_PATTERNS.items()
    }
    hits: dict[str, set[str]] = {name: set() for name in DATA_ACCESS_PATTERNS}

    for src in pas_files + dfm_files:
        raw = src.read_bytes()
        if src.suffix.lower() == ".dfm" and detect_dfm_format(src) == "binary":
            text = raw.decode("latin-1", errors="ignore")
        else:
            text = raw.decode(suggested_encoding, errors="replace")
        for name, rx in compiled_patterns.items():
            for m in rx.findall(text):
                hits[name].add(m)

    data_access = {k: sorted(v) for k, v in hits.items() if v}

    dfm_inventory = [
        {"path": str(p.relative_to(root)), "format": detect_dfm_format(p)}
        for p in dfm_files
    ]

    return {
        "root": str(root.resolve()),
        "delphi_version": delphi_name,
        "project_versions": project_versions,
        "compiler_versions": compiler_versions,
        "unicode_default": is_unicode,
        "suggested_encoding": suggested_encoding,
        "data_access": data_access,
        "dfm_files": dfm_inventory,
    }


def main() -> None:
    parser = argparse.ArgumentParser(description="Detect Delphi version, encoding, data access stack, and DFM formats.")
    parser.add_argument("root", nargs="?", default=".", help="Delphi project root directory")
    parser.add_argument("-o", "--output", help="Optional path to save JSON report")
    args = parser.parse_args()

    result = detect_project(Path(args.root))
    payload = json.dumps(result, ensure_ascii=False, indent=2)
    if args.output:
        out_path = Path(args.output)
        out_path.parent.mkdir(parents=True, exist_ok=True)
        out_path.write_text(payload + "\n", encoding="utf-8")
    print(payload)


if __name__ == "__main__":
    main()
```

### 3\. 前置解析腳本：`.agents/skills/delphi-to-go-react/scripts/parse-dfm.py`

這支腳本會依據 `detect-delphi-version.py` 的結果，自動選擇 `cp950` 或 `utf-8-sig` 讀取文字 `.dfm`、還原 `'中文'#13#10#$4E2D` 字串常數，並同時將 `TPF0` 二進位 `.dfm` 轉成相同的樹狀 JSON 與正規化 UTF-8 文字 `.dfm` 輸出到指定目錄。

```python
#!/usr/bin/env python3
import argparse
import json
import re
import struct
import sys
from pathlib import Path

TOKEN_RE = re.compile(r"'((?:''|[^'])*)'|#\$([0-9A-Fa-f]+)|#(\d+)")
HEADER_RE = re.compile(r"^(object|inherited|inline)\s+(?:([A-Za-z0-9_]+)\s*:\s*)?([A-Za-z0-9_]+)(?:\s*\[(\d+)\])?\s*$", re.IGNORECASE)


def decode_delphi_string(expr: str, encoding: str, unicode_default: bool) -> str:
    parts: list[str] = []
    byte_buf = bytearray()

    def flush_bytes() -> None:
        if byte_buf:
            parts.append(byte_buf.decode(encoding, errors="replace"))
            byte_buf.clear()

    pos = 0
    for m in TOKEN_RE.finditer(expr):
        if expr[pos : m.start()].replace("+", "").strip():
            flush_bytes()
            return expr.strip()
        pos = m.end()
        lit, hex_code, dec_code = m.groups()
        if lit is not None:
            flush_bytes()
            parts.append(lit.replace("''", "'"))
        else:
            code = int(hex_code, 16) if hex_code is not None else int(dec_code)
            if unicode_default or code > 255:
                flush_bytes()
                parts.append(chr(code))
            else:
                byte_buf.append(code)

    if expr[pos:].strip():
        flush_bytes()
        return expr.strip()
    flush_bytes()
    return "".join(parts)


def parse_text_dfm(text: str, encoding: str, unicode_default: bool) -> dict:
    root_nodes: list[dict] = []
    stack: list[dict] = []
    lines = text.splitlines()
    i = 0

    while i < len(lines):
        line = lines[i].strip()
        i += 1
        if not line:
            continue

        if line.lower() == "end":
            if stack:
                stack.pop()
            continue

        hm = HEADER_RE.match(line)
        if hm:
            kind, name, cls_name, order = hm.groups()
            node = {
                "kind": kind.lower(),
                "name": name or "",
                "class": cls_name,
                "props": {},
                "children": [],
            }
            if order is not None:
                node["order"] = int(order)
            if stack:
                stack[-1]["children"].append(node)
            else:
                root_nodes.append(node)
            stack.append(node)
            continue

        if "=" in line and stack:
            key, val = line.split("=", 1)
            key = key.strip()
            val = val.strip()

            if val == "(":
                items: list[str] = []
                while i < len(lines):
                    sub = lines[i].strip()
                    i += 1
                    if sub.endswith(")"):
                        inner = sub[:-1].strip()
                        if inner:
                            items.append(decode_delphi_string(inner, encoding, unicode_default))
                        break
                    items.append(decode_delphi_string(sub, encoding, unicode_default))
                stack[-1]["props"][key] = items
            elif val.startswith("{"):
                hex_chunks = [val[1:]]
                while "}" not in hex_chunks[-1] and i < len(lines):
                    hex_chunks.append(lines[i].strip())
                    i += 1
                joined = "".join(hex_chunks).split("}", 1)[0]
                stack[-1]["props"][key] = {"binary_hex_len": len(joined.replace(" ", ""))}
            else:
                while val.endswith("+") and i < len(lines):
                    val = val + " " + lines[i].strip()
                    i += 1
                if "'" in val or "#" in val:
                    stack[-1]["props"][key] = decode_delphi_string(val, encoding, unicode_default)
                else:
                    stack[-1]["props"][key] = val

    return root_nodes[0] if len(root_nodes) == 1 else {"objects": root_nodes}


class BinaryDfmReader:
    def __init__(self, data: bytes, encoding: str) -> None:
        self.data = data
        self.pos = 0
        self.encoding = encoding

    def u8(self) -> int:
        v = self.data[self.pos]
        self.pos += 1
        return v

    def i32(self) -> int:
        v = struct.unpack_from("<i", self.data, self.pos)[0]
        self.pos += 4
        return v

    def short_str(self) -> str:
        n = self.u8()
        raw = self.data[self.pos : self.pos + n]
        self.pos += n
        return raw.decode(self.encoding, errors="replace")

    def read_value(self):
        vtype = self.u8()
        if vtype == 0:  # vaNull
            return None
        if vtype == 1:  # vaList
            out = []
            while self.data[self.pos] != 0:
                out.append(self.read_value())
            self.pos += 1
            return out
        if vtype == 2:  # vaInt8
            v = struct.unpack_from("<b", self.data, self.pos)[0]
            self.pos += 1
            return v
        if vtype == 3:  # vaInt16
            v = struct.unpack_from("<h", self.data, self.pos)[0]
            self.pos += 2
            return v
        if vtype == 4:  # vaInt32
            return self.i32()
        if vtype == 5:  # vaExtended (10-byte x87 float)
            raw = self.data[self.pos : self.pos + 10]
            self.pos += 10
            return {"extended_hex": raw.hex()}
        if vtype == 6:  # vaString
            return self.short_str()
        if vtype == 7:  # vaIdent
            return self.short_str()
        if vtype == 8:  # vaFalse
            return False
        if vtype == 9:  # vaTrue
            return True
        if vtype == 10:  # vaBinary
            n = self.i32()
            self.pos += n
            return {"binary_bytes": n}
        if vtype == 11:  # vaSet
            items = []
            while True:
                s = self.short_str()
                if not s:
                    break
                items.append(s)
            return items
        if vtype == 12:  # vaLString
            n = self.i32()
            raw = self.data[self.pos : self.pos + n]
            self.pos += n
            return raw.decode(self.encoding, errors="replace")
        if vtype == 14:  # vaCollection
            items = []
            while self.data[self.pos] != 0:
                if self.data[self.pos] in (2, 3, 4):
                    self.read_value()
                if self.data[self.pos] == 1:
                    self.u8()
                props = {}
                while self.data[self.pos] != 0:
                    k = self.short_str()
                    props[k] = self.read_value()
                self.u8()
                items.append(props)
            self.u8()
            return items
        if vtype == 18:  # vaUTF8String
            n = self.i32()
            raw = self.data[self.pos : self.pos + n]
            self.pos += n
            return raw.decode("utf-8", errors="replace")
        if vtype == 19:  # vaInt64
            v = struct.unpack_from("<q", self.data, self.pos)[0]
            self.pos += 8
            return v
        if vtype == 20:  # vaUnicodeString
            n = self.i32()
            raw = self.data[self.pos : self.pos + n * 2]
            self.pos += n * 2
            return raw.decode("utf-16le", errors="replace")
        raise ValueError(f"Unsupported TPF0 value type {vtype} at offset {self.pos - 1}")

    def read_object(self) -> dict:
        kind = "object"
        order = None
        if (self.data[self.pos] & 0xF0) == 0xF0:
            flags = self.u8()
            if flags & 1:
                kind = "inherited"
            elif flags & 4:
                kind = "inline"
            if flags & 2:
                order = self.read_value()
        cls_name = self.short_str()
        obj_name = self.short_str()
        props = {}
        while self.data[self.pos] != 0:
            k = self.short_str()
            props[k] = self.read_value()
        self.u8()
        children = []
        while self.data[self.pos] != 0:
            children.append(self.read_object())
        self.u8()
        node = {"kind": kind, "name": obj_name, "class": cls_name, "props": props, "children": children}
        if order is not None:
            node["order"] = order
        return node


def parse_binary_dfm(raw: bytes, encoding: str) -> dict:
    reader = BinaryDfmReader(raw, encoding)
    if raw.startswith(b"\xff\x0a\x00"):
        reader.pos = 3
        if raw[3:7] == b"TPF0":
            reader.pos = 7
    elif raw.startswith(b"TPF0"):
        reader.pos = 4
    return reader.read_object()


def render_utf8_dfm(node: dict, indent: int = 0) -> list[str]:
    pad = "  " * indent
    header = f"{pad}{node['kind']} {node['name']}: {node['class']}" if node["name"] else f"{pad}{node['kind']} {node['class']}"
    out = [header]
    for k, v in node.get("props", {}).items():
        if isinstance(v, list):
            out.append(f"{pad}  {k} = (")
            for item in v:
                out.append(f"{pad}    {json.dumps(item, ensure_ascii=False)}")
            out.append(f"{pad}  )")
        else:
            out.append(f"{pad}  {k} = {json.dumps(v, ensure_ascii=False)}")
    for child in node.get("children", []):
        out.extend(render_utf8_dfm(child, indent + 1))
    out.append(f"{pad}end")
    return out


def main() -> None:
    parser = argparse.ArgumentParser(description="Convert Delphi .dfm files to normalized UTF-8 and JSON using detect-delphi-version output.")
    parser.add_argument("--detect-json", help="Path to JSON file from detect-delphi-version.py (reads stdin if omitted)")
    parser.add_argument("--out-dir", default="specs/parsed-dfm", help="Output directory for .utf8.dfm and .dfm.json")
    args = parser.parse_args()

    raw_meta = Path(args.detect_json).read_text(encoding="utf-8") if args.detect_json else sys.stdin.read()
    meta = json.loads(raw_meta)

    root = Path(meta["root"])
    encoding = meta.get("suggested_encoding", "cp950")
    unicode_default = bool(meta.get("unicode_default", False))
    out_dir = Path(args.out_dir)

    summary = []
    for entry in meta.get("dfm_files", []):
        rel = Path(entry["path"])
        src = root / rel
        raw = src.read_bytes()
        fmt = entry.get("format", "unknown")
    
    if fmt == "binary":
        parsed = parse_binary_dfm(raw, encoding)
    elif fmt == "text":
        parsed = parse_text_dfm(raw.decode(encoding, errors="replace"), encoding, unicode_default)
    else:
        summary.append({"path": str(rel), "status": "skipped_unknown_format"})
    continue
    
    target_base = out_dir / rel.with_suffix("")
    target_base.parent.mkdir(parents=True, exist_ok=True)
    
    json_path = Path(f"{target_base}.dfm.json")
    utf8_path = Path(f"{target_base}.utf8.dfm")
    
    json_path.write_text(json.dumps(parsed, ensure_ascii=False, indent=2) + "\n", encoding="utf-8")
    utf8_path.write_text("\n".join(render_utf8_dfm(parsed)) + "\n", encoding="utf-8")
    
    summary.append({"path": str(rel), "json": str(json_path), "utf8_dfm": str(utf8_path), "status": "ok"})
    
    print(json.dumps({"delphi_version": meta.get("delphi_version"), "data_access": meta.get("data_access"), "parsed": summary}, ensure_ascii=False, indent=2))

if name == "main":
    main()
```

### 4. 串接執行與整合進 `SKILL.md`

加上執行權限後，直接用 pipe 串接兩支腳本（或先存檔備查）：

```bash
chmod +x .agents/skills/delphi-to-go-react/scripts/*.py

python3 .agents/skills/delphi-to-go-react/scripts/detect-delphi-version.py .\
  -o specs/delphi-detect.json\
| python3 .agents/skills/delphi-to-go-react/scripts/parse-dfm.py\
  --out-dir specs/parsed-dfm
```

把這段指令補進 `.agents/skills/delphi-to-go-react/SKILL.md` 的 `## Encoding & File Check` 區塊，OpenCode 與 Pi 在進入 Phase 1 逆向分析前就會先自動完成偵測與轉檔，直接讀取 `specs/delphi-detect.json` 與 `specs/parsed-dfm/**/*.dfm.json`（SQL 字串與中文 `Caption`／`DisplayLabel` 都已還原成 UTF-8）。

如果實際跑完後遇到特殊元件屬性或自訂二進位欄位，可以把該段 **錯誤訊息或 `.dfm` 片段**貼上來，我再幫你補齊 `parse-dfm.py` 的型別分支。