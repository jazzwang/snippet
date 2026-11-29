# QMD - 本地化文件搜尋引擎技術報告

**報告日期**: 2026-11-29  
**倉庫**: [https://github.com/tobi/qmd](https://github.com/tobi/qmd)  
**MIT 授權**

## 執行摘要

QMD 是一個在裝置上運作的本地化搜尋引擎，專門用於管理您的筆記、會議紀錄、文件與知識庫。它結合了 BM25 全文字搜尋、向量語意搜尋以及 LLM 重新排序技術，所有運算皆透過 Node.js 的 node-llama-cpp 庫以 GGUF 模型在本地執行，無需將資料傳送到雲端。

QMD 採用混合搜尋策略，透過查詢擴增（Query Expansion）、Reciprocal Rank Fusion (RRF) 融合技術以及位置感知混合（Position-Aware Blending）實現最佳搜尋結果。

```mermaid
flowchart LR
  Q[使用者查詢] --> QEXP[查詢擴增]
  Q --> ORIG[原始查詢 ×2 權重]
  QEXP --> LEX[詞彙型查詢]
  QEXP --> HYDE[HyDE]
  QEXP --> VEC[向量型查詢]
  ORIG --> LEX
  ORIG --> VEC
  LEX --> BM25[BM25 搜尋]
  VEC --> VSEARCH[向量搜尋]
  BM25 --> RRF[RRF 融合]
  VSEARCH --> RRF
  RRF --> CAND[候選清單 Top 30]
  CAND --> RRERANK[LLM 重新排序]
  RRERANK --> BLEND[位置感知混合]
  BLEND --> RESULT[最終排序結果]
```

## 系統需求

### 基本環境

| 項目 | 版本需求 |
|------|----------|
| **作業系統** | macOS / Linux / Windows |
| **Node.js** | >= 22 |
| **Bun** | >= 1.0.0 |

**macOS 特別要求**: 需要 Homebrew SQLite 以支援擴充功能
```bash
brew install sqlite
```

### 預設 GGUF 模型

QMD 使用三個本地 GGUF 模型（首次使用時自動下載）：

| 模型 | 用途 | 大小 |
|------|------|------|
| `embeddinggemma-300M-Q8_0` | 向量嵌入（預設） | ~300MB |
| `qwen3-reranker-0.6b-q8_0` | 重新排序 | ~640MB |
| `qmd-query-expansion-1.7B-q4_k_m` | 查詢擴增（微調版） | ~1.1GB |

模型下載自 HuggingFace 並快取於 `~/.cache/qmd/models/`。

### 自訂嵌入模型

可透過 `QMD_EMBED_MODEL` 環境變數覆寫預設嵌入模型，適用於多語言語料庫（如中文、日文、韓文）：

```bash
# 使用 Qwen3-Embedding-0.6B 支援更好的多語言 (CJK) 支援
export QMD_EMBED_MODEL="hf:Qwen/Qwen3-Embedding-0.6B-GGUF/Qwen3-Embedding-0.6B-Q8_0.gguf"

# 更改模型後，重新嵌入所有集合
qmd embed -f
```

## 步驟一：安裝

### 方法一：全球安裝（推薦）

使用 npm 或 Bun 進行全球安裝：

```bash
# 使用 npm
npm install -g @tobilu/qmd

# 或使用 Bun
bun install -g @tobilu/qmd
```

### 方法二：直接使用 npx/bunx

無需全球安裝，直接使用：

```bash
npx @tobilu/qmd ...
bunx @tobilu/qmd ...
```

### 方法三：開發環境安裝

從 Git 倉庫克隆並進行開發：

```bash
git clone https://github.com/tobi/qmd
cd qmd
bun install
bun link

# Linux 上需要 C++ runtime
# 使用 nix develop 提供 Bun llama backend 所需的 runtime
nix develop
```

## 步驟二：初始化與配置

### 創建集合

創建新的搜尋集合來索引您的文件：

```bash
# 從目前目錄創建集合
qmd collection add . --name myproject

# 指定路徑和自訂 glob 模式
qmd collection add ~/Documents/notes --name notes --mask "**/*.md"

# 使用多個模式（並集）
qmd collection add ~/notes --name notes --mask "sources/**/*.md,*.txt"

# 列出所有集合
qmd collection list
```

### 配置 index.yml

QMD 的集合和上下文設定皆讀寫自單一 YAML 配置文件：

**預設位置**: `~/.config/qmd/index.yml`

```yaml
# ~/.config/qmd/index.yml

# 應用於所有集合的上下文
global_context: "我的知識庫"

# 編輯器連結模板
editor_uri: "vscode://file{path}:{line}:{col}"

# 自訂 GGUF 模型（可選，省略則使用預設）
models:
  embed: "hf:ggml-org/embeddinggemma-300M-GGUF/embeddinggemma-300M-Q8_0.gguf"
  rerank: "hf:ggml-org/Qwen3-Reranker-0.6B-Q8_0-GGUF/qwen3-reranker-0.6b-q8_0.gguf"
  generate: "hf:tobil/qmd-query-expansion-1.7B-gguf/qmd-query-expansion-1.7B-q4_k_m.gguf"

# 每個集合的條目
collections:
  notes:
    path: /Users/me/notes        # 絕對路徑（必需）
    pattern: "**/*.md"           # glob 模式（預設：**/*.md）
    ignore:                      # 排除的 glob 模式
      - "Archive/**"
      - "**/drafts/**"
    update: "git pull --rebase"  # 更新前的命令
    includeByDefault: true       # 預設包含在查詢中
    context:                     # 路徑前綴 → 描述
      "/": "個人筆記和想法"
      "/work": "工作相關筆記"
```

### 設定上下文

上下文為集合和路徑添加描述性元數據，幫助搜尋理解內容：

```bash
# 為集合添加上下文（使用 qmd:// 虛擬路徑）
qmd context add qmd://notes "個人筆記和想法"
qmd context add qmd://docs/api "API 參考文檔"

# 從集合目錄內添加上下文
cd ~/notes && qmd context add "個人筆記和想法"
cd ~/notes/work && qmd context add "工作相關筆記"

# 添加全域上下文（適用於所有集合）
qmd context add / "我的專案知識庫"

# 列出所有上下文
qmd context list

# 移除上下文
qmd context rm qmd://notes/old
```

### 信任本地配置

在專案目錄中，QMD 會自動採用 `.qmd/index.yml`，但以下三個欄位需要手動批准才能使用：

- `update` 命令
- `collections.*.path` 指向專案目錄外
- 自訂模型 URI（非預設 GGUF）

```bash
# 審查並批准專案的配置欄位
qmd trust

# 查看所有批准的專案配置
qmd trust list

# 撤銷專案的批准
qmd trust revoke
```

## 步驟三：索引與嵌入

### 生成向量嵌入

為所有已索引的文件生成向量嵌入：

```bash
# 嵌入所有索引文件（預設 900 tokens/區塊，15% 重疊）
qmd embed

# 強制重新嵌入所有文件
qmd embed -f

# 啟用 AST 感知區塊化用於程式碼文件
qmd embed --chunk-strategy auto

# 控制大語料庫的記憶體使用
qmd embed --max-docs-per-batch 50   # 每個嵌入批次上限文件數
qmd embed --max-batch-mb 64         # 批次大小 MB 上限
```

**AST 感知區塊化** (`--chunk-strategy auto`) 使用 tree-sitter 在函數、類別和 import 邊界處區塊化程式碼文件，而非任意的文字位置，產生更高品質的區塊和更好的搜尋結果。

### 重新索引集合

```bash
# 重新索引所有集合
qmd update

# 顯示索引狀態和帶有上下文的集合
qmd status
```

如果集合配置了更新命令（如 `git pull`），該命令會在重新索引前運行。

## 步驟四：測試與驗證

### 基本搜尋測試

#### 1. 全文字搜尋（快速，基於關鍵字）

```bash
qmd search "authentication flow"
```

#### 2. 向量搜尋（語意相似度）

```bash
qmd vsearch "how to login"
```

#### 3. 混合搜尋（最佳品質）

```bash
qmd query "user authentication"
```

### 驗證搜尋結果

#### 檢查搜尋選項

```bash
# 限制結果數量
qmd query -n 10 "API design patterns"

# 輸出為 Markdown 供 LLM 上下文使用
qmd search --md --full "error handling"

# JSON 輸出用於編程
qmd query --json "quarterly reports"

# 檢查每個結果的評分細節
qmd query --json --explain "quarterly reports"

# 使用不同的索引
qmd --index work search "quarterly reports"
```

#### 檢查評分解釋

使用 `--explain` 旗標可查看每個結果的評分分解：

```json
{
  "docid": "#6c90f0",
  "score": 0.89,
  "file": "qmd://qmd/README.md",
  "explain": {
    "ftsScores": [0.892, 0.907],
    "vectorScores": [0.540, 0.484],
    "rrf": {
      "rank": 1,
      "weight": 0.75,
      "baseScore": 0.123,
      "topRankBonus": 0.05,
      "totalScore": 0.173,
      "contributions": [
        { "source": "fts", "queryType": "original", "rank": 1, "weight": 2, "backendScore": 0.892 }
      ]
    }
  }
}
```

### 診斷與健康檢查

#### 使用 qmd doctor

診斷安裝狀態（runtime、sqlite-vec、嵌入指紋、GPU 探針）：

```bash
qmd doctor
```

#### 查看索引健康

```bash
qmd status
```

### 元數據過濾測試

#### 查看集合元數據

```bash
# 查看集合使用的元數據鍵
qmd collection metadata notes

# 查看特定鍵的詳細資訊
qmd collection metadata notes --match '{"field":"key","operator":"eq","value":"topics"}'

# 查看特定鍵的特定值
qmd collection metadata notes --match '{"field":"value","operator":"eq","value":"docs-team"}'
```

#### 測試元數據過濾

```bash
# 單一條件
qmd search "authentication" \
  --filter '{"field":"status","operator":"eq","value":"published"}'

# 複合條件
qmd query "dependency injection" --filter '{
  "operator": "and",
  "operands": [
    { "field": "topics", "operator": "all", "value": ["typescript", "programming"] },
    { "field": "status", "operator": "nin", "value": ["draft", "archived"] },
    { "operator": "or", "operands": [
      { "field": "priority", "operator": "gte", "value": 3 },
      { "field": "reviewed", "operator": "eq", "value": true }
    ] }
  ]
}'
```

### 基準測試

使用測試語料庫運行基準測試：

```bash
# 從 Git 檢查點運行
# 一次設定（將倉庫的測試語料庫索引到其自訂集合）
qmd collection add test/eval-docs --name eval-docs
qmd embed -c eval-docs

# 運行基準測試（表格輸出）
qmd bench src/bench/fixtures/example.json

# JSON 輸出用於編程分析
qmd bench src/bench/fixtures/example.json --json
```

**評分解釋**: `1.00` = 完美（所有預期文件在頂部結果中），`0.00` = 完全錯過。

| 後端 | 測試內容 | 需要 LLM |
|------|----------|----------|
| `bm25` | 關鍵字搜尋（FTS5） | 否 |
| `vector` | 語意相似度 | 是（嵌入模型） |
| `hybrid` | BM25 + 向量融合（無重新排序） | 是（嵌入模型） |
| `full` | 完整流程含 LLM 重新排序 | 是（所有三個模型） |

## 步驟五：進階功能驗證

### 遠端嵌入模型

使用 OpenAI 相容的遠端嵌入服務：

```yaml
# 在 index.yml 中配置
models:
  embed: "http://localhost:1234/v1#my-embedding-model"
  embedOptions:
    dimensions: 768
    revision: "deployment-v1"
    apiKeyEnv: EMBEDDING_KEY
```

```bash
# 使用遠端嵌入（無需本地嵌入模型）
qmd update
qmd embed
qmd query 'vec: your semantic query' --no-rerank
```

### 遠端重新排序（TypeSafe System One）

使用 TypeSafe 的遠端重新排序服務：

```yaml
models:
  rerank: "typesafe:jev-latest"
  rerankOptions:
    revision: "deployment-v1"
    apiKeyEnv: TYPESAFE_API_KEY
```

### 集合過濾

```bash
# 單個集合
qmd search "auth" -c notes

# 多個集合（或關係）
qmd search "auth" -c notes -c docs

# 無 -c 旗標時，搜尋所有預設包含的集合
```

### 多文件檢索

```bash
# 使用 glob 模式
qmd multi-get "journals/2025-05*.md"

# 使用逗號分隔列表
qmd multi-get "doc1.md, doc2.md, #abc123"

# 限制文件大小
qmd multi-get "docs/*.md" --max-bytes 20480

# 輸出為 JSON
qmd multi-get "docs/*.md" --json
```

### 獲取文件

```bash
# 通過路徑獲取文件
qmd get notes/meeting.md

# 通過 docid 獲取（搜尋結果中顯示）
qmd get "#abc123"

# 指定行範圍
qmd get notes/meeting.md:50 -l 100

# 讀取從第 120 行開始的 40 行
qmd get notes/meeting.md:120:40

# 禁用行號
qmd get notes/meeting.md --no-line-numbers
```

## 步驟六：MCP 伺服器配置

### 命令行工具

雖然 QMD 在 CLI 上運作良好，但也暴露了 MCP（Model Context Protocol）伺服器供更緊密的整合。

**暴露的工具**:

| 工具 | 描述 |
|------|------|
| `query` | 使用類型化子查詢 (`lex`/`vec`/`hyde`) 搜尋，透過 RRF + 重新排序合併 |
| `get` | 通過路徑或 docid（含模糊匹配建議）檢索文件 |
| `multi_get` | 透過 glob 模式、逗號分隔列表或 docids 批量檢索 |
| `status` | 索引健康和集合資訊，包括每個集合的頂部元數據鍵 |
| `metadata` | 發現元數據鍵、類型和計數以進行過濾 |

### Claude Desktop 配置

**macOS** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "qmd": {
      "command": "qmd",
      "args": ["mcp"]
    }
  }
}
```

### Claude Code

**推薦**：安裝插件

```bash
claude plugin marketplace add tobi/qmd
claude plugin install qmd@qmd
```

**或手動配置** (`~/.claude/settings.json`):

```json
{
  "mcpServers": {
    "qmd": {
      "command": "qmd",
      "args": ["mcp"]
    }
  }
}
```

### HTTP 傳輸

預設情況下，QMD 的 MCP 伺服器使用 stdio（作為每個客戶端的子進程啟動）。使用 HTTP 傳輸可獲得共享的長存活伺服器，避免重複載入模型：

```bash
# 前景（Ctrl-C 停止）
qmd mcp --http                    # localhost:8181
qmd mcp --http --port 8080        # 自訂端口
qmd mcp --http --host 0.0.0.0     # 綁定所有介面

# 背景守護進程
qmd mcp --http --daemon           # 啟動，將 PID 寫入 ~/.cache/qmd/mcp.pid
qmd mcp stop                      # 通過 PID 文件停止
qmd status                        # 顯示 "MCP: running (PID ...)"
```

MCP 關閉允許活躍請求有 5 秒的寬限期。超時後取消請求；獨立伺服器在仍有工作時返回非零退出碼。

## 步驟七：SDK 使用

將 QMD 作為庫在您的 Node.js 或 Bun 應用程式中使用。

### 安裝

```bash
npm install @tobilu/qmd
```

### 快速開始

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
console.log(results.map(r => `${r.title} (${Math.round(r.score * 100)}%)`))

await store.close()
```

### 商店創建

`createStore()` 接受三種模式：

```typescript
// 1. 內聯配置 - 除 DB 外不需要文件
const store = await createStore({
  dbPath: './index.sqlite',
  config: {
    collections: {
      docs: { path: '/path/to/docs', pattern: '**/*.md' },
      notes: { path: '/path/to/notes' },
    },
  },
})

// 2. YAML 配置文件 - 在文件中定義集合
const store2 = await createStore({
  dbPath: './index.sqlite',
  configPath: './qmd.yml',
})

// 3. 僅 DB - 重新打開先前配置的商店
const store3 = await createStore({ dbPath: './index.sqlite' })
```

### SDK 搜尋

```typescript
// 簡單查詢 - 透過 LLM 自動擴展，然後 BM25 + 向量 + 重新排序
const results = await store.search({ query: "authentication flow" })

// 帶選項
const results2 = await store.search({
  query: "rate limiting",
  intent: "API throttling and abuse prevention",
  collection: "docs",
  limit: 5,
  minScore: 0.3,
  explain: true,
})

// 預擴展查詢 - 跳過自動擴展，控制每個子查詢
const results3 = await store.search({
  queries: [
    { type: 'lex', query: '"connection pool" timeout -redis' },
    { type: 'vec', query: 'why do database connections time out under load' },
  ],
  collections: ["docs", "notes"],
})

// 跳過重新排序以獲得更快的結果
const fast = await store.search({ query: "auth", rerank: false })

// 元數據過濾
const published = await store.search({
  query: "authentication flow",
  filter: {
    operator: "and",
    operands: [
      { field: "topics", operator: "all", value: ["typescript"] },
      { field: "status", operator: "ne", value: "draft" },
    ],
  },
})
```

### 索引維護

```typescript
// 通過掃描文件系統重新索引集合
const result = await store.update({
  collections: ["docs"],  // 可選 - 預設為所有
  onProgress: ({ collection, file, current, total }) => {
    console.log(`[${collection}] ${current}/${total} ${file}`)
  },
})

// 生成向量嵌入
const embedResult = await store.embed({
  force: false,           // true 重新嵌入所有內容
  chunkStrategy: "auto",  // "regex"（預設）或 "auto"（程式碼文件的 AST）
  onProgress: ({ current, total, collection }) => {
    console.log(`Embedding ${current}/${total}`)
  },
})
```

## 搜尋架構

### 搜尋後端

| 後端 | 原始評分 | 轉換 | 範圍 |
|------|----------|------|------|
| **FTS (BM25)** | SQLite FTS5 BM25 | `Math.abs(score)` | 0 到 ~25+ |
| **向量** | 餘弦距離 | `1 / (1 + distance)` | 0.0 到 1.0 |
| **重新排序器** | LLM 0-10 評分 | `score / 10` | 0.0 到 1.0 |

### 融合策略

`query` 命令使用 **Reciprocal Rank Fusion (RRF)** 與位置感知混合：

1. **查詢擴增**: 原始查詢（×2 權重）+ 1 個 LLM 變體
2. **並行檢索**: 每個查詢搜尋 FTS 和向量索引
3. **RRF 融合**: 使用 `score = Σ(1/(k+rank+1))` 合併所有結果列表（k=60）
4. **頂部排名獎勵**: 在任一列表中排名 #1 的文件獲 +0.05，#2-3 獲 +0.02
5. **Top-K 選擇**: 取 Top 30 候選者進行重新排序
6. **重新排序**: LLM 評分每個文件（是/否 + logprobs 信心）
7. **位置感知混合**:
   - RRF 排名 1-3: 75% 檢索，25% 重新排序器（保留精確匹配）
   - RRF 排名 4-10: 60% 檢索，40% 重新排序器
   - RRF 排名 11+: 40% 檢索，60% 重新排序器（更信任重新排序器）

**為什麼採用此方法**: 純 RRF 可能在擴展查詢不匹配時稀釋精確匹配。頂部排名獎勵保留對原始查詢評分 #1 的文件。位置感知混合防止重新排序器破壞高信心檢索結果。

### 評分解讀

| 評分 | 含義 |
|------|------|
| 0.8 - 1.0 | 高度相關 |
| 0.5 - 0.8 | 中度相關 |
| 0.2 - 0.5 |  somewhat 相關 |
| 0.0 - 0.2 | 低相關 |

## 環境變數

| 變數 | 預設 | 描述 |
|------|------|------|
| `XDG_CACHE_HOME` | `~/.cache` | 快取目錄位置 |
| `XDG_CONFIG_HOME` | `~/.config` | 配置目錄位置（`index.yml` 所在處） |
| `QMD_CONFIG_DIR` | unset | 覆寫配置目錄（優於 `XDG_CONFIG_HOME`） |
| `QMD_LLAMA_GPU` | `auto` | 強制 llama.cpp GPU 後端（metal、vulkan、cuda）或禁用 GPU |
| `QMD_FORCE_CPU` | unset | 設為 `1`/`true` 在 CUDA/Vulkan/Metal 探測前強制 CPU 模式 |
| `QMD_EMBED_PARALLELISM` | automatic | 覆蓋嵌入/重新排序上下文並行度（1-8） |

## 數據存儲

索引存儲於: `~/.cache/qmd/index.sqlite`

### 架構

```sql
collections            -- 已索引目錄，含名稱和 glob 模式
path_contexts          -- 上下文描述（按虛擬路徑 qmd://...）
documents              -- Markdown 內容，含元數據和 docid（6 字元 hash）
documents_fts          -- FTS5 全文字索引
content_vectors        -- 嵌入區塊（hash, seq, pos, 每個 900 tokens）
vector_collection_ids  -- 每集合名稱的整數 id（向量分區鍵）
vector_rows            -- 向量 rowid 到 (hash, seq, collection_id)
vectors_by_collection  -- sqlite-vec 向量索引，每個區塊和集合一列
llm_cache              -- LLM 回應快取（查詢擴增，重新排序評分）
```

## 故障排除

### 常見問題

#### 1. 嵌入失敗

```bash
# 檢查 GPU 是否可用
qmd doctor

# 強制 CPU 模式
QMD_FORCE_CPU=1 qmd embed

# 查看錯誤詳情
qmd doctor --verbose
```

#### 2. 搜尋結果不理想

- 確保已運行 `qmd embed`
- 檢查元數據配置
- 嘗試使用 `--explain` 查看評分分解
- 考慮調整 `--min-score` 閾值

#### 3. 記憶體不足

```bash
# 限制嵌入批次大小
qmd embed --max-docs-per-batch 50 --max-batch-mb 64

# 禁用 GPU
QMD_FORCE_CPU=1
```

#### 4. 集合未更新

```bash
# 強制重新索引
qmd update

# 檢查配置
qmd collection show <collection-name>
```

## 性能最佳化

### 1. 使用遠端嵌入（無需載入嵌入模型）

```bash
qmd query 'vec: semantic query' --no-rerank
```

### 2. 跳過重新排序（CPU 上更快）

```bash
qmd query --no-rerank
```

### 3. 限制結果數量

```bash
qmd query -n 10 "query"
```

### 4. 使用元數據過濾減少搜尋空間

```bash
qmd query "query" --filter '{"field":"status","operator":"eq","value":"published"}'
```

## 安全考量

### 信任模型

1. **專案本地配置**: 需要手動批准才能使用超出專案的配置
2. **MCP 認證**: 遠端請求需要適當的認證
3. **模型下載**: 從 HuggingFace 下載，但僅在本地執行

### 遠端端點安全

- 使用 HTTPS 保護遠端嵌入服務
- 為遠端重新排序設定 `TYPESAFE_API_KEY` 環境變數
- 不要將憑證硬編碼在配置中

## 參考文檔

- [官方文檔](https://github.com/tobi/qmd/blob/main/README.md)
- [處理器文檔](docs/PROCESSORS.md)
- [語法文檔](docs/SYNTAX.md)
- [變更日誌](CHANGELOG.md)

## 附錄：常用命令速查表

```bash
# 基本操作
qmd init                    # 初始化專案本地索引
qmd update                  # 重新索引所有集合
qmd embed                   # 生成向量嵌入
qmd collection list         # 列出所有集合
qmd context list            # 列出所有上下文

# 搜尋
qmd search "query"          # 全文字搜尋
qmd vsearch "query"         # 向量搜尋
qmd query "query"           # 混合搜尋（最佳品質）

# 獲取文件
qmd get "path/to/file.md"   # 通過路徑獲取
qmd get "#docid"            # 通過 docid 獲取
qmd multi-get "pattern"     # 批量獲取

# 診斷
qmd status                  # 查看索引狀態
qmd doctor                  # 診斷安裝

# 元數據
qmd collection metadata <name>    # 查看元數據
qmd collection show <name>        # 查看集合詳情
```

**報告結束**
