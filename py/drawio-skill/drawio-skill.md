# drawio-skill 技術報告

**生成日期**: 2026-12-26  
**來源**: https://github.com/agents365-ai/drawio-skill  
**作者**: Agents365-ai

## 1. 概述

**drawio-skill** 是一個將自然語言和真實系統源碼轉換為可持續維護的 `.drawio` 架構圖模型的技能。它支援 **Claude Code、Cursor、Copilot、OpenClaw、Codex、Autohand Code、Hermes** 等任何兼容 [Agent Skills](https://agentskills.io) 規範的 agent。

除了生成與導出，它還能：
- 保留人工佈局的增量同步
- 從同一模型投影多種視圖
- 執行架構規則
- 查詢依賴
- 模擬故障傳播
- 發布無外部依賴的互動講解頁

### 核心功能

| 功能 | 說明 |
|------|------|
| **從文字開始** | 描述需求，得到可編輯的 `.drawio` 檔案 |
| **Mermaid 轉 .drawio** | 支援 28 種標準圖形（mindmap、gantt、timeline、journey、pie、sankey、kanban） |
| **白板上圖** | 白板和照片 → 可編輯圖表（`raster2drawio.py`） |
| **11 種圖形預設** | ER 圖、UML 類圖、序列圖、C4、架構圖、ML/深度學習、流程圖、SysML、BPMN、網絡拓撲、跨職能泳道圖 |
| **真實系統來源** | Python/JS/TS/Go/Rust 項目、IaC（Terraform/K8s/Docker）、SQL DDL、OpenAPI、AsyncAPI、Protobuf、GitHub/GitLab CI |
| **確定性引擎** | 序列圖自動計算 lifeline 與激活條；多頁 C4 模型支援點擊下鑽 |
| **架構數位孿生** | Diagram IR：語義、來源與幾何分離；同一模型生成 5 種可下鑽視圖 |
| **增量同步** | `diagramctl sync` 只更新變化的節點和關係，保留手調座標、樣式與註解 |
| **Diagram-as-Test** | YAML/JSON 架構規則，配 GitHub Action 在每個 PR 上強制檢查 |
| **查詢、體檢、What-if** | 查詢元件/owner/調用路徑，發現單點與高耦合，模擬節點故障傳播 |
| **漂移與歷史** | 彩色 diff；架構隨 git 歷史成長的時間軸播放 |
| **分享與換膚** | 互動式 HTML 查看器、PowerPoint、資料流動畫 SVG、Mermaid 或 Markdown 導出 |
| **官方形狀搜尋** | 10,000+ 官方 draw.io 形狀精確解析（AWS/Azure/GCP/K8s/UML/BPMN） |
| **AI/LLM 品牌圖標** | 311 個品牌（OpenAI、Claude、Gemini、Mistral、Qwen...）+ 18 個資料儲存品牌 |
| **統一 CLI** | `diagramctl doctor/build/sync/views/query/test/review/whatif/story/publish/transform` |

## 2. 安裝步驟（Step-by-Step）

### Step 1：安裝 draw.io 桌面版 CLI

draw.io 桌面版是技能的核心依賴，用於圖表導出。不同平台的安裝命令如下：

| 平台 | 安裝命令 | 驗證命令 |
|------|----------|----------|
| **macOS** | `brew install --cask drawio` | `drawio --version` |
| **Windows** | [下載安裝包](https://github.com/jgraph/drawio-desktop/releases) | `"C:\Program Files\draw.io\draw.io.exe" --version` |
| **Linux** | 從 [releases](https://github.com/jgraph/drawio-desktop/releases) 下載 `.deb`/`.rpm` | `sudo apt install xvfb`（無頭導出需） |

**重要注意事項**：
- **推薦 ≥ 30 版本**：解鎖 Mermaid → `.drawio` 轉換和 ELK `--layout` 佈局（≤ 29 兩者均不可用）
- **WSL2 環境**：CLI 是通過 `/mnt/c` 訪問的 Windows 桌面版 exe，Skill 會自動識別
- **無頭導出**：Linux 伺服器無顯示器時需安裝 `xvfb`

> **佐證來源**：[docs/INSTALL_CLI.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/INSTALL_CLI.md)、[README_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/README_CN.md)

#### Step 1.1：macOS 安裝

```bash
# 推薦方式 — Homebrew
brew install --cask drawio

# 驗證安裝
drawio --version
```

#### Step 1.2：Windows 安裝

```powershell
# 從官方 Releases 下載安裝包
# https://github.com/jgraph/drawio-desktop/releases

# 安裝後驗證（PowerShell）
"C:\Program Files\draw.io\draw.io.exe" --version
```

Skill 會自動定位該可執行檔案（`scripts/drawio_cli.py`：先試兩個 PATH 名稱，再試兩個預設安裝目錄）。若裝在其他位置，請把該目錄加入 PATH。

#### Step 1.3：Linux 安裝

```bash
# 下載 .deb 或 .rpm 包
# https://github.com/jgraph/drawio-desktop/releases

# Ubuntu/Debian
sudo apt install xvfb  # 無頭導出需要
xvfb-run -a drawio --version

# CentOS/RHEL
sudo yum install drawio
```

### Step 2：安裝技能

#### Step 2.1：使用 skills CLI（推薦）

對於任何 Agent（Claude Code、Cursor、Copilot 等）：

```bash
# 全局安裝
npx skills add Agents365-ai/drawio-skill -g

# 指定 agent 安裝
npx skills add Agents365-ai/drawio-skill -g --agent claude-code
```

#### Step 2.2：手動安裝

若需手動安裝，請先將 repo 克隆到固定路徑，再將 skill 子目錄連結到宿主 skills 根目錄。

```bash
# 克隆到固定路徑（目標路徑必須尚未存在）
mkdir -p ~/src
git clone https://github.com/Agents365-ai/drawio-skill.git ~/src/drawio-skill

# 連結到 Claude Code 的 skills 根目錄
mkdir -p ~/.claude/skills
ln -s ~/src/drawio-skill/skills/drawio-skill ~/.claude/skills/drawio-skill

# 或者使用複製（針對不支持符號連結的宿主）
mkdir -p ~/.claude/skills
cp -R ~/src/drawio-skill/skills/drawio-skill ~/.claude/skills/drawio-skill
```

**重要提示**：
- 宿主入口必須讓 `SKILL.md` 直接可見：`<skills root>/drawio-skill/SKILL.md`
- **不要**將倉庫根目錄克隆進 skills 目錄
- 常見宿主路徑：
  - `~/.claude/skills/`（Claude Code）
  - `.claude/skills/`（Claude Code 項目）
  - `~/.config/opencode/skills/`（Opencode）
  - `~/.openclaw/skills/`（OpenClaw）
  - `~/.agents/skills/`（Codex）
  - `~/.autohand/skills/`（Autohand Code 全域）
  - `<project>/.autohand/skills/`（Autohand Code 項目級）

> **佐證來源**：[docs/INSTALL_SKILL.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/INSTALL_SKILL.md)

### Step 3：驗證安裝

#### Step 3.1：基本驗證

完成安裝後，執行以下命令驗證：

```bash
# 檢查 draw.io CLI 版本
drawio --version
# 或 Windows
"C:\Program Files\draw.io\draw.io.exe" --version

# 確認技能已安裝
npx skills list | grep drawio
```

#### Step 3.2：功能測試

使用以下提示詞測試技能：

```text
畫一個簡單的正則表達式引擎流程圖，包含以下步驟：
1. 接收輸入字串
2. 編譯正則表達式
3. 掃描字串
4. 匹配成功則輸出結果
5. 匹配失敗則返回錯誤
```

技能應該：
1. 生成 `.drawio` 檔案
2. 調用 `drawio` CLI
3. 提供預覽圖片或瀏覽器降級連結

#### Step 3.3：完整測試命令

```bash
# 診斷
python3 skills/drawio-skill/scripts/diagramctl.py doctor

# 創建可重用的語義副車
python3 skills/drawio-skill/scripts/diagramctl.py build ./infra --from terraform \
  --group --ir-output architecture.ir.json -o architecture.drawio

# 保持手動位置/樣式，同時同步源代碼變化
python3 skills/drawio-skill/scripts/diagramctl.py sync architecture.drawio ./infra \
  --from terraform -o
```

## 3. 測試步驟

### Test 1：基本流程圖測試

```text
畫一個微服務電商架構圖，包含 Mobile/Web/Admin 客戶端，API Gateway（含認證 + 限流 + 路由），
Auth/User/Order/Product/Payment 微服務，Kafka 消息隊列，Notification 服務，
以及 User DB / Order DB / Product DB / Redis Cache / Stripe API
```

**預期結果**：
- 生成包含所有指定元件的架构图
- 元件之間有正確的連線關係
- 使用官方 AWS/Azure/GCP/K8s 圖標

**驗證方法**：
```bash
# 查看生成的檔案
ls -la architecture.drawio

# 導出 PNG 查看
drawio architecture.drawio -f png -o architecture.png

# 或開啟互動式 HTML
python3 skills/drawio-skill/scripts/drawiohtml.py architecture.drawio -o architecture.html
```

### Test 2：Mermaid 轉 .drawio 測試

```text
用 Mermaid 畫一個看板圖，包含以下欄位：需求池、待辦、進行中、已完成
```

**預期結果**：
- 生成包含 4 個列的看板圖
- 使用官方 draw.io 的 Kanban 形狀
- 可編輯的 XML 格式

**驗證方法**：
```bash
# 查看生成的檔案
cat kanban.drawio

# 導出 PNG
drawio kanban.drawio -f png -o kanban.png
```

### Test 3：AI 品牌圖標測試

```text
畫一個多供應商 LLM 應用架構圖，包含 OpenAI、Claude、Gemini、Mistral、Llama 等模型，
以及 LangChain、HuggingFace 等框架
```

**預期結果**：
- 正確渲染 311 個 AI/LLM 品牌圖標
- 每個品牌 logo 都是真實的官方圖標，而非方塊
- 圖標大小一致，排版整齊

**驗證方法**：
```bash
# 使用 aiicons.py 生成圖標引用
python3 skills/drawio-skill/scripts/aiicons.py "claude" --json

# 或使用 embed 模式（自包含 data URI）
python3 skills/drawio-skill/scripts/aiicons.py "openai" --embed
```

### Test 4：增量同步測試

```text
在現有的微服務架構圖中新增一個「監控服務」，連接到所有微服務
```

**預期結果**：
- 只更新變化的節點和關係
- 保留手動調整的座標、樣式與註解
- 新增元件使用預設樣式

**驗證方法**：
```bash
# 執行同步
python3 skills/drawio-skill/scripts/diagramctl.py sync architecture.drawio ./infra \
  --from terraform -o

# 比較變更
python3 skills/drawio-skill/scripts/drawiodiff.py v1.drawio v2.drawio -o drift.json
```

## 4. 驗證步驟

### Validation 1：架構規則驗證

```bash
# 使用 YAML/JSON 架構規則進行驗證
python3 skills/drawio-skill/scripts/validate.py architecture.drawio \
  --score              # 評分模式
  # 或
python3 skills/drawio-skill/scripts/validate.py architecture.drawio \
  --strict             # 嚴格模式（CI 門禁）
```

**常見規則**：
- 直連資料庫（不允許）
- 循環依賴
- 孤立節點
- 信任邊界
- 對比度

### Validation 2：CI 集成驗證

在 CI 流程中執行以下命令：

```yaml
# GitHub Actions 範例
- name: Validate draw.io architecture
  run: |
    python3 skills/drawio-skill/scripts/validate.py architecture.drawio --strict
```

### Validation 3：多視圖生成驗證

```bash
# 從同一 IR 生成 5 種可下鑽視圖
python3 skills/drawio-skill/scripts/diagramctl.py build architecture.ir.json \
  --views executive,system,deployment,dataflow,security \
  -o views.drawio
```

**預期結果**：
- 生成 5 個獨立的 `.drawio` 檔案
- 每個檔案對應一種視圖（高管、系統、部署、數據流、安全）
- 所有視圖共享同一個模型

### Validation 4：互動式 HTML 查看器驗證

```bash
# 生成互動式 HTML
python3 skills/drawio-skill/scripts/drawiohtml.py architecture.drawio -o architecture.html

# 開啟瀏覽器
# macOS
open architecture.html
# Linux
xdg-open architecture.html
# Windows
start architecture.html
```

**功能驗證**：
- ✅ 平移/縮放
- ✅ 搜尋元件
- ✅ 點擊下鑽
- ✅ 無障礙支援

## 5. 故障排查

### Problem 1：draw.io CLI 未找到

**症狀**：`drawio --version` 回傳命令未找到

**解決方案**：
```bash
# macOS
brew install --cask drawio
drawio --version

# Windows
# 確認安裝路徑
"C:\Program Files\draw.io\draw.io.exe" --version

# 若安裝到其他位置，加入 PATH
setx PATH "%PATH%;C:\Program Files\draw.io\"
```

### Problem 2：WSL2 環境下 CLI 未識別

**症狀**：Skill 無法找到 draw.io CLI

**解決方案**：
```bash
# WSL2 透過 /mnt/c 訪問 Windows 可執行檔
# 確認 draw.io 在 Windows 上的安裝路徑
ls /mnt/c/Program\ Files/draw.io/draw.io.exe

# 或在 Skill 配置中指定路徑
export DRAWIO_PATH=/mnt/c/Program\ Files/draw.io/draw.io.exe
```

### Problem 3：Linux 無頭導出失敗

**症狀**：`drawio file.drawio -f png` 回傳錯誤

**解決方案**：
```bash
# 安裝 xvfb
sudo apt install xvfb

# 使用 xvfb-run 執行
xvfb-run -a drawio file.drawio -f png -o output.png
```

## 6. 參考文檔

| 文件 | 說明 |
|------|------|
| [docs/INSTALL_CLI_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/INSTALL_CLI_CN.md) | draw.io 桌面版安裝詳解 |
| [docs/INSTALL_SKILL_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/INSTALL_SKILL_CN.md) | 技能安裝詳解 |
| [docs/USAGE_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/USAGE_CN.md) | 使用指南 |
| [docs/CI_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/CI_CN.md) | CI 集成 |
| [docs/STYLE_PRESETS_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/STYLE_PRESETS_CN.md) | 樣式預設 |
| [docs/COMPARISON_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/COMPARISON_CN.md) | 與其他技能對比 |
| [skills/drawio-skill/references/autolayout.md](https://github.com/Agents365-ai/drawio-skill/blob/main/skills/drawio-skill/references/autolayout.md) | 自動佈局參數 |
| [skills/drawio-skill/references/toolbox.md](https://github.com/Agents365-ai/drawio-skill/blob/main/skills/drawio-skill/references/toolbox.md) | 完整工具清單 |
| [skills/drawio-skill/references/shapes.md](https://github.com/Agents365-ai/drawio-skill/blob/main/skills/drawio-skill/references/shapes.md) | 形狀速查表 |
| [CHANGELOG.md](https://github.com/Agents365-ai/drawio-skill/blob/main/CHANGELOG.md) | 版本歷史 |

## 7. 參考網址

### 官方文件

1. **主要 README**  
   - [README_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/README_CN.md)  
   - 完整功能說明與使用範例

2. **安裝文件**  
   - [docs/INSTALL_CLI.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/INSTALL_CLI.md) - draw.io 桌面版安裝  
   - [docs/INSTALL_CLI_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/INSTALL_CLI_CN.md) - 中文安裝指南  
   - [docs/INSTALL_SKILL.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/INSTALL_SKILL.md) - 技能安裝  
   - [docs/INSTALL_SKILL_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/INSTALL_SKILL_CN.md) - 中文安裝指南

3. **使用指南**  
   - [docs/USAGE.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/USAGE.md) - 完整使用說明  
   - [docs/USAGE_CN.md](https://github.com/Agents365-ai/drawio-skill/blob/main/docs/USAGE_CN.md) - 中文使用指南

### 第三方資源

3. **中文技術文章**  
   - [Drawio 中文官網技術文章](https://www.drawio.com.cn/post/268.html)  
   - 8.6k Stars 的开源项目，徹底解放了我的繪圖鼠標！一行描述，秒出專業架構圖！

4. **DeepWiki 文檔**  
   - [Getting Started & Installation](https://deepwiki.com/Agents365-ai/drawio-skill/1.1-getting-started-and-installation)  
   - 自動生成的項目文檔，包含最新安裝與使用步驟

## 8. 授權

- **主要版本（v3.5.2 及之前）**：[MIT](https://github.com/Agents365-ai/drawio-skill/blob/main/LICENSE-MIT)
- **當前版本**：[MITNC-1.0](https://github.com/Agents365-ai/drawio-skill/blob/main/LICENSE)（MIT + NO CLAUDE）
  - 對所有人沿用 MIT 條款
  - 唯獨 Anthropic, PBC 及其關聯公司和產品不獲任何權利
  - 獨立用戶可以用任何工具運行本 skill，包括 Claude Code（第 2(c) 條）

## 9. 作者與支持

- **作者**：Agents365-ai  
- **GitHub**: <https://github.com/Agents365-ai>  
- **Bilibili**: <https://space.bilibili.com/441831884>

## 10. 更新記錄

- **2026-12-26**: 技術報告生成，包含安裝、測試、驗證完整流程
- **v3.5.2+**: 採用 MITNC-1.0 授權
- **v3.5.1 及之前**: MIT 授權

*此技術報告基於 GitHub 倉庫 https://github.com/agents365-ai/drawio-skill 的內容生成，所有技術細節均有官方文檔佐證。*
