# book-brain 技術報告

**專案**: [book-brain](https://github.com/xjli1972/book-brain)  
**日期**: 2026-11-28  
**版本**: v0.1.0 alpha  
**授權**: MIT

## 摘要

book-brain 是一個個人知識大腦系統，專為處理開源/免費書籍而設計。它將 EPUB 檔案轉換為結構化、可搜尋的知識圖譜，結合混合檢索（vector + FTS5 + 圖譜後向連結提升）與零 LLM 概念抽取技術，讓使用者能透過 CLI 或 MCP 協作框架查詢書本內容。

本書籍大腦靈感來自 [Garry Tan 的 GBrain](https://github.com/garrytan/gbrain)，但專注於**書籍領域**，提供完全本地化的解決方案，無需後端伺服器。

## 系統架構

### 核心設計原則

1. **Disk Markdown 為真相來源**：SQLite 是衍生索引，若兩者不一致，應刪除 DB 並重新 Ingest。
2. **寫入時零 LLM**：所有圖譜邊際透過 regex/heuristics 生成，僅查詢時由呼叫者使用 LLM。
3. **混合檢索**：Vector + BM25 + RRF + 圖譜後向連結，效能優於單一通道。
4. **Local-first**：僅需本地 Ollama，所有數據存於 `$BOOKBRAIN_ROOT`。
5. **擴充性**：每本書為獨一行，概念頁跨來源聚合。

### 資料流程圖

```mermaid
flowchart LR
  EPUB[EPUB 檔案] -->|adm-zip + XML 解析器 | Spine[Spine 文件]
  Spine -->|turndown| MD[每文件 Markdown]
  MD -->|H1/H2 分割 | Pages[頁面記錄]
  Pages -->|sha256 + frontmatter| Disk[(books/<slug>//*.md)]
  Pages -->|UPSERT| DB[(SQLite)]
  Pages -->|extract.ts| Edges[圖譜邊際]
  Pages -->|chunker.ts| Chunks[段落分塊 ≤600 tokens]
  Chunks -->|embed-pending| Ollama[Ollama nomic-embed-text]
  Ollama -->|FLOAT[768]| VEC[vec_chunks 虛擬表]
  Pages -->|body_text| FTS[fts_pages FTS5 虛擬表]
  Edges --> DB
```

## 安裝步驟

### 前置條件

```mermaid
flowchart LR
  A[系統準備] --> B[安裝 Node.js 22+]
  B --> C[安裝 npm/npx]
  C --> D[安裝 Ollama]
  D --> E[下載 embedding 模型]
  E --> F[準備 EPUB 檔案]
```

#### 步驟 1：安裝 Node.js 環境

```bash
# 檢查 Node.js 版本（需 >= 22）
node --version

# 使用 nvm 管理 Node 版本（推薦）
nvm install 22
nvm use 22

# 或直接使用系統 Node
npm --version
```

#### 步驟 2：安裝 Ollama 並下載 Embedding 模型

```bash
# 下載 Ollama（Windows/macOS/Linux 可從 https://ollama.ai 獲取）
# macOS
brew install ollama

# Windows
# 從 https://ollama.com/download 下載安裝檔

# 下載 embedding 模型（必要步驟）
ollama pull nomic-embed-text

# 驗證模型已下載
ollama list
# 應顯示: nomic-embed-text 已安裝
```

#### 步驟 3：克隆專案

```bash
# 方法一：直接從 GitHub 克隆
git clone https://github.com/xjli1972/book-brain.git
cd book-brain

# 方法二：從本專案目錄克隆（已複製到 book-brain-src）
cd js/book-brain/book-brain-src
```

#### 步驟 4：安裝依賴

```bash
# 使用指定的 Node 版本
nvm use

# 安裝 npm 依賴
npm install

# 驗證安裝
npm run test:db    # 測試資料庫 schema
npm run test:vec   # 測試向量儲存 round-trip
```

#### 步驟 5：設定環境變數（可選）

```bash
# Windows PowerShell
$env:BOOKBRAIN_ROOT = "$HOME/book-brain"

# macOS/Linux
export BOOKBRAIN_ROOT="$HOME/book-brain"

# 驗證 BOOKBRAIN_ROOT
echo $BOOKBRAIN_ROOT  # Windows
echo $BOOKBRAIN_ROOT  # macOS/Linux
```

## 測試步驟

### 測試 1：資料庫 Schema 驗證

```bash
# 測試資料庫 schema 是否正常建立
npm run test:db

# 預期輸出：顯示所有建立的資料庫表
# - sources
# - pages
# - chunks
# - vec_chunks
# - fts_pages
# - edges
```

### 測試 2：向量儲存測試

```bash
# 測試 sqlite-vec round-trip
npm run test:vec

# 預期輸出：顯示向量插入與查詢成功
```

### 測試 3：完整工具鏈測試

```bash
# 建立測試用 EPUB（可使用專案中的測試檔案）
npm run test:db && npm run test:vec
```

## 驗證步驟

### 驗證 1：Ingest 流程驗證

```bash
# 步驟 1：Ingest 一本 EPUB
npm run ingest -- /path/to/your-book.epub

# 或從專案目錄執行
npx tsx src/cli.ts ingest /path/to/your-book.epub

# 預期結果：
# - 建立 books/<slug>/ 目錄
# - 生成多個 markdown 頁面
# - 建立 db.sqlite
# - 建立 concepts/ 目錄
```

#### 驗證 Ingest 輸出

```bash
# 查看建立的目錄結構
ls -la books/
# 應顯示類似:
# books/
#   pro-git/          # 或您 Ingest 的書本 slug
#     ch01/
#     ch02/
#     ...

# 計算頁面數量
find books/ -name "*.md" | wc -l

# 查看建立的 concept 頁
ls concepts/ | head -20
```

#### 驗證資料庫

```bash
# 檢查 db.sqlite 大小
du -sh db.sqlite
# 應有數 MB（取決於書本大小）

# 查看資料庫表
sqlite3 db.sqlite 'SELECT name FROM sqlite_master WHERE type="table"';

# 檢查 sources 表
sqlite3 db.sqlite 'SELECT * FROM sources LIMIT 1';

# 檢查 pages 表
sqlite3 db.sqlite 'SELECT id, slug, kind, title FROM pages LIMIT 5';

# 檢查 edges 表
sqlite3 db.sqlite 'SELECT src_slug, dst_slug, kind FROM edges LIMIT 10';
```

### 驗證 2：Embed 流程驗證

```bash
# 步驟 2：執行 Embed（將 chunk 轉為向量）
npm run embed

# 或從專案目錄執行
npx tsx src/cli.ts embed

# 預期結果：
# - 處理所有 embedded_at IS NULL 的 chunks
# - 產生 embed.log 記錄嵌入進度
# - 建立 vec_chunks 表的向量索引
```

#### 驗證 Embed 進度

```bash
# 查看嵌入進度日誌
tail -20 embed.log

# 查看 embed 統計
npm run stats

# 預期輸出：
# Total pages: X
# Total chunks: Y
# Embedded chunks: Z
# Unembedded chunks: W
```

#### 驗證向量表

```bash
# 檢查 vec_chunks 表
sqlite3 db.sqlite 'SELECT COUNT(*) FROM vec_chunks';
# 應接近總 chunk 數

# 查看嵌入維度
sqlite3 db.sqlite 'SELECT chunk_id, typeof(embedding), LENGTH(embedding) FROM vec_chunks LIMIT 1';
# 應顯示 embedding 長度為 768（nomic-embed-text 的維度）
```

### 驗證 3：查詢功能驗證

```bash
# 步驟 3：執行混合搜尋
npm run query -- "what is rebasing in git" --kinds section

# 或從專案目錄執行
npx tsx src/cli.ts query "what is rebasing in git" --kinds section

# 預期結果：
# - 顯示相關段落
# - 包含 vec_rank、fts_rank、backlinks、score
# - 高亮顯示匹配內容
```

#### 驗證查詢選項

```bash
# 限制結果數量
npm run query -- "git rebase" --k 5

# 限制到特定來源
npm run query -- "git rebase" --kinds section --book pro-git

# 以 JSON 格式輸出
npm run query -- "git rebase" --json

# 顯示來源頁面
npm run query -- "git rebase" --source
```

#### 驗證概念鄰居

```bash
# 查看概念的相關頁面
npm run concepts -- neighborhood transformer --depth 2

# 預期結果：
# - 列出所有提到該概念的頁面
# - 顯示共現概念（attention, encoder, self_attention 等）
```

### 驗證 4：MCP Server 驗證

```bash
# 啟動 MCP Server（預設 stdio）
npm run serve

# 或從專案目錄執行
npx tsx src/cli.ts serve

# 預期結果：
# - 顯示 "MCP server started on stdio"
# - 可用於 Claude Code 或其他 MCP 客戶端
```

#### 驗證 MCP 工具

```bash
# 在 MCP 客戶端中可用的工具：
# - search(query, k, kinds, source, book, json)
# - read_page(slug)
# - list_books()
# - concept_neighborhood(concept, depth)
# - stats()
```

## 完整操作流程範例

### 範例 1：Ingest The Rust Programming Language

```bash
# 1. 下載 Rust 官方書籍
cd /tmp
curl -L https://doc.rust-lang.org/book/download/rust-by-example.zip -o rust-by-example.zip
unzip rust-by-example.zip

# 或從專案推薦書單中選擇
# - Pro Git: https://git-scm.com/book
# - Eloquent JavaScript: https://eloquentjavascript.net/
# - The Rust Programming Language: https://doc.rust-lang.org/book/

# 2. Ingest EPUB
npx tsx src/cli.ts ingest /path/to/rust-book.epub

# 3. Embed
npx tsx src/cli.ts embed

# 4. 查詢
npx tsx src/cli.ts query "what is ownership in rust" --kinds section

# 5. 統計
npx tsx src/cli.ts stats
```

### 範例 2：Ingest 多本書籍

```bash
# 1. Ingest 第一本書
npx tsx src/cli.ts ingest pro-git.epub

# 2. Embed 第一本書
npx tsx src/cli.ts embed

# 3. Ingest 第二本書
npx tsx src/cli.ts ingest eloquent-javascript.epub

# 4. Embed 第二本書
npx tsx src/cli.ts embed

# 5. 查看跨書概念
npx tsx src/cli.ts concepts --limit 20

# 預期：closure、pattern、function 等概念會從兩本書聚合
```

## 常見問題排除

### 問題 1：Embed 失敗

```bash
# 檢查 Ollama 是否運行
ollama list

# 檢查 Ollama 是否可連線
curl http://localhost:11434/api/tags

# 重新下載模型
ollama pull nomic-embed-text

# 重新設定 embedded_at 為 NULL 後重跑
sqlite3 db.sqlite 'UPDATE chunks SET embedded_at = NULL WHERE embedded_at IS NOT NULL;'
npx tsx src/cli.ts embed
```

### 問題 2：Ingest 重複處理

```bash
# 查看 Ingest 狀態
npx tsx src/cli.ts list --source <slug> --kind section --limit 5

# 統計
npx tsx src/cli.ts stats
```

### 問題 3：查詢無結果

```bash
# 檢查嵌入是否完成
npx tsx src/cli.ts stats | grep "Embedded"

# 確認查詢語法
# 使用簡單英文關鍵字
npx tsx src/cli.ts query "git rebase" --kinds section

# 查看結果數量
npx tsx src/cli.ts query "git" --kinds section --k 10
```

### 問題 4：Concept 提取不佳

```bash
# Concept 提取使用 regex/heuristics，非 LLM
# 可透過查詢驗證
npx tsx src/cli.ts concepts --limit 20

# 查看概念頁面
npx tsx src/cli.ts read concept/closure
```

## MCP 整合

### 整合到 Claude Code

```bash
# 1. 找到 book-brain 可執行檔
ls -la bin/bookbrain
# 或
ls -la src/cli.ts

# 2. 編輯 ~/.claude/settings.json
cat > ~/.claude/settings.json << 'EOF'
{
  "mcpServers": {
    "book-brain": {
      "command": "/path/to/book-brain/bin/bookbrain",
      "args": ["serve"]
    }
  }
}
EOF
```

### 整合到 Claude Desktop (macOS)

```bash
# 1. 找到可執行檔
ls -la bin/bookbrain

# 2. 編輯 ~/Library/Application\ Support/Claude/claude_desktop_config.json
cat > ~/Library/Application\ Support/Claude/claude_desktop_config.json << 'EOF'
{
  "mcpServers": {
    "book-brain": {
      "command": "node",
      "args": [
        "--import", "tsx",
        "/path/to/book-brain/src/cli.ts",
        "serve"
      ]
    }
  }
}
EOF
```

### 使用範例

```typescript
// 在 MCP 客戶端中使用
await mcp.bookBrain.search({
  query: "what is dependency injection",
  k: 5,
  kinds: ["section"]
});

const results = await mcp.bookBrain.read_page("concept/dependency-injection");
console.log(results.title);
console.log(results.body);
```

## 效能指標

### 典型 20 章技術書

| 輸出 | 位置 | 數量 |
|------|------|------|
| Markdown 頁面 | `books/<slug>/` | ~600 文件 |
| Concept 頁面 | `concepts/` | ~100 文件 |
| SQLite + 向量索引 | `db.sqlite` | 單一檔案 |
| 圖譜邊際 | 資料庫內 | ~3000 條 |
| Embedding chunks | 資料庫內 | ~1800 chunks（每 ~400 tokens） |

### 時間成本

- **Ingest**: 秒級（僅檔案處理）
- **Embed**: 分鐘至小時（依賴 Ollama 效能）
- **Query**: <100ms（混合檢索）

## 已知限制

1. **僅支援 EPUB**：PDF、HTML 目錄需 v0.2 版本
2. **單一嵌入模型**：需手動切換模型（見 ARCHITECTURE.md）
3. **Concept 提取為 heuristics**：可能出現誤判
4. **無聯邦標誌**：所有來源皆會搜尋
5. **無 HTTP Server**：僅支援 stdio MCP

## 參考文件

- [README.md](README.md) - 專案概述
- [ARCHITECTURE.md](ARCHITECTURE.md) - 詳細架構與演算法
- [AGENTS.md](AGENTS.md) - 協作框架操作合約
- [CONTRIBUTING.md](CONTRIBUTING.md) - 貢獻指南
- [CHANGELOG.md](CHANGELOG.md) - 版本變更記錄

## 推薦免費/開源 EPUB 書單

1. **Pro Git** - Chacon & Straub, CC BY-NC-SA
2. **Eloquent JavaScript** - Haverbeke, CC BY-NC
3. **The Rust Programming Language** - Klabnik & Nichols, MIT/Apache
4. **Crafting Interpreters** - Nystrom, 免費線上
5. **Think Python / Stats / Bayes** - Downey, CC BY-NC-SA
6. **Project Gutenberg** - 公有領域經典

> ⚠️ 僅 Ingest 您合法持有的書籍。本專案為工具，內容版權由您自行負責。

## 作者

- [Garry Tan](https://github.com/garrytan) - GBrain 設計靈感
- [Alex Garcia](https://github.com/asg017) - [sqlite-vec](https://github.com/asg017/sqlite-vec)
- [Ollama](https://ollama.ai/) - 本地嵌入模型
- [Anthropic](https://modelcontextprotocol.io/) - MCP 協約

## 授權

MIT - 見 [LICENSE](LICENSE)

本專案為組織您**合法持有**的書籍而設計的工具。工具本身採用寬鬆授權；您輸入的內容仍保留其出版商指定的授權條款。
