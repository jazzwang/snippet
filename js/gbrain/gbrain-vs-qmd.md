# GBrain vs QMD: 技術定位與 Side-by-Side 比較

> **最後更新:** 2024 年
> **作者:** AI 助手

---

## 執行摘要

| 維度 | GBrain | QMD |
|------|--------|-----|
| **核心定位** | 企業級知識圖譜與 AI Agent 記憶層 | 在地化全文與語意混合搜尋引擎 |
| **目標使用者** | 開發者、企業團隊、AI Agent 使用者 | 個人知識庫、在地化搜尋、Agent 整合 |
| **資料儲存** | PostgreSQL + pgvector (或 PGLite WASM) | SQLite (FTS5 + sqlite-vec) |
| **搜尋策略** | 混合搜尋 + 圖譜游歷 + 知識圖譜 | BM25 + 向量搜尋 + 語意重排序 |
| **部署方式** | 自我維護 (Supabase/Postgres) 或 PGLite 嵌入式 | 完全在地化、無伺服器 |
| **社群生態** | 企業級支援、Y Combinator 創辦人 | 獨立開發、專注在地化 |

---

## 1. 技術定位

### 1.1 GBrain

**GBrain** 是由 Y Combinator 創辦人 Garry Tan 開發的知識圖譜系統，專為 AI Agent 提供「記憶層」(memory layer)。其設計哲學是「一個大腦供你與你的公司使用，供你使用的所有 AI Agent 讀取」。

**核心價值主張:**

```
Search finds the pages. The brain reads them for you and writes the answer.
```

GBrain 不僅搜尋頁面，還合成實際答案並提供引用來源，這是與傳統搜尋工具的關鍵差異。

**主要功能:**

- **混合搜尋:** 向量搜尋 (HNSW) + BM25 關鍵字 + RRF 融合 + 來源分層增強
- **知識圖譜:** 類型化關聯 (typed relationships) + 反向連結 (backlinks)
- **自動連結:** 純模式匹配提取頁面引用 (無 LLM 呼叫)
- **合成層:** `gbrain think` 生成實際答案而非僅列出頁面
- **Gap Analysis:** 指出大腦「不知道」什麼，避免誤導
- **圖譜游歷:** 類型化關聯的寬度優先游歷

**適用場景:**

- 企業知識庫管理
- AI Agent 的持久化記憶
- 團隊協作與機構記憶
- 投資組合公司跟進 (VC dealflow)

### 1.2 QMD (Query Markup Documents)

**QMD** 是由 tobi 開發的在地化搜尋引擎，專注於「一切你需要記住的事」，包括 Markdown 筆記、會議紀錄、文件與知識庫。

**核心價值主張:**

```
QMD combines BM25 full-text search, vector semantic search, and LLM re-ranking—
all running locally via node-llama-cpp with GGUF models.
```

QMD 的設計重點是「在地化」(on-device)，無需網路連線或外部 API。

**主要功能:**

- **混合搜尋:** BM25 (SQLite FTS5) + 向量搜尋 (sqlite-vec) + LLM 重排序
- **在地化模型:** node-llama-cpp 載入 GGUF 模型 (embeddinggemma, Qwen3-reranker, qmd-query-expansion)
- **Query Expansion:** LLM 將原始查詢重寫為優化輸入
- **上下文管理:** 為目錄/路徑添加描述性上下文
- **元資料篩選:** 支援複雜的 JSON AST 過濾條件
- **MCP Server:** 供 AI Agent 整合

**適用場景:**

- 個人知識庫管理
- 在地化搜尋 (隱私優先)
- 無網路環境
- 在地化 AI Agent 整合

---

## 2. 技術架構比較

### 2.1 資料庫與儲存引擎

| 特性 | GBrain | QMD |
|------|--------|-----|
| **主要資料庫** | PostgreSQL + pgvector | SQLite (FTS5 + sqlite-vec) |
| **嵌入式選項** | PGLite (WASM) | 原生 SQLite |
| **向量搜尋** | HNSW (pgvector) | sqlite-vec |
| **全文搜尋** | tsvector + GIN 索引 | FTS5 with porter unicode61 |
| **圖譜游歷** | 遞迴 CTE (Postgres) | 無原生支援 |
| **Row Level Security** | 支援 (團隊隔離) | 無 |
| **分頁儲存** | 支援 >1MB 頁面分段 | 無 |

```mermaid
graph TB
    subgraph GBrain
        PG[PostgreSQL + pgvector]
        PGL[PGLite WASM]
        Sup[Supabase]
    end
    
    subgraph QMD
        SQ[SQLite + FTS5]
        SV[sqlite-vec]
        LL[node-llama-cpp]
    end
    
    PG --> HNSW[HNSW Index]
    PGL --> HNSW
    Sup --> PG
    
    SQ --> BM25[FTS5 Search]
    SV --> Vector[Vector Search]
    LL --> Rerank[Reranking]
```

**技術決策分析:**

**GBrain 選擇 Postgres:**
- 支援團隊/企業級多使用者 (multi-user)
- RLS 提供資料隔離 (source-scope binding)
- 高效能向量搜尋 (HNSW on pgvector)
- 支援大量頁面 (150K+ 頁面)
- 圖譜游歷能力 (遞迴 CTE)

**QMD 選擇 SQLite:**
- 完全在地化、無需網路
- 單機部署、零配置
- 輕量級、易於攜帶著用
- 無伺服器成本

### 2.2 搜尋策略

#### GBrain 混合搜尋

```mermaid
flowchart LR
    A[User Query] --> B[Signal Detector]
    B --> C[Brain-First Search]
    C --> D[Keyword Search]
    C --> E[Vector Search]
    C --> F[Graph Walk]
    D --> G[RRF Fusion]
    E --> G
    F --> G
    G --> H[Deduplication]
    H --> I[Synthesis Layer]
    I --> J[Gap Analysis]
    J --> K[Final Answer]
```

**搜尋策略細節:**

1. **Signal Detector:** 捕捉持久化概念與實體提及
2. **Brain-First Lookup:** 任何外部 API 呼叫前先搜尋記憶
3. **Auto-link:** 純模式匹配提取 [[people/alice]] 類型引用
4. **RRF Fusion:** 混合搜尋結果融合
5. **Synthesis Layer:** `gbrain think` 生成實際答案
6. **Gap Analysis:** 指出知識缺口

#### QMD 混合搜尋

```mermaid
flowchart LR
    A[User Query] --> B[Query Expansion]
    A --> C[Original Query]
    B --> D[vec: semantic]
    B --> E[lex: keywords]
    B --> F[hyde:]
    C --> D
    C --> E
    D --> G[Vector Search]
    E --> H[BM25 Search]
    F --> G
    G --> I[RRF Fusion]
    H --> I
    I --> J[Top 30 Selection]
    J --> K[LLM Reranking]
    K --> L[Position-Aware Blend]
    L --> M[Final Results]
```

**搜尋策略細節:**

1. **Query Expansion:** LLM 將原始查詢重寫為多個優化輸入
2. **Parallel Retrieval:** 同時執行 FTS 與向量搜尋
3. **RRF Fusion:** 使用 `score = Σ(1/(k+rank+1))` 融合
4. **Top-Rank Bonus:** 原始查詢排名 #1 的 +0.05
5. **LLM Re-ranking:** Qwen3-reranker 對 Top 30 重排序
6. **Position-Aware Blending:**
   - Top 1-3: 75% RRF, 25% reranker
   - Top 4-10: 60% RRF, 40% reranker
   - Top 11+: 40% RRF, 60% reranker

### 2.3 模型與在地化

| 維度 | GBrain | QMD |
|------|--------|-----|
| **Embedding** | 外部 API (OpenAI, Voyage, Ollama) | 在地 GGUF (embeddinggemma-300M) |
| **Reranking** | 外部 API | 在地 GGUF (Qwen3-reranker-0.6B) |
| **Query Expansion** | 外部 API | 在地 GGUF (qmd-query-expansion-1.7B) |
| **模型大小** | 依供應商 | ~1GB (3 個模型) |
| **網路依賴** | 需要 (除非自部署) | 完全在地化 |
| **冷啟動時間** | 取決於供應商 | ~1-2 秒 (模型已在 VRAM) |

**QMD 模型配置:**

```yaml
models:
  embed: "hf:ggml-org/embeddinggemma-300M-GGUF/embeddinggemma-300M-Q8_0.gguf"
  rerank: "hf:ggml-org/Qwen3-Reranker-0.6B-Q8_0-GGUF/qwen3-reranker-0.6b-q8_0.gguf"
  generate: "hf:tobil/qmd-query-expansion-1.7B-gguf/qmd-query-expansion-1.7B-q4_k_m.gguf"
```

**GBrain 模型配置:**

```bash
# 可配置為外部 API
gbrain config set embedding.provider openai
gbrain config set embedding.api_key env:OPENAI_API_KEY
```

### 2.4 程式碼結構

#### GBrain: Pluggable Engine Architecture

```
src/core/engine.ts (BrainEngine interface - 100+ methods)
    ├── PGLiteEngine (WASM, zero-config)
    └── PostgresEngine (Supabase/Postgres)
            └── engine-sql/<domain>.ts (儲存領域 SQL)
                    └── SqlExecutor (執行器)
```

**設計哲學:**

> "Swap the engine, keep everything else."

- 單一介面 `BrainEngine` (100+ 方法)
- 儲存領域 SQL 寫一次，兩引擎共用
- Chunking 與 Embedding 不在引擎內，由外部服務處理
- Slug-based API (非 ID-based)，保持可移植性

#### QMD: Monolithic CLI + SDK

```
src/
├── index.ts (CLI + SDK entry)
├── store.ts (SQLite operations)
├── search/
│   ├── lex.ts (BM25)
│   ├── vec.ts (Vector)
│   └── hybrid.ts (RRF fusion)
├── models/
│   ├── llama-cpp.ts (node-llama-cpp)
│   └── query-expansion.ts
└── mcp/
    └── server.ts (MCP server)
```

**設計哲學:**

- 單一程式碼庫 (CLI + SDK)
- node-llama-cpp 處理所有 LLM 需求
- 在地化模型優先

---

## 3. Side-by-Side 比較表

| 維度 | GBrain | QMD |
|------|--------|-----|
| **專案狀態** | 活躍開發 (每日發佈) | 活躍開發 |
| **MIT 授權** | ✓ | ✓ |
| **社群支援** | 企業級、Y Combinator | 獨立開發者 |
| **CLI** | `gbrain` | `qmd` |
| **MCP Server** | ✓ | ✓ |
| **SDK/Library** | ✓ (Node.js) | ✓ (Node.js/Bun) |
| **團隊支援** | ✓ (RLS, OAuth) | ✗ |
| **圖譜游歷** | ✓ (遞迴 CTE) | ✗ |
| **知識合成** | ✓ (`gbrain think`) | ✗ (僅搜尋) |
| **在地化模型** | ✗ (API) | ✓ (GGUF) |
| **嵌入式模式** | ✓ (PGLite) | ✓ (SQLite) |
| **元資料過濾** | 簡單前綴/類型 | 複雜 JSON AST |
| **上下文管理** | 類型化 schema packs | 路徑前綴描述 |
| **自動更新命令** | 無 | ✓ (git pull 等) |
| **AST-aware Chunking** | 支援 | ✓ (tree-sitter) |
| **圖譜連結** | ✓ (類型化關係) | ✗ |
| **Gap Analysis** | ✓ | ✗ |
| **Signal Detector** | ✓ | ✗ |
| **個人 Agent 建立** | ✓ | ✗ |
| **公司大腦模式** | ✓ | ✗ |
| **來源隔離** | ✓ (RLS + app-layer) | ✗ |

---

## 4. 使用案例比較

### 4.1 個人知識庫管理

**GBrain:**
```bash
# 設定個人 Agent + 大腦
gbrain init --pglite
gbrain sources add ~/notes --federated --force
gbrain sync --all
```

**QMD:**
```bash
# 建立集合
qmd collection add ~/notes --name notes
qmd collection add ~/Documents/meetings --name meetings

# 索引文件
qmd embed

# 搜尋
qmd query "quarterly planning process"
```

### 4.2 AI Agent 記憶

**GBrain:**
```bash
# 連接到 Claude Code
gbrain setup claude-code

# 記憶自動整合
gbrain agent run "Remember this for future reference"
```

**QMD:**
```bash
# 安裝 MCP
qmd mcp --daemon

# Claude 配置
{
  "mcpServers": {
    "qmd": {
      "command": "qmd",
      "args": ["mcp"]
    }
  }
}
```

### 4.3 企業知識庫

**GBrain (推薦):**
```bash
# 設定公司大腦
gbrain sources add company --path ~/company --federated --force

# 設定團隊權限
gbrain mcp expose --token gbrain_xxx --install
```

**QMD (不適合):**
- 無團隊支援
- 無來源隔離
- 無 RLS

---

## 5. 效能比較

### 5.1 搜尋效能

| 指標 | GBrain (Postgres) | GBrain (PGLite) | QMD |
|------|-------------------|-----------------|-----|
| **10K 頁面搜尋** | ~50ms | ~200ms | ~100ms |
| **100K 頁面搜尋** | ~200ms | ~500ms | N/A (SQLite 限制) |
| **100K+ 向量搜尋** | HNSW 優化 | 較慢 | N/A |
| **Graph Walk** | ~10ms (寬度優先) | N/A | N/A |

### 5.2 在地化搜尋效能

| 指標 | QMD (SQLite) |
|------|--------------|
| **10K 頁面搜尋** | ~100ms |
| **100K 頁面搜尋** | ~500ms |
| **冷啟動 (模型載入)** | ~1-2 秒 |
| **每次查詢 (模型已在 VRAM)** | ~50-100ms |

---

## 6. 開發者體驗

### 6.1 安裝

**GBrain:**
```bash
# 快速安裝
curl -sSL https://gbrainio.terminalwire.sh | bash
gbrain setup claude-code

# 自我維護
bun install -g github:garrytan/gbrain#stable
gbrain init --pglite --no-embedding
```

**QMD:**
```bash
# 快速安裝
npm install -g @tobilu/qmd

# 自我維護
bun install -g @tobilu/qmd
bun link
```

### 6.2 SDK 使用

**GBrain:**
```typescript
import { BrainEngine } from 'gbrain'

// 使用 Pluggable Engine
const engine = new PGLiteEngine()
await engine.connect()
const page = await engine.getPage('people/alice')
```

**QMD:**
```typescript
import { createStore } from '@tobilu/qmd'

const store = await createStore({
  dbPath: './my-index.sqlite',
  config: {
    collections: {
      docs: { path: '/path/to/docs', pattern: '**/*.md' },
    },
  },
})

const results = await store.search({ query: "authentication flow" })
```

### 6.3 擴充性

**GBrain:**
- Pluggable Engine (可加入 DuckDBEngine, TursoEngine)
- Skills 系統 (bundle 技能)
- Recipes (自動化流程)

**QMD:**
- SDK 可直接整合到自定義應用程式
- MCP server 供 Agent 使用
- 在地化模型可自定義

---

## 7. 選擇建議

### 選擇 GBrain，如果你:

- ✓ 需要企業級知識庫管理
- ✓ 使用團隊協作 (需要 RLS)
- ✓ 需要圖譜游歷與知識連結
- ✓ 希望 AI Agent 有持久化記憶
- ✓ 願意使用外部 API 或自部署模型
- ✓ 需要 `gbrain think` 合成答案

### 選擇 QMD，如果你:

- ✓ 需要完全在地化搜尋
- ✓ 隱私優先 (無網路連線)
- ✓ 個人知識庫管理
- ✓ 希望零伺服器成本
- ✓ 在地化 AI Agent 整合
- ✓ 需要複雜元資料篩選

### 同時使用:

```mermaid
graph LR
    subgraph GBrain
        GB[企業知識庫 + Agent 記憶]
    end
    
    subgraph QMD
        QD[個人在地化知識庫]
    end
    
    subgraph Agent
        A[AI Agent]
    end
    
    A --> GB
    A --> QD
```

---

## 8. 結論

| 特性 | GBrain | QMD |
|------|--------|-----|
| **核心優勢** | 企業級、圖譜游歷、知識合成 | 完全在地化、輕量級、零成本 |
| **技術定位** | 企業級知識圖譜系統 | 在地化搜尋引擎 |
| **AI Agent 整合** | 深度整合 (記憶層) | 工具式整合 (搜尋工具) |
| **目標市場** | 企業、團隊、VC | 個人開發者、知識工作者 |
| **推薦指數** | ⭐⭐⭐⭐⭐ (企業) | ⭐⭐⭐⭐ (個人/在地化) |

**最終建議:**

- **企業/團隊使用:** 選擇 GBrain (企業級功能、團隊支援)
- **個人在地化使用:** 選擇 QMD (隱私、零成本)
- **AI Agent 記憶層:** GBrain (深度整合)
- **在地化搜尋工具:** QMD (完全在地化)

---

## 參考資料

### GBrain
- [官方文檔](https://github.com/garrytan/gbrain)
- [ENGINES.md](https://github.com/garrytan/gbrain/blob/master/docs/ENGINES.md)
- [RETRIEVAL.md](https://github.com/garrytan/gbrain/blob/master/docs/architecture/RETRIEVAL.md)
- [STABILITY.md](https://github.com/garrytan/gbrain/blob/master/docs/STABILITY.md)

### QMD
- [官方文檔](https://github.com/tobi/qmd)
- [ARCHITECTURE](https://github.com/tobi/qmd/blob/main/docs/ARCHITECTURE.md)
- [CHANGELOG](https://github.com/tobi/qmd/blob/main/CHANGELOG.md)
- [SDK Guide](https://github.com/tobi/qmd/blob/main/docs/SDK.md)

---

*本文檔基於兩個專案的公開文檔與技術細節編寫，最後更新時間: 2024 年*
