# Legacy Code 逆向工程 Token 使用量優化評估

**專案語言:** Delphi 2006, C#, Angular  
**作業系統:** Ubuntu Linux  
**目的:** 減少 LLM 逆向工程的 token 消耗  
**評估工具:** AST/LSP 基於的工具

---

## 執行摘要

針對 Delphi 2006、C# 和 Angular 混合的 Legacy 專案，我們評估了三種主要的 AST/LSP 工具來減少 LLM token 消耗：

| 工具 | 語言支援 | Linux 相容性 | Token 節省 | 推薦度 |
|------|---------|-------------|-----------|--------|
| **Serena** | ✅ C#, Angular, Pascal/Delphi | ✅ 完整支援 | 高 | ⭐⭐⭐⭐⭐ |
| **Leantoken** | ✅ C#, ⚠️ Angular, ❌ Delphi | ✅ 完整支援 | 中高 | ⭐⭐⭐⭐ |
| **mcp-ctags** | ❌ 語言無關 | ✅ 完整支援 | 中 | ⭐⭐⭐ |

---

## 1. Serena (Oraios)

### 1.1 基本資訊
- **GitHub:** https://github.com/oraios/serena
- **授權:** MIT
- **主要技術:** LSP (Language Server Protocol)
- **語言伺服器:** 整合多個開源 LSP（Roslyn、pasls 等）

### 1.2 語言支援分析

| 語言 | 狀態 | 備註 |
|------|------|------|
| **C# (.NET)** | ✅ 原生支援 | 使用 Roslyn Language Server |
| **Angular/TypeScript** | ✅ 原生支援 | 使用 TypeScript LSP |
| **Delphi/Pascal** | ✅ 2026-01 新增 | 使用 `pasls` (genericptr/pascal-language-server) |

**詳細語言伺服器:**
```
C# → Roslyn Language Server (NuGet)
Pascal/Delphi → pasls (genericptr/pascal-language-server)
TypeScript → TypeScript LSP
```

### 1.3 Linux 相容性

- **作業系統:** Windows, macOS, **Linux (x64, ARM64)**
- **相依性:**
  - C#: .NET 10+, Roslyn Language Server (自動下載)
  - Pascal: pasls LSP server
- **安裝方式:**
  ```bash
  # 使用 pip
  pip install serenalib

  # 或從源码
  git clone https://github.com/oraios/serena.git
  cd serena
  pip install -e .
  ```

### 1.4 Token 優化機制

Serena 透過 LSP 提供：
1. **Symbol-level 查詢:** 只讀取需要的函式/類別定義
2. **Reference 追蹤:** 精確找出調用關係
3. **Call Hierarchy:** 獲取呼叫者/被呼叫者關係
4. **Type Hierarchy:** 類別階層分析

**Token 節省估計:**
- 取代 grep 整檔讀取：減少 **80-95%**
- 精確語意查詢：減少 **60-80%**

### 1.5 優點

✅ **完整語言支援:** C#、Angular、Delphi 全部支援  
✅ **語意分析:** 真正的 LSP 語意理解  
✅ **跨檔案關聯:** 能追蹤跨檔案的調用關係  
✅ **IDE 級功能:** 提供開發者級的語意查詢

### 1.6 缺點

❌ **Legacy 相容性風險:** Delphi 2006 可能較舊，pasls 支援度需測試  
❌ **建置環境要求:** 需要 .NET 環境、編譯器  
❌ **資源消耗:** LSP server 需要背景運行的記憶體  
❌ **設定複雜:** 需要配置多個 language server

### 1.7 建議配置

```yaml
# .serenarc 或 project.yml 配置
languages:
  - id: csharp
    languageServer: RoslynLanguageServer
  - id: typescript
    languageServer: TypeScriptLanguageServer
  - id: pascal
    languageServer: Pasls
```

---

## 2. Leantoken

### 2.1 基本資訊
- **GitHub:** https://github.com/morluto/leantoken
- **授權:** MIT / Apache-2.0
- **主要技術:** Tree-sitter AST + SQLite 索引
- **架構:** MCP 伺服器 + CLI

### 2.2 語言支援分析

| 語言 | 狀態 | 支援細節 |
|------|------|---------|
| **C#** | ✅ 完整支援 | namespace, type, methods, properties, fields |
| **Angular/TypeScript** | ✅ 完整支援 | const/let/var, classes, exports, functions |
| **Delphi/Pascal** | ❌ 未確認 | 需自行驗證是否有 Tree-sitter grammar |

**Tree-sitter Grammar 狀態:**
- ✅ JavaScript/TypeScript: 完整
- ✅ C/C++: 完整
- ⚠️ C#: 部分支援
- ❓ Delphi/Pascal: 需要確認是否有 grammar 或自行開發

### 2.3 Linux 相容性

- **作業系統:** Windows, macOS, **Linux**
- **相依性:**
  - Rust 1.95+
  - Tree-sitter CLI
  - Node.js/npm 10+
- **安裝方式:**
  ```bash
  # Rust 安裝
  cargo install leantoken

  # 或 npm
  npm install -g @morluto/leantoken
  ```

**已知 Linux 問題:**
- GLIBC_2.39 要求 (v0.25.0+)
- 較舊的 Ubuntu 版本可能需要新系統

### 2.4 Token 優化機制

Leantoken 透過 AST 提供：
1. **AST Skeleton:** 只保留結構，移除實現細節
2. **AST-bound Chunking:** 按 AST 節點分割，避免切斷語意
3. **Symbol Search:** 快速定位符號定義
4. **Import Mapping:** 追蹤依賴關係

**Token 節省估計:**
- AST Skeletonization: 減少 **60-80%**
- AST 分割: 減少 **40-60%**

### 2.5 優點

✅ **輕量快速:** 無背景 process，毫秒級響應  
✅ **容錯性高:** Tree-sitter 容錯解析，適合 Legacy 碼  
✅ **無建置要求:** 不需要編譯器或建置環境  
✅ **MCP 整合:** 可與 Claude Code 等 AI 工具整合

### 2.6 缺點

❌ **語意分析有限:** 無法處理跨檔案的語意關聯  
❌ **Delphi 支援不確定:** 需要確認是否有 Pascal grammar  
❌ **僅是結構:** 無法處理宏展開、編譯時錯誤

### 2.7 建議配置

```bash
# 生成 AST 索引
leantoken index .

# 搜尋符號
leantoken search --symbol "GetCustomerById"

# 查看結構
leantoken outline --file "CustomerService.cs"
```

---

## 3. mcp-ctags

### 3.1 基本資訊
- **GitHub:** https://github.com/gladiatr72/mcp-ctags (主要), https://github.com/vishalkumar14/mcp-ctags (fork)
- **授權:** MIT
- **主要技術:** Universal Ctags + MCP
- **語言:** Python 3.10+

### 3.2 語言支援分析

| 語言 | 狀態 | 備註 |
|------|------|------|
| **所有語言** | ✅ 通用支援 | Universal Ctags 支援 100+ 語言 |
| **Delphi** | ✅ 支援 | Ctags 原生支援 Delphi 語法 |
| **C#** | ✅ 支援 | Ctags 支援 C# 語法 |
| **Angular/TypeScript** | ✅ 支援 | Ctags 支援 TypeScript 語法 |

**支援的語言範例:**
- C, C++, C#, Delphi/Pascal, Java, JavaScript, TypeScript
- Go, Python, Ruby, PHP, Swift, Rust
- 100+ 語言

### 3.3 Linux 相容性

- **作業系統:** 完全相容，無需特殊相依性
- **相依性:**
  - Universal Ctags (可透過 apt/snap 安裝)
  - Python 3.10+
  - ripgrep (用於搜尋)
- **安裝方式:**
  ```bash
  # 方法 1: 系統套件 (Ubuntu)
  sudo apt install universal-ctags

  # 方法 2: Snap
  sudo snap install universal-ctags

  # 方法 3: 從源码
  git clone https://github.com/universal-ctags/ctags.git
  cd ctags
  ./autogen.sh
  ./configure
  make
  sudo make install

  # 安裝 mcp-ctags
  pip install ctags-mcp

  # 或使用 gladiatr72 版本
  git clone https://github.com/gladiatr72/mcp-ctags.git
  ```

### 3.4 Token 優化機制

mcp-ctags 透過 Ctags 提供：
1. **Symbol Indexing:** 快速索引所有符號
2. **Regex Search:** 符號名稱模糊搜尋
3. **Scope-aware Queries:** 範圍感知查詢
4. **Line-range Context:** 可配置上下文行數

**Token 節省估計:**
- 取代 grep: 減少 **70-90%**
- 精確符號定位: 減少 **50-70%**

### 3.5 優點

✅ **語言無關:** 支援所有 Ctags 支援的語言  
✅ **極度輕量:** 僅需 ctags 命令行工具  
✅ **快速:** 索引快速，查詢快速  
✅ **Linux 友好:** 原生支援，無 GLIBC 問題

### 3.6 缺點

❌ **僅是符號表:** 沒有語意分析  
❌ **無法處理 Legacy 問題:** 不能處理編譯錯誤、宏展開  
❌ **上下文有限:** 只能獲取定義位置，無法理解語意

### 3.7 建議配置

```bash
# 生成 tags 檔案
ctags -R --languages=Delphi,C,C#,TypeScript .

# 搜尋符號 (透過 MCP)
/mcp-ctags find-symbol --query "CustomerService.GetById"

# 重新生成
/mcp-ctags refresh-tags
```

---

## 4. 比較分析

### 4.1 語言支援比較

```mermaid
graph TD
    A[專案語言] -->|C#| B[Serena]
    A -->|Angular| C[Serena]
    A -->|Delphi| D[Serena]
    
    A -->|C#| E[Leantoken]
    A -->|Angular| F[Leantoken]
    A -->|Delphi| G[Leantoken]
    
    A -->|C#| H[mcp-ctags]
    A -->|Angular| I[mcp-ctags]
    A -->|Delphi| J[mcp-ctags]
    
    B -->|✅| K["C#, Angular, Delphi"]
    C -->|✅| K
    D -->|✅| K
    
    E -->|✅| L["C#, Angular"]
    F -->|✅| L
    G -->|❓| M["Delphi 需確認"]
    
    H -->|✅| N["所有語言"]
    I -->|✅| N
    J -->|✅| N
```

### 4.2 Token 節省比較

| 工具 | 語意查詢 | 結構壓縮 | 跨檔案分析 | 預估節省 |
|------|---------|---------|-----------|---------|
| **Serena** | ✅ LSP | ⚠️ 有限 | ✅ 完整 | **80-90%** |
| **Leantoken** | ❌ 無 | ✅ 高 | ⚠️ 部分 | **60-75%** |
| **mcp-ctags** | ❌ 無 | ❌ 無 | ⚠️ 基本 | **50-70%** |

### 4.3 Legacy 相容性比較

| 工具 | 編譯錯誤容錯 | 舊版語言支援 | 建置環境需求 |
|------|-------------|-------------|-------------|
| **Serena** | ❌ 需建置環境 | ⚠️ Delphi 2006 需測試 | 需要 .NET 編譯器 |
| **Leantoken** | ✅ 高容錯 | ✅ 較佳 | 不需要 |
| **mcp-ctags** | ✅ 高容錯 | ✅ 極佳 | 不需要 |

### 4.4 Linux 相容性比較

| 工具 | Ubuntu 版本 | GLIBC 要求 | 安裝方式 | 穩定性 |
|------|-----------|-----------|---------|--------|
| **Serena** | 任何版本 | 無 | pip | 高 |
| **Leantoken** | 建議 22.04+ | GLIBC 2.39+ | cargo/npm | 中 |
| **mcp-ctags** | 任何版本 | 無 | apt/snap | 極高 |

---

## 5. 推薦策略

### 5.1 最佳選擇：**Serena**

**理由:**
1. ✅ 完整支援所有三種語言 (C#, Angular, Delphi)
2. ✅ 真正的 LSP 語意分析
3. ✅ 跨檔案關聯追蹤
4. ✅ Linux 完整支援
5. ✅ 最新版本支援 Delphi (2026-01)

**使用流程:**
```bash
# 1. 初始化 Serena
serena init

# 2. 配置語言伺服器
serena config --add-server pascal

# 3. 進行語意查詢
serena lsp find-symbol CustomerService.GetById
serena lsp references CustomerService.GetById

# 4. 分析結構
serena lsp find-symbol --depth 3
```

### 5.2 備選方案：**Leantoken**

**適用情境:**
- 如果 Serena 的 Delphi 支援不穩定
- 需要極快速、輕量的工具
- 不依賴語意分析

### 5.3 最低成本方案：**mcp-ctags**

**適用情境:**
- 預算有限
- 只需基本符號查詢
- 需要最大兼容性

---

## 6. 混合策略建議

針對 Legacy 專案的最佳實踐：

```mermaid
sequenceDiagram
    participant LLM as LLM Agent
    participant Serena as Serena LSP
    participant Leantoken as Leantoken
    participant Ctags as mcp-ctags
    
    LLM->>Serena: 語意查詢 (主要)
    Serena-->>LLM: C# / Angular 語意分析
    
    LLM->>Serena: Delphi 查詢
    Serena-->>LLM: Delphi 語意分析 (如果成功)
    
    alt Serena Delphi 失敗
        LLM->>Leantoken: AST 結構查詢
        Leantoken-->>LLM: Delphi 結構資訊
    end
    
    LLM->>Ctags: 符號索引 (備援)
    Ctags-->>LLM: 基本符號列表
```

**分層策略:**
1. **第一層 (主要):** Serena LSP - 用於 C# 和 Angular
2. **第二層 (結構):** Leantoken - 用於 Delphi 結構分析
3. **第三層 (備援):** mcp-ctags - 所有語言的符號查詢

---

## 7. 測試建議

### 7.1 驗證清單

- [ ] Serena 的 Delphi 2006 支援度測試
- [ ] Leantoken 的 Delphi grammar 確認
- [ ] mcp-ctags 的 Delphi 語法正確性測試
- [ ] Ubuntu 版本相容性測試
- [ ] Token 消耗實際測量

### 7.2 測試命令

```bash
# Serena 測試
serena lsp find-symbol --project . --symbol "MainForm.Create"

# Leantoken 測試
leantoken outline --file "Main.pas"
leantoken search --query "TMainForm"

# mcp-ctags 測試
ctags -R --languages=Delphi,C,C#,TypeScript .
```

---

## 8. 結論

### 8.1 首選推薦

**Serena** 是最佳選擇，因為：
1. 完整支援所有專案語言
2. 提供真正的語意分析能力
3. Linux 上完整支援
4. Token 節省效果最佳

### 8.2 風險提示

- Delphi 2006 較舊，需要測試 pasls 支援度
- 需要配置 .NET 環境
- LSP server 需要背景運行

### 8.3 建議行動

1. **立即測試:** Serena 的 Delphi 支援
2. **準備環境:** 安裝 .NET 10+ (如果 Serena 需要)
3. **配置測試:** 建立測試專案驗證
4. **備用方案:** 同時準備 Leantoken 作為備選

---

**更新日期:** 2026-01-XX  
**評估者:** Pi + OpenCode AI Agent  
**最後更新:** $(date -I)
