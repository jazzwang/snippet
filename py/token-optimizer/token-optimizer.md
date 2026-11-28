# Token Optimizer 技術報告

**產生日期**: 2026-11-28

## 摘要

Token Optimizer 是一個自動化的 AI 程式碼助手效能優化工具，透過壓縮語境中的無效 token、維持工作持續性、並提供即時儀表板監控，幫助開發者節省 API 成本並提升工作流效率。該工具支援多平台（Claude Code、Pi Coding Agent、Cursor 等），採用零依賴、零通訊量的設計，所有資料保留在本地 SQLite 資料庫中。

## 功能特點

### 自動運行功能（每場會議自動執行）

- **🔄 智慧壓縮**: 在自動壓縮前建立檢查點，壓縮後自動還原
- **🗄️ 會議持續性**: 跨會議提示、冷啟動恢復、檢查點評分
- **📦 主動壓縮**: 9 個功能，預設全部開啟（delta diff、結構骨架、bash/grep 壓縮、精簡輸出提示、品質提示、迴圈偵測、活動模式、決策提取）
- **📊 品質評分**: 7 項訊號即時評分，字母等級 S-F
- **🗃️ 會議資料庫**: SQLite 15 張表格，完整審計軌跡，零網路呼叫
- **🔍 漸進式揭露**: 大型輸出存檔，按需展開
- **🧠 語境智慧摘要**: 壓縮後無需重讀即可重新導向
- **🔀 模型路由提示**: 引導模型選擇適合的等級處理任務

### 手動觸發功能（需要使用者請求）

- `/token-optimizer`: 完整審計與引導式修復
- `/token-coach`: 30 天趨勢分析與具體修復建議
- `quick`: 10 秒健康檢查
- `/token-optimizer:next`: 顯示上 30 天節省行動，依重要性排序
- `/token-optimizer:apply-safe`: 預覽安全變更以獲批准
- `route`: 任務實際需要的模型與努力程度
- `doctor`: 安裝檢查
- `💰 savings`: 美元節省報告
- `📊 pilot-report`: 每週 Slack 可用節省報告
- `📋 report`: 各組件 token 分解
- `🌐 dashboard`: 開啟完整儀表板
- `📝 memory-review`: MEMORY.md 結構審計
- `📂 expand`: 檢索已存檔的工具結果
- `🔙 resume-lean`: 以 token-free 方式重新開啟冷會議

## 安裝步驟

### 方法一：Claude Code（推薦）

```bash
# 在 Claude Code 的 /plugin 命令中執行
/plugin marketplace add alexgreensh/token-optimizer
/plugin install token-optimizer@alexgreensh-token-optimizer

# 在Claude Code中執行一次設定
/token-optimizer
```

**重要提示：啟用自動更新**

安裝後，請在 `/plugin` → **Marketplaces** 分頁 → 選擇 `alexgreensh-token-optimizer` → **Enable auto-update**。這是一次性設定，僅需 10 秒。

安裝後，執行 `/token-optimizer` 一次以設定 hooks。從那時起，所有功能將自動運行。

### 方法二：Pi Coding Agent（本報告重點）

```bash
pi install git:github.com/alexgreensh/token-optimizer
```

然後執行以下命令以啟用：

```bash
/token-optimizer enable
```

詳細命令、隱私政策、更新、解除安裝和限制請參閱 [pi/README.md](https://github.com/alexgreensh/token-optimizer/blob/main/pi/README.md)。

### 方法三：手動安裝腳本（Pi 或一般環境）

```bash
# 下載並執行安裝腳本
cd /path/to/token-optimizer
bash install.sh --pi
```

## 驗證安裝

### 基本檢查

```bash
# 執行健康檢查
quick

# 執行完整安裝檢查（評分最高 10 分）
doctor
```

### 功能測試

```bash
# 查看上 30 天的節省情況
python3 measure.py compression-stats --days 30

# 開啟儀表板
dashboard
```

### 審計與診斷

```bash
# 執行完整審計（使用 6 個平行代理）
/token-optimizer

# 查看品質分析
quality

# 查看趨勢分析
trends
```

## 測試步驟

### 1. 確認壓縮功能運作

**Delta 模式測試**（重新讀取檔案僅返回差異）

```bash
# 修改一個檔案
# 當 AI 重新讀取該檔案時，應該只返回差異而非完整內容
# 預期節省：~20%
```

**結構映射測試**（未變化的檔案返回結構骨架）

```bash
# 當 AI 重新讀取已讀取的程式碼檔案時
# 應該只返回函式簽名、類別階層、import 等結構資訊
# 預期節省：~30%（每檔案最高 99%）
```

### 2. 測試 Bash 輸出壓縮

```bash
# 執行測試命令
pytest 或 cargo test 或 npm test

# 預期：564 token 的 pytest 輸出壓縮為 115 token
# 節省：~80%
```

### 3. 測試搜尋結果壓縮

```bash
# 執行 grep 搜尋
grep -r "pattern" .

# 預期：僅顯示每個檔案的前 3 個匹配結果（前 20 個檔案）
# 節省：~15%
```

### 4. 測試迴圈偵測

```bash
# 模擬 AI 重複執行相同命令
# 預期：在 AI 陷入 retry loop 前發出警告
```

### 5. 測試品質評分

```bash
# 觀察儀表板中的品質分數
# 隨著語境填滿，品質應從 S 級降至 F 級
```

## 驗證步驟

### 1. 確認 token 節省

```bash
# 查看壓縮統計
python3 measure.py compression-stats --days 30

# 預期結果：
# - 記錄的行動：$78.59（4,945 個事件的計費 token 變化）
# - 模型路由：$422.88（使用凍結的預工具組比較）
# - 避免重複讀取：$60.69
# - 其他估計：$35.56
# 總計：約 $597.72（API 速率等效價值）
```

### 2. 確認檢查點功能

```bash
# 列出可重新開啟的冷會議
python3 measure.py resume-lean

# 預期：顯示已存檔的會議檢查點
```

### 3. 確認儀表板數據

```bash
# 開啟儀表板
python3 measure.py dashboard --user

# 檢查項目：
# - 每輪 token 分解
# - 四個定價層級的費用
# - 快取分析（TTL 混合和命中率）
# - 品質分數（每個會議）
# - 子代理費用分解
# - 節省追蹤器
```

### 4. 確認資料庫完整性

```bash
# 檢查 SQLite 資料庫
sqlite3 ~/.claude/token-optimizer/snapshots/trends.db "SELECT * FROM sessions LIMIT 5;"

# 預期：看到完整的會議記錄
```

### 5. 確認漸進式揭露

```bash
# 列出已存檔的工具結果
python3 measure.py expand --list

# 檢索特定結果
python3 measure.py expand <tool-use-id>

# 搜尋已存檔結果
python3 measure.py expand --search "ERROR"

# 預期：完整輸出可檢索，不重複壓縮
```

## 核心技術原理

### 1. 壓縮機制

**PreToolUse hooks** - 在讀取進入語境前攔截：

- 如果檔案已讀取，僅返回差異
- 如果為程式碼檔案重新讀取，返回結構骨架

**PostToolUse hooks** - 壓縮 CLI 輸出：

- 壓縮常用命令輸出（lint、log tails、tree、docker pull、測試運行等）
- 完整原始版本存檔到磁碟
- 記錄壓縮事件到 SQLite

### 2. 檢查點系統

在自動壓縮前，Token Optimizer 會：

1. 捕捉會議狀態（活躍任務、關鍵決策、修改檔案、git branch、最近讀取）
2. 儲存檢查點到 SQLite
3. 壓縮時保留關鍵資訊
4. 恢復時自動還原重要內容

### 3. 活動模式偵測

使用最後 10 個工具呼叫分類會議為五種模式：

- Code（程式碼）
- Debug（除錯）
- Review（審查）
- Infra（基礎設施）
- General（一般）

模式影響壓縮優先級，確保重要內容不被壓縮。

### 4. 決策提取

從工具輸出中實時偵測決策陳述：

- 儲存到會議資料庫
- 壓縮時作為 CRITICAL DECISIONS 注入
- 確保壓縮後決策不遺失
- 限制：每場會議最多 10 個決策

### 5. 品質評分系統

**資源健康**（Resource Health）：
- 語境填滿程度
- 絕對浪費 token 數
- 判斷距離效能下降邊緣有多遠

**會議效率**（Session Efficiency）：
- 過期讀取
- 膨脹結果
- 決策密度
- 代理效率
- 判斷 token 是否有效工作

**評分等級**：
- **S** (90-100): 高峰效率
- **A** (80-89): 健康，可微調
- **B** (70-79): 開始退化
- **C** (55-69): 顯著浪費
- **D** (40-54): 嚴重問題
- **F** (0-39): 語境腐壞，需要立即行動

## 配置選項

### 環境變數

```bash
# 禁用 Bash 壓縮
export TOKEN_OPTIMIZER_BASH_COMPRESS=0

# 禁用搜尋壓縮（包含在 Bash 壓縮中）
# 無獨立開關

# 禁用品質提示
export TOKEN_OPTIMIZER_QUALITY_NUDGES=0

# 禁用迴圈偵測
export TOKEN_OPTIMIZER_LOOP_DETECTION=0

# 調整語境觸發點（預設 25）
export TOKEN_OPTIMIZER_VERBOSITY_MIN_FILL=25

# 禁用 UserPromptSubmit hook
export TOKEN_OPTIMIZER_HOOKS_USERPROMPTSUBMIT=0

# 調整重複失敗閾值（預設 3）
export TOKEN_OPTIMIZER_FAIL_STREAK_THRESHOLD=3
```

### 自定義命令過濾器

```toml
# 位置：<runtime-home>/token-optimizer/command-filters.toml
# 或透過 TOKEN_OPTIMIZER_COMMAND_FILTERS 覆蓋路徑

# 新增只讀命令到壓縮處理程序
[filters.add]
my-tests = { command = "cargo test", handler = "pytest" }
my-lint = { command = "ruff check", handler = "lint" }

# 排除不想要的命令（支援 glob 模式）
[filters.exclude]
commands = ["git status", "ls -la"]
```

## 效能數據

### 節省統計（基於 2026-11-01 的 30 天快照）

**總節省**: 約 $597.72（API 速率等效價值）

- **Logged actions**: $78.59（4,945 個事件的計費 token）
- **Model routing**: $422.88（模型路由優化）
- **Repeat reads avoided**: $60.69（避免的重複讀取）
- **Other estimates**: $35.56（其他估計）

**Token 節省**: 24.80M tokens（9,831,072 計費 + 14,966,284 估計）

- 約佔花費 + 省下的 8%
- 286.22M 花費 + 24.80M 節省 = 311.02M

**會議數量**: 1,644 場主要工作會議 + 3 場委派會議

## 安全與隱私

### 零網路通訊量

- 無分析
- 無遠端通訊
- 無產品資料離開機器
- 所有計量事件為本地 SQLite 表格

### 資料保留

- 每個會議資料庫：`~/.claude/token-optimizer/snapshots/session-store/<session>.db`
  - 8 張表格追蹤檔案讀取、工具輸出、命令輸出、快取內容等
  - 50MB 上限每個會議
  
- 趨勢資料庫：`~/.claude/token-optimizer/snapshots/trends.db`
  - 7 張表格追蹤會議歷史、每日彙總、技能/模型/子代理使用、節省事件等
  - 按 session UUID 索引，支援 O(log n) 連接

### 完整性驗證

安裝腳本驗證：
1. 解析最新 GitHub Release tag
2. 檢查出該 tag
3. 從同一 release 獲取 CHECKSUMS.sha256
4. 驗證每個腳本檔案
5. 離線驗證確保無法同時替換程式碼和檢查碼

## 常見問題

### 會降低我的語境品質嗎？

不會。結構優化僅移除真正未使用的組件。主動壓縮控制可透過單一命令或環境變數禁用。品質評分系統即時追蹤退化。

### 會破壞提示快取嗎？

不會。Token Optimizer 從未觸碰語境中已有的內容。它處理新進入視窗的內容和壓縮邊界。您的快取前綴保持完整，意味著每次轉儲節省更多：每輪較少的輸入，每輪向前的較便宜快取讀取。

### 會發送任何資料到遠端嗎？

無分析，無遠端通訊端，無產品資料離開您的機器。計量事件是擁有的本地 SQLite 行。零網路呼叫。

### 會傷害我的會議嗎？

不會。所有 hooks 為非阻斷式，採用 fail-open 設計。如果 Token Optimizer 腳本錯誤，您的命令正常運行。

### 有任何執行時依賴項嗎？

無。Claude Code 和 Codex 上純 Python stdlib。OpenCode 和 OpenClaw 上無執行時依賴項的 TypeScript。

## 解除安裝

Token Optimizer 是增量式和可逆的。每個執行時都有乾淨的解除安裝，僅移除已安裝的內容，保留您的 hooks、設定和會議資料。

**最快的路徑**（Claude Code plugin 安裝）：

```bash
/plugin uninstall token-optimizer@alexgreensh-token-optimizer
```

**詳細每執行時的步驟請參閱**：[docs/uninstall.md](https://github.com/alexgreensh/token-optimizer/blob/main/docs/uninstall.md)

## 參考文檔

- [官方文件](https://alexgreensh.github.io/token-optimizer/)
- [快速開始（2 分鐘）](https://alexgreensh.github.io/token-optimizer/start/quickstart/)
- [CLI 完整參考](https://alexgreensh.github.io/token-optimizer/reference/cli/)
- [壓縮功能說明](https://alexgreensh.github.io/token-optimizer/features/active-compression/)
- [品質訊號](https://alexgreensh.github.io/token-optimizer/features/quality-signals/)
- [記憶體健康](https://alexgreensh.github.io/token-optimizer/features/memory-health/)
- [儀表板功能](https://alexgreensh.github.io/token-optimizer/features/dashboard/)
- [教練模式](https://alexgreensh.github.io/token-optimizer/features/token-coach/)

## 授權

**PolyForm Noncommercial 1.0.0**，加上書面 [小型企業許可](LICENSE-SMALL-BUSINESS.md)。源碼可用。

### 個人/愛好/研究/教育？

直接使用。完整源碼，本地運行，無需購買授權。這包括您自己的開源側專案。

### 小型企業（少於 5 人且月營收低於 $20k）？

免費商業授權，書面：[LICENSE-SMALL-BUSINESS.md](LICENSE-SMALL-BUSINESS.md)。

### 較大公司/商業使用？

聯繫 [Alex Greenshpun](https://linkedin.com/in/alexgreensh) 或 me@alexgreenshpun.com。

**作者**: Alex Greenshpun  
**GitHub**: [alexgreensh/token-optimizer](https://github.com/alexgreensh/token-optimizer)  
**最後更新**: 2026-11-28
