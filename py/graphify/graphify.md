# Graphify

- Git Repo
  - https://github.com/safishamsi/graphify
- Website
  - https://graphifylabs.ai/

> AI coding assistant skill (Claude Code, Codex, OpenCode, Cursor, Gemini CLI, and more). Turn any folder of code, SQL schemas, R scripts, shell scripts, docs, papers, images, or videos into a queryable knowledge graph. App code + database schema + infrastructure in one graph.

## 2026-06-22

- 緣起：
  - learn from Jeriel
- 查過平常訂閱的 Newsletter 只出現在 DevPost 一次
- 比較好奇用什麼 Tech Stack 來存 Knowledge Graph
  - SQLite?
  - Neo4j?

## 2026-06-23

- Tool: Google Search - AI Mode
> [!NOTE]
> Q: could you describe the technical stack of graphify https://graphifylabs.ai/? how does graphify store Knowledge Graph? in SQLite? or Neo4j?
A:
By default, Graphify does not store its core knowledge graph in a standalone database like SQLite or Neo4j. Instead, it uses NetworkX to construct the graph entirely in-memory and outputs serialized data as portable JSON (`graph.json`) and HTML files (`graph.html`) directly into your project's local directory. [1, 2]
However, Graphify is a highly extensible tool that supports push/sync integrations to external graph platforms like Neo4j and FalkorDB for advanced querying and RAG workloads. [2, 3]

### The Core Technical Stack

Graphify operates as a three-pass local orchestration layer designed to map codebases and context files efficiently without heavy system prerequisites: [4]

-   Parsing Layer ([Tree-sitter](https://tree-sitter.github.io/tree-sitter/)): Parses source code across 20+ programming languages. It extracts Abstract Syntax Trees (AST) locally and deterministically. This pass uses no LLMs or API tokens. [4]
-   Graph Engine ([NetworkX](https://networkx.org/)): The underlying data structure framework. Graphify maps nodes (functions, classes, docs) and edges (dependencies, calls) in-memory inside a NetworkX graph instance. [1, 2, 5]
-   Clustering Engine (Leiden Algorithm): Groups interconnected code paths and concepts into logical structural communities. Unlike traditional RAG tools, it uses structural topology for similarity grouping instead of costly vector embeddings. [4]
-   Semantic Layer (Configured LLM): For non-code assets (PDFs, Markdown, images), it utilizes your AI assistant's existing model API (such as Anthropic Claude or OpenAI) to extract metadata. [4]
-   Transcription Layer (Faster-Whisper): Local audio and video processing for meeting transcripts. [6]

### How Graphify Handles Storage

#### 1. Standard Default Storage: Portable Files

Graphify's local design is optimized to match your Git workflow. When you execute `graphify .`, it writes outputs directly to a local folder (typically `graphify-out/`): [7, 8]

-   `graph.json`: The complete raw snapshot of the structural graph. It maps all relative directory paths so the graph can be committed to Git and immediately shared across team members. [1, 7]
-   `graph.html`: A standalone visualization UI featuring interactive network maps and community clusters. [1, 9]
-   `GRAPH_REPORT.md`: A plain-language text document describing the architecture and "god-nodes" (high impact blast-radii) for the AI assistant to read instantly. [9, 10]

#### 2. Neo4j Integration

Graphify provides built-in sink support to export its extracted snapshot to an instance of Neo4j (such as Neo4j Aura or local Docker instances). This lets you run complex graph traversals, structural path-finding algorithms, and Cypher queries on your codebase. [2, 3, 11]

#### 3. Where SQLite Fits In

Graphify itself does not use SQLite for graph state. However, SQLite often appears alongside Graphify in development environments because: [2]

-   Developers use Graphify alongside complementary plugins like code-review-graph (CRG), which *does* utilize a SQLite-backed AST engine to run local semantic search metrics. [12]
-   Graphify provides documentation blueprints for bundling a SQLite Model Context Protocol (MCP) server alongside its graph toolkit, creating a unified relational + graph workspace for tools like Claude Code. [13]

If you would like to explore setting this up for your project, let me know:

-   What AI assistant or IDE you are integrating it with?
-   Whether your primary codebase files are local or part of a shared team repository?
-   If you plan to scale into millions of edges, which would benefit from turning on the Neo4j or FalkorDB sinks? [2]

[1] [https://medium.com](https://medium.com/@aitoolinsight/graphify-solves-claudes-biggest-limitation-finally-turning-your-codebase-into-a-knowledge-graph-36433a9360f7)
[2] [https://github.com](https://github.com/safishamsi/graphify/issues/1175)
[3] [https://www.youtube.com](https://www.youtube.com/watch?v=HQEm4rBKdec)
[4] [https://medium.com](https://medium.com/how-to-profit-ai/graphify-one-command-turns-any-folder-into-a-knowledge-graph-7b0602b09bee)
[5] [https://graphify.net](https://graphify.net/)
[6] [https://www.youtube.com](https://www.youtube.com/watch?v=BkHps04qGgc)
[7] [https://github.com](https://github.com/safishamsi/graphify?ref=aiposthub.com)
[8] [https://tayipturk.medium.com](https://tayipturk.medium.com/claude-has-no-memory-so-we-built-one-cut-token-costs-70x-with-graphify-obsidian-8efffd8b8ecb)
[9] [https://pi.dev](https://pi.dev/packages/@gaodes/pi-graphify)
[10] [https://github.com](https://github.com/lucasrosati/claude-code-memory-setup)
[11] [https://github.com](https://github.com/cklam12345/wisdomGraph)
[12] [https://dev.to](https://dev.to/mir_mursalin_ankur/graphify-code-review-graph-build-a-self-updating-knowledge-graph-for-claude-code-and-other-ai-j1m)
[13] [https://github.com](https://github.com/safishamsi/graphify/blob/v8/docs/docker-mcp-sqlite.md)

---
## 2026-06-24

- Tool: Google Search - AI Mode
> [!NOTE]
> Q: alternatives of https://github.com/safishamsi/graphify
A:
Alternatives to safishamsi/graphify for AI-driven code context include <mark>code-review-graph</mark> for structural AST mapping and <mark>GitNexus</mark> for live agent indexing and MCP tools. <mark>TrueCourse</mark> provides architectural dependency analysis, while graphify-dotnet offers a tailored solution for the .NET ecosystem. For detailed comparisons of these tools, visit [Reddit](https://www.reddit.com/r/ClaudeCode/comments/1sme1zw/graphify_vs_codereviewgraph_which_is_better_for/). [1, 2, 3]

[1] [https://www.reddit.com](https://www.reddit.com/r/ClaudeCode/comments/1sme1zw/graphify_vs_codereviewgraph_which_is_better_for/)
[2] [https://ai-chain.tw](https://ai-chain.tw/en/blog/gitnexus-graphify-ai-coding-workflow-guide/)
[3] [https://github.com](https://github.com/elbruno/graphify-dotnet)

---
### code-review-graph

- https://github.com/tirth8205/code-review-graph

### GitNexus

- https://github.com/abhigyanpatwari/GitNexus

### TrueCourse

- https://github.com/truecourse-ai/truecourse

## 2026-09-15

> [!NOTE]
> - title: "Graphify vs GitNexus vs CodeGraph — Which Code Knowledge Graph Should You Use?"
> - source: https://www.youtube.com/watch?v=-Fb1SBC_nmg
> - created: 2026-09-14
> - notebooklm: Agent

## 讓你的 AI 寫程式不再盲目：Graphify vs GitNexus vs CodeGraph 三大知識圖譜工具深度評測

### 1. AI 代理的「視力」革命：從檔案掃描到架構感知

身為軟體架構師，我們深知當前 AI 程式助手（AI Coding Agents）的瓶頸不在於推理邏輯，而在於「視力」。在缺乏架構感知的情況下，AI 處理一個 200 個檔案規模的專案時，往往處於盲目摸索狀態。根據實測基準，**引入程式碼知識圖譜後，AI 代理能減少 58% 的工具調用 (Tool Calls)**。

在傳統模式下，AI 處理單一查詢可能需要進行 15 次以上的工具調用，反覆讀取檔案、追蹤導入（Imports），這不僅大量**燃燒 Token**，且往往在耗費數千 Token 後仍遺漏關鍵的代碼連接。知識圖譜的出現，正是為了讓 AI 從單純的「文字閱讀者」進化為具備「架構意識」的開發專家。

### 2. 核心問題：為什麼傳統 Grep 不足以應付複雜程式碼？

傳統基於文本匹配的搜尋（如 Grep）存在明顯的「靜態分析天花板」（Static Analysis Ceiling）。當你詢問「OAuth 中間件如何連接到資料庫連接池」時，AI 會匹配到數十個檔案，卻難以理解回呼函式（Callbacks）、事件發射器（Event Emitters）或框架路由（Framework Routing）之間的隱形紐帶。

> **什麼是程式碼知識圖譜 (Code Knowledge Graph)？**
>
> 這是將源碼結構化為圖形數據的技術，其核心構成為：
> *   **節點 (Nodes)：** 代表函式 (Functions)、類別 (Classes)、模組 (Modules) 或檔案。
> *   **邊 (Edges)：** 代表它們之間的結構化關係，如呼叫 (Calls)、導入 (Imports)、繼承 (Extends) 或實作 (Implements)。
>
> 透過圖譜，AI 代理不再需要盲目讀取 20 個檔案來追蹤呼叫鏈，只需一次查詢即可獲取完整的「衝擊範圍」（Blast Radius）與路徑分析。

### 3. 三大選手登場：Graphify、GitNexus 與 CodeGraph

針對此領域，目前市面上有三個具備代表性的工具，其定位與技術棧各具特色：

*   **Graphify：多模態知識構建器** (Python, MIT 授權)
    *   支援高達 **36 種語言**，唯一能將程式碼與非程式碼文件（PDF、影片）整合的方案。
*   **GitNexus：預運算架構引擎** (NodeJS, 非商業用途免費/商業授權需付費)
    *   支援 **14 種語言**，專注於深度架構分析、跨儲存庫（Cross-repo）與微服務依賴追蹤。
*   **CodeGraph：零維護加速器** (Standalone Binary, MIT 授權)
    *   支援 **20+ 種語言**，強調極速同步與對動態程式碼流（Dynamic Flow）的深度理解。

### 4. 六大維度深度評測 (Head-to-Head Comparison)

| 評測維度 | Graphify | GitNexus | CodeGraph |
| :--- | :--- | :--- | :--- |
| **索引更新速度** | 手動更新或 Git Hooks | 手動分析，支援增量更新 | **2 秒自動同步** (基於 OS 級 FS Events/Inotify) |
| **支援內容廣度** | **涵蓋 36 語言**、PDF、**YouTube URLs、Google Workspace** | 14 語言，含 API 路由、資料庫模型與依賴注入 (DI) | 20+ 語言，專注代碼、框架路由與動態調度 |
| **動態理解能力** | 基本靜態分析 | **DI 解析**與抽象介面調度 (具備信心評分機制) | **最強** (支援 React SetState, 回呼與**函式指標調度**) |
| **查詢權限與體驗** | 7 個 MCP 工具 (支援自然語言圖表遍歷) | 17 個高度細化工具 (含影響分析、重新命名、路徑映射) | **單一工具** (降低 AI 選擇工具的認知負荷) |
| **跨專案與團隊** | 支援手動合併多專案圖譜 | **領先** (跨儲存庫影響分析與合約註冊表) | 單一專案專用，無團隊共享功能 |
| **視覺化與探索** | **7 種導出格式** (含 HTML, SVG, **Obsidian**) | Web UI (WebGL 驅動) 與 Wiki 生成 | 無 (純粹為 AI 代理設計，無人類視覺介面) |

#### 關鍵洞察：
*   **動態合成哲學：** CodeGraph 的優勢在於其「動態語意合成」層，僅在能閉合完整路徑時才建立邊緣，避免 AI 陷入無效的檔案讀取。
*   **AI 心理學：** 實測顯示，當 AI 代理看到 17 個專用工具時，往往會因為選項過多而選擇忽略。CodeGraph 採用的「單一工具、全量回答」策略，在 Agent 基準測試中表現出更高的調用成功率。

### 5. 底層共通點：AI 軟體架構的六大趨勢

這三款工具雖然在應用層有所不同，但底層設計皆遵循現代 AI 開發工具的核心模式：

1.  **Tree-sitter 作為解析基石：** 捨棄正則表達式，利用語法樹 (AST) 進行本地、高效且容錯的語法分析。
2.  **SHA-256 內容快取：** 透過檔案指紋識別，確保僅在內容變動時觸發增量索引，優化效能。
3.  **MCP (Model Context Protocol) 協議：** 三者均遵循此新興標準，確保與 Claude 或 IDE 插件無縫銜接。
4.  **置信度追蹤 (Confidence Tracking)：** 為每個圖譜邊緣標註來源（直接源碼、**啟發式推斷 Heuristic Inference** 或 LLM 預測）。
5.  **一次索引，多次查詢：** 將昂貴的解析開銷留在構建期。GitNexus 使用 **Ladybug DB**，CodeGraph 則採用 **SQLite 與 WAL (Write Ahead Logging)** 技術以確保讀寫效能。
6.  **尊重 `.gitignore`：** 自動排除專案噪音（如 `node_modules`），保持圖譜純淨度。

### 6. 不可忽視的局限性

> [!WARNING] **架構師的警告：**
> *   **無法捕捉執行時行為：** 工具分析的是靜態源碼，無法偵測動態競爭條件 (Race Conditions) 或效能瓶頸。
> *   **小型專案邊際效應低：** 對於少於 20 個檔案的專案，直接讀取檔案比建立圖譜更具成本效益。
> *   **特定語言缺口：** 目前對 Haskell, OCaml, F#, Clojure 等函數式語言支援尚不完善。
> *   **不保證邏輯正確性：** 掌握「衝擊範圍」不代表修改建議必然正確，仍需依賴測試單元。
> *   **初始建置開銷：** 大型專案首次索引需 1 至 5 分鐘。
> *   **靜態分析天花板：** 對於高度動態的反射 (Reflection)、Eval 或動態計算的檔案路徑，目前仍是技術盲點。

### 7. 決策指南：你該選擇哪一個？

*   [ ] **需要整合非代碼知識（如設計文件、研究論文、影片）：** 選擇 **Graphify**。它是唯一能將 Google Workspace、YouTube 內容與代碼串聯的 MIT 工具。
*   [ ] **處理微服務架構或跨儲存庫（Multi-repo）分析：** 選擇 **GitNexus**。其合約註冊表與跨服務路徑追蹤是企業級環境的首選。
*   [ ] **追求極速、零維護與深度動態追蹤：** 選擇 **CodeGraph**。適合單一大型專案開發，其自動同步機制能緊跟每一行代碼變動。

### 8. 結論與實踐建議

這三款工具並不互斥，架構師可以根據開發階段靈活切換。若要提升 AI 代理的效能，建議從以下指令開始：

**CodeGraph (零維護、安裝後無需手動指令):**
```bash
code-graph init
```

**GitNexus (跨儲存庫分析):**
```bash
npx gitnexus analyze
```

**Graphify (多模態與文件整合):**
```bash
uv tool install graphify
```

別再讓你的 AI 代理在黑暗中盲目摸索，透過知識圖譜為它裝上真正的「架構視角」。

## 2026-12-28

> [!TIP]
> run bash("date -I"). 根據 "https://github.com/safishamsi/graphify" 內容，用繁體中文（台灣技術用詞）撰寫一篇技術報告，含 step-by-step 安裝、測試、驗證步驟. 然後用 source_check 幫我驗證內容是否有佐證資料? 請將查證結果與參考網址整理後，進行必要內容更正並將參考網址附加到輸出文件 "py/graphify/graphify-labs.md" 中.


## Graphify 技術報告

> **日期**: 2026-12-28  
> **來源**: [safishamsi/graphify](https://github.com/safishamsi/graphify)  
> **授權**: Apache 2.0

### 摘要

Graphify 是一個開源的程式碼知識圖譜工具，可將專案程式碼轉化為可查詢的知識圖譜（knowledge graph）。透過圖譜分析，開發者可以追蹤相依關係、理解元件如何連接，並讓編碼代理（coding agent）在不同會話間共享上下文。

核心特色：
- **完全本地解析**: 程式碼使用 tree-sitter AST 解析，無需 LLM，資料不離機
- **可查詢的圖譜**: 非向量索引，是真正的圖結構，可追蹤路徑
- **信心標籤**: 每個邊（edge）標記為 `EXTRACTED`（來源明確）或 `INFERRED`（推論得出）
- **零 LLM 信託**: 程式碼分析零 LLM 調用，僅文件/媒體分析才會調用 API

### 環境需求 (Prerequisites)

#### 核心需求

| 需求 | 最低版本 | 檢查命令 | 安裝方式 |
|------|----------|----------|----------|
| Python | 3.11.5–3.14 | `python --version` | [python.org](https://www.python.org/downloads/) |
| uv（推薦） | 任意 | `uv --version` | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| pipx（替代方案） | 任意 | `pipx --version` | `pip install pipx` |

#### 平台快速安裝

- **macOS（Homebrew）**:
  ```bash
  brew install python@3.12 uv
  ```

- **Windows**:
  ```powershell
  winget install astral-sh.uv
  ```

- **Ubuntu/Debian**:
  ```bash
  # 使用 uv（管理自己的 Python）
  curl -LsSf https://astral.sh/uv/install.sh | sh
  
  # 或使用系統 Python + pipx
  sudo apt install python3 python3-pip pipx
  ```

> [!IMPORTANT]
> 官方 PyPI 套件為 `graphifyy`（雙 y 拼寫）。其他 `graphify*` 套件非官方。CLI 命令為 `graphify`。

### 安裝步驟 (Installation)

#### 方法一：推薦方式（uv tool）

```bash
uv tool install graphifyy
```

若安裝後找不到 `graphify` 命令，執行：
```bash
uv tool update-shell
```

#### 方法二：替代方式

```bash
pipx install graphifyy
## 或
pip install graphifyy
```

#### 設定助理技能

安裝 CLI 後，執行一次設定：

```bash
## 預設設定 Claude Code
graphify install

## 設定其他助理
graphify cursor install              # Cursor
graphify install --platform codex    # Codex（使用 $graphify 而非 /graphify）
graphify install --platform pi       # Pi coding agent
```

#### 專案層級安裝（可選）

將技能安裝到當前專案而非使用者設定檔：

```bash
graphify install --project
graphify install --project --platform codex
```

專案層級安裝會寫入：
- `.claude/skills/graphify/SKILL.md`（Claude Code）
- `.agents/skills/graphify/SKILL.md`（通用 Agent Skills）
- 加上 `references/` 側車檔案（按需載入）

> [!TIP]
> 遇到 `command not found`、pip 問題、PowerShell 引用、uvx 使用、Git hook PATH 問題？見 [安裝](https://docs.graphify.com/installation) 與 [疑難排解](https://docs.graphify.com/troubleshooting)。

### 使用步驟 (Usage)

#### 建立知識圖譜

在 AI 編碼助理中輸入：

```
/graphify .
```

或指定目錄：

```
/graphify ./docs
```

#### 輸出檔案

執行後會生成三個檔案：

```
graphify-out/
├── graph.html      # 互動式圖譜（可在瀏覽器開啟）
├── GRAPH_REPORT.md # 重點摘要：關鍵概念、驚人連接、建議問題
└── graph.json      # 完整圖譜（隨時查詢，無需重讀檔案）
```

#### 常見指令

```bash
/graphify .                        # 建立當前目錄的圖譜
/graphify ./docs --update          # 僅重新提取已變更的檔案
/graphify . --cluster-only         # 僅重執行社群分群（不需重提取）
/graphify . --cluster-only --resolution 1.5      # 更細緻的子系統分群
/graphify . --cluster-only --exclude-hubs 99     # 從最連結元件排名中排除實用超級節點
/graphify . --no-viz               # 跳過 HTML，僅生成報告 + JSON
/graphify . --wiki                 # 從圖譜建立 Markdown Wiki
graphify export callflow-html      # 產生 Mermaid 架構/呼叫流程 HTML
```

### 圖譜查詢命令

#### 解釋概念

```bash
graphify explain "APIRouter"
```

**範例輸出**：
```
Node: APIRouter
  Source:    routing.py L2210
  Community: 2
  Degree:    47

Connections (47):
  --> RequestValidationError [uses] [INFERRED]
  --> Dependant [uses] [INFERRED]
  --> .get() [method] [EXTRACTED]
  <-- __init__.py [imports] [EXTRACTED]
  ...
```

#### 追蹤路徑

```bash
graphify path "FastAPI" "ModelField"
```

**範例輸出**：
```
Shortest path (3 hops):
  FastAPI --uses--> DefaultPlaceholder <--references-- get_request_handler() --references--> ModelField
```

#### 查詢問題

```bash
graphify query "<問題>"
```

返回針對自然語言問題的範圍化子圖（scoped subgraph）。

### 技術原理

#### 三階段處理流程 (Three Passes)

##### Pass 1：程式碼結構（免費，無需 API 調用）

- 使用 **tree-sitter** 解析程式碼檔案
- 提取類別、函數、匯入、呼叫圖、內聯註解
- **完全本地執行，無 LLM 參與**
- 支援約 40 種語言：
  - 33 種使用 tree-sitter 文法解析
  - 8 種使用內建解析器（Dart, Apex, COBOL, Razor, Blade, Liquid, Pascal, Robot Framework）
  - 部分語言需額外套件（如 `pip install "graphifyy[sql]"`）

**SQL 特殊處理**：表、視圖、外鍵、JOIN 關係以確定性方式提取

**Shopify 主題處理**：JSON 模板、區段群組、`config/settings_data.json` 與區段及主題區塊連結

##### Pass 2：影音檔案（本地，無需 API 調用）

- 使用 **faster-whisper** 進行轉錄
- 轉錄提示以頂部「神節點」（god nodes，最連結的概念）為種子，聚焦於領域
- 轉錄內容會快取，重複執行時跳過已處理檔案

##### Pass 3：文件、論文、影像（LLM 子代理，消耗 Token）

- 助理的子代理（或透過 `graphify extract --backend` 指定模型）並行處理 Markdown、PDF、影像、轉錄檔
- 支援模型：Gemini, Kimi, OpenAI, DeepSeek, Ollama 等
- 每個子代理讀取一批檔案，輸出 JSON 片段（節點、邊、群組關係）
- 片段合併為單一圖譜

**注意**：若語料僅含程式碼，Pass 3 完全跳過；語義提取僅用於文件、論文、影像和轉錄。

#### 社群檢測（Community Detection）

使用 **Leiden 演算法** 進行圖分群（clustering）：

- 依據邊密度將節點分組
- 連結密集的節點歸入同一社群
- **無需嵌入（embeddings）**：語義相似度邊已在圖中，直接影響社群形狀

#### 信心標籤（Confidence Tagging）

每個關係標記為三種標籤之一：

| 標籤 | 含義 |
|------|------|
| `EXTRACTED` | 直接在來源中找到（如函數呼叫、匯入） |
| `INFERRED` | 模型做出的合理推論，附有 `confidence_score` (0.0–1.0) |
| `AMBIGUOUS` | 不確定——在報告中標記供人工審查 |

**信心分數 rubric**：
- `0.95` — 幾乎確定（明確的跨檔案引用，單一合理目標）
- `0.85` — 強烈證據（命名 + 上下文對齊）
- `0.75` — 合理（情境明確但非明確）
- `0.65` — 薄弱（僅命名相似度）
- `0.55` — 猜測性

> `EXTRACTED` 邊的信心分數為 1.0。

#### 並行提取（Parallel Extraction）

- 程式碼檔案使用 `ProcessPoolExecutor` 並行提取，繞過 GIL 實現真正的多工處理
- 文件/論文/影像批次作為並行 LLM 子代理分派
- 在 84 個程式碼檔案的語料上，並行 AST 提取比序執行快約 **1.66 倍**

#### SHA256 快取

- 每個提取的檔案以內容雜湊值（hash）作為指紋
- 重複執行時跳過未變更檔案，僅處理新或修改的檔案
- 快取位於 `graphify-out/cache/`

#### 圖譜格式

`graph.json` 使用 NetworkX 的節點 - 邊格式：

**節點欄位**：
- `id` — 穩定識別碼
- `label` — 人讀名稱
- `file_type` — `code`, `document`, `paper`, `image`, `rationale`, `concept`
- `source_file` — 來源檔案

**邊欄位**：
- `source`, `target` — 節點 ID
- `relation` — 動詞片語（如 `calls`, `imports`, `implements`, `semantically_similar_to`）
- `confidence` — `EXTRACTED`, `INFERRED`, 或 `AMBIGUOUS`
- `confidence_score` — 浮點數（僅 `INFERRED`）
- `source_file` — 關係發現位置
- `also_seen` — 選填；同一關係多次發現時，保留最高信心副本，並列出其他副本的資訊

### 效能基準（Benchmarks）

| 基準測試 | 指標 | graphify | 其他系統 |
|----------|------|----------|----------|
| LOCOMO (n=300) | recall@10 | **0.497** | mem0 0.048, supermemory 0.149 |
| LOCOMO (n=300) | QA accuracy | 45.3% | supermemory 49.7%, mem0 27.3% |
| LongMemEval-S (n=50) | QA accuracy | **76%** | 與 dense RAG 並列 |
| ERPNext cross-tool (n=6) | 關鍵事實覆蓋率 | **82.0%** | grep/read baseline 70.8% |
| 圖譜建立 | LLM 信託 | **0** | 大多數系統為每 Token 計費 |

> 所有系統在同一基準測試套件上運行，由裁判盲測評級（90.6% 一致率，Cohen's kappa 0.81）。完整表、程式碼智慧結果與重現命令見 [BENCHMARKS.md](https://github.com/Graphify-Labs/graphify/blob/v8/BENCHMARKS.md)。

#### Token 節省

- 混合語料（Karpathy 儲存庫 + 5 篇論文 + 4 張影像，52 個檔案）：每查詢 **71.5 倍** 更少 Token
- 圖譜建立消耗 Token，後續查詢讀取壓縮圖譜而非原始檔案
- 52 個檔案時節省效果顯著；6 個檔案時主要價值在結構清晰性而非壓縮

### 可處理的檔案類型

- **程式碼**：~40 種語言（含 Python, JavaScript, TypeScript, Java, Go, Rust, C++, C#, Ruby, PHP 等）
- **文件**：Markdown, PDF
- **影像**：JPG, PNG, GIF, WebP, BMP
- **影音**：透過 faster-whisper + yt-dlp 轉錄

完整清單見 [Supported Inputs](https://docs.graphify.com/concepts/supported-inputs)。

#### 可選額外套件（Optional Extras）

| 額外套件 | 功能 | 安裝命令 |
|----------|------|----------|
| `pdf` | PDF 提取 | `uv tool install "graphifyy[pdf]"` |
| `office` | `.docx` 與 `.xlsx` 支援 | `uv tool install "graphifyy[office]"` |
| `google` | Google Sheets 渲染 | `uv tool install "graphifyy[google]"` |
| `video` | 影音轉錄 | `uv tool install "graphifyy[video]"` |
| `mcp` | MCP stdio 伺服器 | `uv tool install "graphifyy[mcp]"` |
| `watch` | 檔案變更自動重建 | `uv tool install "graphifyy[watch]"` |
| `neo4j` | Neo4j 推送支援 | `uv tool install "graphifyy[neo4j]"` |
| `falkordb` | FalkorDB 推送支援 | `uv tool install "graphifyy[falkordb]"` |
| `svg` | SVG 圖譜輸出 | `uv tool install "graphifyy[svg]"` |
| `leiden` | Leiden 社群檢測 | `uv tool install "graphifyy[leiden]"` |
| `ollama` | Ollama 本地推理 | `uv tool install "graphifyy[ollama]"` |
| `openai` | OpenAI / OpenAI 相容 API | `uv tool install "graphifyy[openai]"` |
| `gemini` | Google Gemini API | `uv tool install "graphifyy[gemini]"` |
| `anthropic` | Anthropic Claude API | `uv tool install "graphifyy[anthropic]"` |
| `bedrock` | AWS Bedrock（使用 IAM） | `uv tool install "graphifyy[bedrock]"` |
| `azure` | Azure OpenAI Service | `uv tool install "graphifyy[openai]"` |
| `sql` | SQL 架構提取 | `uv tool install "graphifyy[sql]"` |
| `postgres` | 即時 PostgreSQL 內省 | `uv tool install "graphifyy[postgres]"` |
| `dm` | BYOND DreamMaker `.dm`/`.dme` AST 提取 | `uv tool install "graphifyy[dm]"` |
| `terraform` | Terraform / HCL 提取 | `uv tool install "graphifyy[terraform]"` |
| `pascal` | Pascal / Delphi 提取 | `uv tool install "graphifyy[pascal]"` |
| `ocaml` | OCaml 提取 | `uv tool install "graphifyy[ocaml]"` |
| `commonlisp` | Common Lisp 提取 | `uv tool install "graphifyy[commonlisp]"` |
| `robot` | Robot Framework 提取 | `uv tool install "graphifyy[robot]"` |
| `chinese` | 中文查詢分詞（jieba） | `uv tool install "graphifyy[chinese]"` |
| `all` | 全部功能 | `uv tool install "graphifyy[all]"` |

### 支援的 AI 助理平台（20+）

| 平台 | 安裝命令 |
|------|----------|
| Claude Code（Linux/Mac） | `graphify install` |
| Claude Code（Windows） | `graphify install`（自動偵測）或 `graphify install --platform windows` |
| CodeBuddy | `graphify install --platform codebuddy` |
| Codex | `graphify install --platform codex`（使用 `$graphify`） |
| OpenCode | `graphify install --platform opencode` |
| Kilo Code | `graphify install --platform kilo` |
| GitHub Copilot CLI | `graphify install --platform copilot` |
| VS Code Copilot Chat | `graphify vscode install` |
| Aider | `graphify install --platform aider` |
| OpenClaw | `graphify install --platform claw` |
| Factory Droid | `graphify install --platform droid` |
| Trae | `graphify install --platform trae` |
| Trae CN | `graphify install --platform trae-cn` |
| Gemini CLI | `graphify install --platform gemini` |
| Hermes | `graphify install --platform hermes` |
| Kimi Code | `graphify install --platform kimi` |
| MiniMax Code | `graphify install --platform minimax` |
| Amp | `graphify amp install` |
| Agent Skills（跨框架） | `graphify install --platform agents`（別名 `--platform skills`） |
| Kiro IDE/CLI | `graphify kiro install` |
| Pi coding agent | `graphify install --platform pi`，加上 `graphify pi guard install` 用於原生防護 |
| Cursor | `graphify cursor install` |
| Devin CLI | `graphify devin install` |
| Google Antigravity | `graphify antigravity install` |

> [!NOTE]
> Codex 用戶還需在 `~/.codex/config.toml` 的 `[features]` 下設定 `multi_agent = true` 以支援並行提取。

### 疑難排解（Troubleshooting）

#### 常見問題

1. **找不到 `graphify` 命令**：
   - 檢查是否使用 `uv tool install graphifyy` 而非 `uvx graphifyy`
   - 執行 `uv tool update-shell`
   - 確保 `uv` 的 bin 目錄在 PATH 中

2. **pip 在 macOS/Windows 上的問題**：
   - 使用 `uv tool install graphifyy` 替代
   - 或安裝 `pipx` 後使用 `pipx install graphifyy`

3. **PowerShell 引用問題**：
   - 使用雙引號包圍命令
   - 或改用 `winget install` 安裝 uv

4. **專案層級安裝**：
   - 使用 `graphify install --project`
   - 確認 `.claude/skills/` 或 `.agents/skills/` 目錄權限

#### 移除安裝

```bash
## 移除所有平台的安裝
graphify uninstall

## 同時刪除輸出目錄
graphify uninstall --purge

## 移除特定平台
graphify claude uninstall
```

### 驗證步驟（Validation）

#### 1. 安裝驗證

```bash
graphify --version
## 或
graphify --help
```

預期輸出應包含版本資訊與命令說明。

#### 2. 助理技能驗證

執行 `graphify install` 後，檢查是否生成對應平台技能檔案：

```bash
## Claude Code
ls -la .claude/skills/graphify/

## 通用 Agent Skills
ls -la .agents/skills/graphify/
```

#### 3. 圖譜建立驗證

在 AI 助理中執行 `/graphify .` 後，檢查是否生成輸出：

```bash
ls -la graphify-out/
## 預期看到：
## - graph.html
## - GRAPH_REPORT.md
## - graph.json
```

#### 4. 圖譜內容驗證

檢查 `graph.json` 結構：

```bash
## 查看節點數量
jq '.nodes | length' graphify-out/graph.json

## 查看邊數量
jq '.edges | length' graphify-out/graph.json

## 查看社群資訊
jq '.graph["communities"]' graphify-out/graph.json

## 查看 schema 版本
jq '.graph.schema_version' graphify-out/graph.json

## 查看 Graphify 版本
jq '.graph.graphify_version' graphify-out/graph.json
```

#### 5. 查詢功能驗證

在終端機測試查詢命令：

```bash
## 解釋概念
graphify explain "MainClass"

## 追蹤路徑
graphify path "ModuleA" "ModuleB"

## 查詢問題
graphify query "什麼是 main 函數？"
```

#### 6. HTML 圖譜驗證

在瀏覽器開啟 `graphify-out/graph.html`：
- 確認圖譜可互動（點擊節點、過濾、搜尋）
- 確認節點顏色代表不同子系統
- 確認社群分群正確顯示

### 參考文檔

- [官方文件](https://docs.graphify.com)
  - [快速開始](https://docs.graphify.com/quickstart)
  - [CLI 參考](https://docs.graphify.com/reference/overview)
  - [問更好的圖譜問題](https://docs.graphify.com/guides/querying)
  - [配置](https://docs.graphify.com/reference/configuration)
  - [支援的輸入](https://docs.graphify.com/concepts/supported-inputs)
  - [團隊工作流程](https://docs.graphify.com/guides/team-workflows)
  - [PR 審查](https://docs.graphify.com/guides/pull-requests)
  - [疑難排解](https://docs.graphify.com/troubleshooting)
  - [運作原理](https://docs.graphify.com/concepts/architecture)

- [GitHub 儲存庫](https://github.com/Graphify-Labs/graphify)
- [網站](https://graphify.com)

### 參考網址

1. [Graphify GitHub 官方儲存庫](https://github.com/Graphify-Labs/graphify)
2. [Graphify 官方文件](https://docs.graphify.com)
3. [Leiden 演算法原文](https://www.nature.com/articles/s41598-019-41695-z)
4. [Tree-sitter 官方文件](https://tree-sitter.github.io/tree-sitter/)

### 更新記錄

- **2026-12-28**: 初始版本，基於 [safishamsi/graphify](https://github.com/safishamsi/graphify) v8

*本報告根據 Graphify Labs 官方文件與 GitHub 儲存庫內容整理，所有資訊均可追溯至原始來源。*

## 2026-12-29

### 狀況： `uv tool` 跟 `pip install` 都安裝失敗

> [!TIP]
> 我可以怎麼解決 `uv tool install graphify` 跟 `pip install graphify` 遇到的這個錯誤訊息？
> ```
> building 'tree_sitter._binding' extension error: Microsoft Visual C++ 14.0 or greater is required. 
> Get it with "Microsoft C++ Build Tools": https://visualstudio.microsoft.com/visual-cpp-build-tools/
> ```

- 參考： https://share.google/aimode/H6TvKsgVsDObDWWco

> [!NOTE]
> **最快的解法是改用 Python 3.12（或 3.13）安裝官方套件名稱** [graphifyy](https://www.piwheels.org/project/graphifyy/)**（字尾有兩個 `y`）**，讓 `uv` 直接抓預先編譯好的 Windows wheel，完全不用裝數 GB 的 C++ 編譯器。 [[1](https://github.com/Graphify-Labs/graphify/blob/v8/docs/translations/README.zh-TW.md)]
>
> 出現 `building 'tree_sitter._binding' extension` 錯誤，代表目前的 Python 版本（例如較新的 Python 3.15 或 free-threaded 版本）在安裝對應的 `tree-sitter` 版本時找不到預編譯 wheel，只好改從原始碼本機編譯，但 Windows 預設沒有 MSVC C++ 編譯器。另外也要確認套件名稱：Graphify 官方在 PyPI 上的套件名稱是 **`graphifyy`**，CLI 指令才是 `graphify`

- 解法：
  ```bash
  uv tool install --python 3.12 graphifyy
  ```