# Rust Anything 技術報告

**日期**: 2026-12-25  
**版本**: v6.4.0  
**來源**: https://github.com/erkamyaman/rust-anything

---

## 摘要

Rust Anything 是一個開放原始碼的 CLI 工具，用於將現有程式碼（如 TypeScript/JavaScript、Python、Go、C、Java 等）逐步且安全地遷移/重寫為 Rust。它會錄製原始程式碼的執行行為與輸出，並在 Rust 移植版上進行重播與驗證，確保重寫後的行為與原版本完全一致。

---

## 一、安裝步驟 (Installation)

### 1.1 前置環境

首先確認您的電腦已安裝以下環境：

- **Rust 工具鏈**：`rustc`、`cargo`、`rustfmt`、`clippy`（透過 `rustup` 安裝）
- **原始語言執行環境**（視專案而定）：
  - TypeScript/JavaScript：Node.js 22.6+
  - Python：3.9+
  - Go：1.22+
  - Java：JDK 17+
  - 其他語言：Ruby 3+、C#、PHP、Kotlin、PowerShell 7.4+、Swift 5.9+

### 1.2 安裝方法

請選擇 **其中一種** 安裝方式：

#### 方法 A：使用 Cargo（推薦）

```bash
cargo install rust-anything
rust-anything setup
```

#### 方法 B：使用 npm（適用於 JavaScript/TypeScript 專案）

```bash
npm install -g rust-anything
rust-anything setup
```

#### 方法 C：使用 Homebrew（macOS/Linux）

```bash
brew install erkamyaman/tap/rust-anything
```

#### 方法 D：使用 Scoop（Windows）

```bash
scoop bucket add erkamyaman https://github.com/erkamyaman/scoop-bucket
scoop install erkamyaman/rust-anything
```

#### 方法 E：使用 Nix

```bash
nix profile install github:erkamyaman/rust-anything
```

#### 方法 F：使用 .deb 套件（Debian/Ubuntu）

從 [GitHub Releases](https://github.com/erkamyaman/rust-anything/releases/latest) 下載對應架構的 `.deb` 檔案：

```bash
sudo apt install ./rust-anything_*_amd64.deb
```

### 1.3 環境檢查

安裝完成後，執行以下命令檢查環境：

```bash
rust-anything doctor
```

此命令會檢查您的工具鏈狀態。如果只回報缺少 Agent 配置，仍可繼續執行後續命令。

---

## 二、測試流程 (Testing Workflow)

### 2.1 整體流程

Rust Anything 的測試流程如下：

```
profile ──> analyze ──> bridge ──> record ──> port.rs ──> diff ──> bench ──> shadow ──> gate
```

- `profile`：分析熱點函式
- `analyze`：分析可移植的單位
- `bridge`：生成 Rust 封裝
- `record`：錄製原始程式行為
- `diff`：比較差異
- `bench`：效能測試
- `shadow`：陰影模式測試
- `gate`：最終驗證

### 2.2 Step-by-Step 測試步驟

#### 步驟 1：專案分析 (Analyze)

```bash
rust-anything analyze .
```

此命令會分析專案結構，排列出最適合優先移植至 Rust 的模組，並標示潛在風險。

#### 步驟 2：生成橋接 (Bridge)

針對單一單位生成 Rust 封裝：

```bash
rust-anything bridge . check.ts --kind napi
```

這會創建一個 Rust crate 和 Node.js 需要的 binding，包含 `src/port.rs` 的存根程式碼。

#### 步驟 3：錄製原始行為 (Record)

錄製原始程式碼的行為：

```bash
# 方式 A：使用自訂輸入
printf '%s\n' '{"fn":"hasAt","args":["a@b"]}' '{"fn":"hasAt","args":["plain"]}' > inputs.jsonl
rust-anything record rust/check-rs --count 0 --inputs inputs.jsonl

# 方式 B：從測試錄製
rust-anything record rust/check-rs --from-tests "npx jest"
```

`record` 會執行原始程式碼在邊緣案例上，並儲存每個呼叫的回傳值或擲錯。

#### 步驟 4：實作移植 (Port)

在 `src/port.rs` 中實作移植版：

```rust
pub fn has_at(text: String) -> Result<bool, String> {
    Ok(text.contains('@'))
}
```

#### 步驟 5：構建 (Build)

```bash
rust-anything build rust/check-rs
```

#### 步驟 6：比較差異 (Diff)

```bash
rust-anything diff rust/check-rs
```

`diff` 會在原始程式碼的呼叫方式下，在構建好的 Rust 模組上回放 `cases.jsonl`，並列出不一致之處。

**輸出範例（失敗情況）**：

```text
comparison: exact
1/2 cases match
- hasAt("a@b"): expected {"ok":true}, got {"ok":false}
  at return $ (value): expected true, got false
  from inputs (inputs.jsonl:1)
```

#### 步驟 7：效能測試 (Bench)

```bash
rust-anything bench rust/check-rs
```

`bench` 會測量原始程式碼與 Rust 移植版在錄製案例上的執行時間。

#### 步驟 8：陰影模式測試 (Shadow)

```bash
rust-anything shadow rust/check-rs
```

陰影模式會同時運行兩個版本，回傳原始版本的結果，並報告不一致之處。

#### 步驟 9：最終驗證 (Gate)

```bash
rust-anything gate rust/check-rs
```

`gate` 會檢查：

- `cargo fmt`、`clippy`（`-D warnings`）、cargo tests
- `unsafe` 使用（僅允許 `// SAFETY:` 註解）
- 每個原始錯誤路徑的錄製失敗案例
- 行為測試（所有錄製案例必須匹配）
- Held-out 測試（新的測試輸入）
- 錄製的完整性檢查
- 大小限制（不超過原始程式碼行數的 3 倍 + 50）

**輸出範例（成功情況）**：

```text
comparison: exact
2/2 cases match
pass  behavior    2/2 recorded cases match
pass  held-out    50 fresh and 50 perturbed inputs match the original
Gate passed.
```

### 2.3 Selftest 測試

驗證 `rust-anything` 本身的測試機制是否運作正常：

```bash
rust-anything selftest --lang ts --only hard-coded-table --only good-port
```

此命令會在暫存資料夾中故意植入錯誤的移植版，並驗證 `diff` 和 `gate` 能否正確拒絕它們。

---

## 三、驗證機制 (Verification)

### 3.1 Gate 檢查項目

`gate` 會檢查以下項目：

| 檢查項目 | 說明 |
| --- | --- |
| 程式碼格式 | `cargo fmt` |
| 程式碼品質 | `clippy -D warnings` |
| 單元測試 | cargo tests |
| Unsafe 使用 | 僅允許 `// SAFETY:` 註解 |
| 行為測試 | 所有錄製案例必須匹配 |
| Held-out 測試 | 新的測試輸入 |
| 錄製完整性 | 錄製檔案必須完整且未修改 |
| 大小限制 | 不超過原始程式碼行數的 3 倍 + 50 |

### 3.2 已知差異 (Known Differences)

有時移植版本來應該不同（例如修復原始程式碼的 bug）。在 `<crate>/known-diffs.jsonl` 中添加：

```json
{"fn": "...", "args": [...], "actual": ..., "reason": "..."}
```

**注意事項**：一旦差異不再存在，`gate` 會失敗，此時請刪除該行。

### 3.3 類別狀態探索 (Class State Exploration)

對於類別（class），`record` 會探索每個可達狀態：

- 使用 BFS（廣度優先搜尋）探索每個可達狀態
- 記錄每個狀態的最短呼叫序列
- 使用 W 方法測試狀態機
- 範例：27 行的 LRU cache 發現 37 個狀態和 370 個過渡

參數：
- `--explore-states`：每個類別的最大狀態數（預設 100）
- `--explore-depth`：最大呼叫深度（預設 8）

### 3.4 Fuzz 測試

使用自訂輸入進行模糊測試：

```bash
rust-anything fuzz rust/parse-rs --generator "node gen.mjs" --seed 42 --keep
```

`--keep` 會將新的測試案例添加到錄製中。

---

## 四、參考網址

1. **官方文件**：
   - 安裝指南：https://github.com/erkamyaman/rust-anything/blob/main/docs/install.md
   - 工作流程：https://github.com/erkamyaman/rust-anything/blob/main/docs/how-it-works.md
   - 範例：https://github.com/erkamyaman/rust-anything/blob/main/docs/examples/first-port.md

2. **中文文件**：
   - 安裝：https://rustanything.ai/zh/docs/introduction/install
   - 入門：https://github.com/erkamyaman/rust-anything/blob/main/docs/README_ZH.md

3. **Release 資訊**：
   - GitHub Releases：https://github.com/erkamyaman/rust-anything/releases
   - SHA256 校驗：https://github.com/erkamyaman/rust-anything/releases/download/v6.4.0/SHA256SUMS

4. **相關資源**：
   - Homebrew formula：https://github.com/erkamyaman/homebrew-tap
   - MCP 工具參考：https://github.com/erkamyaman/rust-anything/blob/main/docs/tools.md

---

## 五、隱私與安全

- Rust Anything 在您的機器上運行
- CLI、本地 MCP 伺服器及隨附技能不會將您的程式碼、錄製或結果傳送到任何地方
- 不收集任何 telemetry
- 不需要帳戶
- `record --sandbox` 和 `app record --sandbox` 會以無網路、唯讀倉庫和 CPU 限制運行

詳細資訊：https://github.com/erkamyaman/rust-anything/blob/main/docs/privacy.md

---

## 六、常見問題

### Q1: 如何檢查環境狀態？

```bash
rust-anything doctor
```

### Q2: 如何分析哪個模組適合優先移植？

```bash
rust-anything analyze .
```

### Q3: 如何檢查移植是否完成？

```bash
rust-anything gate <crate>
```

### Q4: 如何測試測試機制本身？

```bash
rust-anything selftest
```

---

*報告撰寫日期：2026-12-25*
