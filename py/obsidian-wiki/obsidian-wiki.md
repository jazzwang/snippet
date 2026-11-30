# obsidian-wiki 技術報告

**生成日期:** 2026-11-29

## 概述

obsidian-wiki 是一個為 AI 代理（Agents）設計的數位大腦框架，將您的知識以 Obsidian Wiki 格式儲存，讓代理能在不同會話間記住並連結知識。基於 Andrej Karpathy 的 [LLM Wiki 模式](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)，它將您的學習成果編譯成相互連結的 Markdown 頁面，避免每次重複詢問 LLM 或重複執行 RAG。

### 核心概念

- **記憶而非累積**：新知識合併到現有頁面，矛盾會被標記，不會重複
- **增量處理**：只處理新增的內容，而非整個資料庫
- **知識與推論區分**：每項主張標記為 `extracted`（已提取）、`inferred`（推論）或 `ambiguous`（模糊）
- **完全所有權**：純 Markdown 格式，可推送到私有倉庫、在 Obsidian 開啟、可搜尋、可刪除

## 安裝步驟

### 方法一：使用 pip / uv / pipx（推薦）

```bash
# 安裝 Python 套件
pip install obsidian-wiki

# 執行安裝設定
obsidian-wiki setup --vault /路徑/到您的/數位/大腦
```

或使用 uv：
```bash
uv tool install obsidian-wiki
obsidian-wiki setup --vault /路徑/到您的/數位/大腦
```

或使用 pipx：
```bash
pipx install obsidian-wiki
obsidian-wiki setup --vault /路徑/到您的/數位/大腦
```

> **注意**：不要使用 `uvx obsidian-wiki setup`，因為 `uvx` 會使用一次性環境，設定會將技能連結到已安裝的套件。當環境被丟棄時，所有技能連結都會失效。如必須使用，請改用 `uvx obsidian-wiki setup --copy` 來複製技能檔案。

### 方法二：讓 AI 代理自行設定

無需終端機指令，只需告訴代理：

```text
https://github.com/Ar9av/obsidian-wiki — set up my wiki
```

代理會自動讀取 `skills/wiki-setup/SKILL.md` 並執行完整設定。

### 方法三：使用 git clone

```bash
git clone https://github.com/Ar9av/obsidian-wiki.git
cd obsidian-wiki
bash setup.sh
```

`setup.sh` 會詢問倉庫路徑，寫入設定並將技能連結到所有代理。

## 驗證安裝

### 檢查設定是否正確

```bash
obsidian-wiki doctor
```

此命令會檢查：
- 損壞的設定
- 過時的安裝
- 錯誤的倉庫狀態

可加入 `--json` 參數以取得機讀取輸出。

### 確認技能已安裝

```bash
obsidian-wiki info
```

此命令會顯示解析後的路徑和已安裝的技能清單。

## 測試步驟

### 1. 建立測試倉庫

```bash
mkdir -p /路徑/到您的/測試/倉庫
cd /路徑/到您的/測試/倉庫
```

### 2. 初始化 Wiki

```bash
obsidian-wiki setup --vault /路徑/到您的/測試/倉庫
```

### 3. 確認結構已建立

```bash
ls -la
# 應該看到 index.md, log.md 等檔案
ls -la _meta/
# 應該看到 owner.md, todo-index.md 等檔案
```

### 4. 測試基本功能

#### 測試記憶注入（Session Start）

啟動一個新的 AI 代理會話，應該能看到：
- 擁有者檔案（owner profile）
- 開啟的線程
- 最近的倉庫活動

#### 測試知識儲存

在代理中執行：

```text
/wiki-capture
```

這應該會掃描當前的對話，提取 bug 和技巧，在 60 秒內寫入結構化的草稿檔案。

#### 測試知識查詢

```text
/wiki-query 關於 rate limiting 我都知道什麼？
```

答案應該包含 `[[wikilink]]` 引用，而非模糊的猜測。

#### 測試知識更新

```text
/wiki-update
```

這會從當前專案中提煉知識並寫入倉庫。

## 驗證步驟

### 1. 驗證記憶持久化

#### 1.1 檢查記憶體表面（Memory Surface）

```bash
# 查看記憶檔案
cat /路徑/到您的/倉庫/index.md
cat /路徑/到您的/倉庫/log.md
cat /路徑/到您的/倉庫/hot.md
```

這些檔案應該包含：
- 標題、標籤和摘要
- 來源資訊
- 時間戳（使用設定的時區）

#### 1.2 檢查擁有者檔案

```bash
cat /路徑/到您的/倉庫/_meta/owner.md
```

應該包含：
- 語言偏好
- 語氣和風格設定
- 避免使用的內容

#### 1.3 檢查待辦事項索引

```bash
cat /路徑/到您的/倉庫/_meta/todo-index.md
```

應該包含當前未完成的任務。

### 2. 驗證會話鉤子（Session Hooks）

```bash
obsidian-wiki hooks status
```

應該顯示：
- `wiki-session-recap.sh` - 會話開始時執行，注入記憶
- `wiki-stop-capture.sh` - 會話結束時執行，提示快速捕捉

```bash
obsidian-wiki hooks install
```

如果鉤子未安裝，執行此命令安裝它們。

### 3. 驗證多倉庫支援（如適用）

#### 3.1 建立多個倉庫設定

```bash
# 預設倉庫
obsidian-wiki setup --vault /路徑/到您的/預設/倉庫

# 工作倉庫
obsidian-wiki setup --vault /路徑/到您的/工作/倉庫 --name work
```

#### 3.2 測試倉庫切換

```text
/wiki-switch new work
```

#### 3.3 測試倉庫路由

```text
@work update wiki
@research save this
wiki-query @personal 關於 MCP security 我都知道什麼？
```

### 4. 驗證網路瀏覽器介面（Web Viewer）

```bash
pip install 'obsidian-wiki[server]'
obsidian-wiki ui
```

應該開啟 `http://127.0.0.1:3114/ui`。

#### 4.1 測試問答功能

在網頁介面中輸入問題，例如：

```text
What do I know about rate limiting?
```

答案應該：
- 來自您的頁面
- 包含引用
- 顯示「值得加入」的缺口列表
- 預設開啟網路搜尋

#### 4.2 測試信箱（Inbox）

在信箱中：
- 放下檔案
- 貼上筆記或截圖
- 加入連結

這些應該等待在 `_raw/` 目錄。

#### 4.3 測試執行動作

```text
/wiki-ingest promote my raw pages
```

應該將 `_raw/` 中的草稿提升為正式的 Wiki 頁面。

### 5. 驗證清理功能

#### 5.1 執行 Lint 檢查

```text
/wiki-lint
```

應該檢查：
- 破損的連結
- 孤兒頁面
- 矛盾

#### 5.2 執行去重

```text
/wiki-dedup
```

應該合併重複的頁面，例如「RSC」和「React Server Components」。

#### 5.3 執行交叉連結

```text
/cross-linker
```

應該將新頁面編織進知識圖譜。

### 6. 驗證 Git 整合（如適用）

如果啟用了 GitHub 同步：

```bash
# 檢查 Git 狀態
git status
git log --oneline
```

應該看到自動同步的 commit，格式為 `sync YYYY-MM-DD HH:MM`。

### 7. 驗證 Python API（如適用）

```python
from obsidian_wiki import Memory

memory = Memory("/路徑/到您的/倉庫")
memory.remember("stack", "Python, FastAPI", confidence=0.9)
memory.add("Postgres was chosen over MySQL for partial indexes.")
results = memory.search("postgres")
recap = memory.recap()
```

### 8. 驗證配置變數

#### 8.1 檢查核心設定

```bash
# 查看全局設定
cat ~/.config/obsidian-wiki/config
```

應該包含：
- `OBSIDIAN_VAULT_PATH` - 倉庫路徑
- `OBSIDIAN_WIKI_REPO` - 倉庫位置
- 其他設定參數

#### 8.2 檢查環境變數

```bash
env | grep OBSIDIAN
```

應該顯示：
- `OBSIDIAN_VAULT_PATH`
- 其他自定義變數

#### 8.3 檢查 .env 檔案（如使用）

```bash
cat ~/.config/obsidian-wiki/.env
```

應該包含：
- `OBSIDIAN_RAW_DIR` - 草稿目錄（預設 `_raw`）
- `OBSIDIAN_CATEGORIES` - 分類目錄
- 其他自定義設定

## 常見問題與解決方案

### 問題 1：技能未安裝

```bash
# 重新執行設定
obsidian-wiki setup --vault /路徑/到您的/倉庫

# 或檢查技能目錄
ls ~/.claude/skills/
ls ~/.codex/skills/
```

### 問題 2：鉤子未安裝

```bash
obsidian-wiki hooks install
```

### 問題 3：倉庫路徑錯誤

```bash
# 修改設定
obsidian-wiki config --set OBSIDIAN_VAULT_PATH /正確/路徑

# 或編輯設定檔案
nano ~/.config/obsidian-wiki/config
```

### 問題 4：Python 套件未安裝

```bash
pip install 'obsidian-wiki[server]'
```

### 問題 5：設定檔未建立

```bash
# 重新建立設定
obsidian-wiki setup --vault /路徑/到您的/倉庫
```

## 配置參數

### 核心參數

| 變數 | 說明 | 預設值 |
|------|------|--------|
| `OBSIDIAN_VAULT_PATH` | **必須**。倉庫的絕對路徑 | — |
| `OBSIDIAN_WIKI_REPO` | 倉庫複製位置（由設定自動設定） | *auto* |
| `OBSIDIAN_SOURCES_DIR` | 要攝取文件的來源目錄（逗號分隔） | *(空)* |
| `OBSIDIAN_CATEGORIES` | Wiki 頁面分類（倉庫中的目錄） | `concepts,entities,skills,references,synthesis,journal` |
| `OBSIDIAN_MAX_PAGES_PER_INGEST` | 每次攝取最大建立/更新頁面數 | `15` |
| `OBSIDIAN_LINK_FORMAT` | `wikilink` → `[[concepts/foo]]` 或 `markdown` → `` [text](path.md) `` | `wikilink` |
| `OBSIDIAN_RAW_DIR` | 倉庫內的草稿目錄 | `_raw` |
| `LINT_SCHEDULE` | 健康檢查頻率 | `weekly` |

### 會鉤子參數

| 變數 | 說明 | 預設值 |
|------|------|--------|
| `WIKI_SESSION_RECAP` | `false` 跳過本次會話的 recap 注入 | *(開啟)* |
| `WIKI_RECAP_MAX_WORDS` | 注入區塊的詞數預算 | `350` |
| `WIKI_STOP_CAPTURE` | `false` 跳過會話結束的捕捉提示 | *(開啟)* |

## 技能命令速查

### 基本技能

| 命令 | 說明 |
|------|------|
| `/wiki-setup` | 初始化 Wiki |
| `/wiki-capture` | 儲存剛才的學習成果 |
| `/wiki-query` | 從倉庫查詢知識 |
| `/wiki-update` | 提煉當前專案的知識 |
| `/wiki-ingest` | 攝取文件或 URL |
| `/wiki-history-ingest` | 攝取 AI 會話歷史 |
| `/wiki-lint` | 檢查破損的連結和孤兒頁面 |
| `/wiki-dedup` | 合併重複頁面 |
| `/wiki-status` | 顯示攝取、待處理和樞紐狀態 |

### 會話管理

| 命令 | 說明 |
|------|------|
| `obsidian-wiki sessions-build` | 建立會話索引 |
| `obsidian-wiki sessions-query` | 查詢會話 |

### 網路介面

| 命令 | 說明 |
|------|------|
| `obsidian-wiki ui` | 開啟本地網路瀏覽器介面 |
| `obsidian-wiki doctor` | 健康檢查 |
| `obsidian-wiki hooks status` | 檢查鉤子狀態 |
| `obsidian-wiki hooks install` | 安裝鉤子 |

## 參考資源

- **[安裝文檔](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/installation.md)** - pip、git clone、代理驅動式設定、多個倉庫
- **[技能參考](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/skills.md)** - 所有 39 個技能和斜線指令
- **[代理相容性](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/agents.md)** - 完整矩陣和每個代理的詳細設定
- **[CLI 參考](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/cli.md)** - 每個 `obsidian-wiki` 子命令
- **[配置](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/configuration.md)** - 設定變數、QMD 語義搜尋、`_raw/` 暫存、GitHub 同步
- **[架構](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/architecture.md)** - 四個攝取階段、倉庫結構、對 Karpathy 模式的改進
- **[Python API](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/python-api.md)** - `from obsidian_wiki import Memory` - 使用倉庫作為代理記憶
- **[記憶體表面](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/memory.md)** - index、log、hot cache、擁有者檔案和待辦事項索引
- **[會話大腦](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/session-brain.md)** - AI 會話歷史的主題圖譜
- **[決策層](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/decisions.md)** - 可選且預設關閉：將小型相關性、攝取篩選和矛盾判斷交由決策模型（TypeSafe Jev）
- **[部署](https://github.com/Ar9av/obsidian-wiki/blob/main/docs/deployment.md)** - 本地網路瀏覽器、通過 MCP 連接代理、自我託管的倉庫（Docker 或 `obsidian-wiki serve`）

## 授權

[MIT](https://github.com/Ar9av/obsidian-wiki/blob/main/LICENSE)

*此技術報告根據 [https://github.com/Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) 內容撰寫，生成日期為 2026-11-29。*
