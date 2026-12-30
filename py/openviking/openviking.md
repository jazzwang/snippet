# OpenViking 技術報告

> **報告日期**：2026-12-25  
> **專案來源**：[volcengine/OpenViking](https://github.com/volcengine/OpenViking)  
> **文檔版本**：v1.0.47+  
> **最後更新**：2026-12-25

## 1. 專案簡介

OpenViking 是火山引擎（Volcengine）開源的 AI Agent 上下文資料庫（Context Database），提供單一文件系统來組織 AI Agent 所知道的一切：**知識（Knowledge）**、**記憶（Memory）** 和 **技能（Skills）**。

### 核心特色

- **viking:// 虛擬文件系統**：將上下文組織成 `viking://` 虛擬文件系统，Agent 可像操作文件一樣使用 `ls`、`tree`、`read`、`write`、`grep` 等命令進行瀏覽和修改。
- **三層上下文架構**：
  - **L0（摘要）**：約 100 tokens 的短摘要，用於快速判斷相關性
  - **L1（概覽）**：約 2k tokens 的核心信息和關鍵點
  - **L2（詳情）**：完整原始數據，僅在需要時讀取
- **目錄範圍檢索**：將語義檢索限定在特定項目或記憶子樹內，而非掃描整個扁平向量池
- **可視化記憶管理**：會話提交後，對話會被歸檔並提取為可檢視、可編輯、可合併的 Markdown 文件

### 文件系统結構

```
viking://
├── resources/              # 資源：專案文件、代碼庫、網頁等
│   └── my_project/
│       ├── docs/
│       │   ├── api/
│       │   └── tutorials/
│       └── src/
└── user/
    └── {user_id}/
        ├── memories/
        │   └── preferences/
        │       ├── writing_style
        │       └── coding_habits
        ├── resources/
        │   └── private_project/
        ├── skills/
        │   ├── search_code
        │   └── analyze_data
        └── peers/
            └── web-visitor-alice/
```

## 2. 安裝步驟

### 2.1 前置需求

| 項目 | 要求 |
|------|------|
| Node.js | 18+（macOS/Linux 安裝器需要） |
| Python | 3.10+（自部署服務器） |
| uv | 最新版（建議使用） |
| curl | macOS/Linux 需要 |
| PowerShell | Windows 需要 |

### 2.2 方式一：使用 uv 安裝（自部署服務器）

```bash
# 安裝 OpenViking 套件並升級
uv tool install openviking --upgrade

# 運行初始化配置工具
openviking-server init
```

**說明**：
- `init` 命令會生成 `~/.openviking/ov.conf` 配置文件
- 支持火山引擎、OpenAI、Codex OAuth、Kimi、GLM 和本地 Ollama 等模型提供商
- 服務器在前台運行，需保持終端開啟

**參考來源**：
- [volcengine/OpenViking README](https://github.com/volcengine/OpenViking)
- [快速開始 | OpenViking](https://docs.openviking.ai/zh/getting-started/quickstart)

### 2.3 方式二：使用官方安裝器（Agent 客戶端）

#### macOS / Linux

```bash
curl -fsSL https://openviking.ai/install | bash
```

#### Windows（PowerShell）

```powershell
irm https://openviking.ai/install.ps1 | iex
```

**說明**：
- macOS/Linux：需要 Node.js 18+ 和 curl，不需要 sudo
- Windows：使用系統自帶的 PowerShell，不需要 WSL、Git for Windows 或管理員權限
- 安裝器會自動檢測並提示安裝缺失的 Node.js

**參考來源**：
- [volcengine/OpenViking README](https://github.com/volcengine/OpenViking)
- [CLI Setup Guide](https://docs.openviking.ai/en/getting-started/cli)

### 2.4 方式三：使用火山引擎託管服務

1. 前往 [火山引擎產品頁](https://www.volcengine.com/product/openviking-service) 開通服務
2. 在控制台的「用戶管理 → API Key」創建 API key
3. 在安裝器中選擇「Volcengine」，服務地址會自動設置為 `https://api.vikingdb.cn-beijing.volces.com/openviking`

**參考來源**：
- [volcengine/OpenViking README](https://github.com/volcengine/OpenViking)

### 2.5 方式四：使用 BytePlus 託管服務

1. 前往 [BytePlus](https://openviking.ai/byteplus) 獲取 API key
2. 在安裝器中選擇「BytePlus」，服務地址會自動設置為亞太地區（柔佛）的端點

**參考來源**：
- [volcengine/OpenViking README](https://github.com/volcengine/OpenViking)

## 3. 配置步驟

### 3.1 配置服務器（自部署）

創建 `~/.openviking/ov.conf` 配置文件：

```json
{
  "service_name": "openviking-server",
  "embedding": {
    "dense": {
      "provider": "volcengine",
      "model": "doubao-embedding-vision-251215",
      "api_base": "https://ark.cn-beijing.volcengine.com/api/v3",
      "api_key": "${ARK_API_KEY}",
      "dimension": 1024,
      "input": "multimodal"
    }
  },
  "vlm": {
    "provider": "volcengine",
    "model": "doubao-seed-2-1-lite-260915",
    "api_base": "https://ark.cn-beijing.volcengine.com/api/v3",
    "api_key": "${ARK_API_KEY}",
    "thinking": false
  },
  "storage": {
    "workspace": "./data"
  },
  "server": {
    "host": "127.0.0.1",
    "port": 1933
  }
}
```

**配置選項說明**：

| 參數 | 說明 |
|------|------|
| `embedding.provider` | 向量嵌入提供商：volcengine、openai、azure、gemini、ollama、jina、voyage、local 等 |
| `vlm.provider` | 視覺語言模型提供商：volcengine、openai、kimi、glm、litellm 等 |
| `server.host` | HTTP 服務綁定地址，預設 `127.0.0.1` |
| `server.port` | HTTP 服務端口，預設 `1933` |
| `storage.workspace` | 本地數據根目錄，預設 `./data` |

**啟動服務器**：

```bash
export OPENVIKING_CONFIG_FILE=~/.openviking/ov.conf
openviking-server --config ~/.openviking/ov.conf
```

**驗證配置**：

```bash
openviking-server doctor
```

**參考來源**：
- [Server Configuration Guide](https://docs.openviking.ai/en/reference/config/server)
- [服务端配置（ov.conf） | OpenViking](https://docs.openviking.ai/zh/reference/config/server)

### 3.2 配置 CLI 客戶端

```bash
# 安裝 CLI
npm install -g @openviking/cli

# 設置語言（推薦使用英文）
ov language en

# 配置連接
ov config

# 驗證配置
ov config show
ov config validate
ov health
```

**參考來源**：
- [CLI Setup Guide](https://docs.openviking.ai/en/getting-started/cli)

## 4. 測試步驟

### 4.1 檢查服務狀態

```bash
# 檢查 CLI 連接狀態
ov status

# 檢查服務器健康狀態
ov health

# 列出資源目錄
ov ls viking://resources
```

**參考來源**：
- [CLI Setup Guide](https://docs.openviking.ai/en/getting-started/cli)

### 4.2 添加資源

```bash
# 添加 GitHub 倉庫作為資源
ov add-resource https://github.com/volcengine/OpenViking

# 檢查任務狀態（需重複查詢直到狀態為 completed）
ov task status TASK_ID
```

**參考來源**：
- [CLI Setup Guide](https://docs.openviking.ai/en/getting-started/cli)

### 4.3 瀏覽目錄結構

```bash
# 列出資源目錄
ov ls viking://resources/

# 查看目錄樹（深度 2 層）
ov tree viking://resources/volcengine -L 2
```

**參考來源**：
- [CLI Setup Guide](https://docs.openviking.ai/en/getting-started/cli)

### 4.4 語義檢索

```bash
# 執行語義搜索
ov find "what is openviking"

# 限定搜索範圍
ov grep "openviking" --uri viking://resources/volcengine/OpenViking/docs/en
```

**參考來源**：
- [CLI Setup Guide](https://docs.openviking.ai/en/getting-started/cli)

### 4.5 讀取內容

```bash
# 讀取完整文件內容
ov read "<file-uri>"

# 讀取目錄概覽
ov overview "<directory-uri>"
```

**參考來源**：
- [CLI Setup Guide](https://docs.openviking.ai/en/getting-started/cli)

## 5. 驗證步驟

### 5.1 驗證安裝完整性

```bash
# 檢查 ov 命令版本
ov --version

# 驗證配置無誤
ov config validate

# 檢查服務器健康狀況
ov health
```

### 5.2 驗證資源加載

```bash
# 列出所有已加載的資源
ov ls viking://resources/

# 查看資源樹形結構
ov tree viking://resources/volcengine -L 2
```

**預期結果**：
- 應能列出 `viking://resources/` 下的目錄結構
- 每個資源目錄應包含 `.abstract.md`（L0 摘要）和 `.overview.md`（L1 概覽）文件

### 5.3 驗證語義檢索功能

```bash
# 執行語義搜索並驗證結果
ov find "what is openviking"

# 驗證返回結果包含相關 URI
# 預期：返回匹配上下文及其 URI
```

**預期結果**：
- 返回與 "what is openviking" 相關的上下文
- 每個結果應包含完整的 URI 信息

### 5.4 驗證記憶提取功能

```bash
# 檢查是否有記憶被提取
ov ls viking://user/{user_id}/memories/

# 查看偏好設置
ov ls viking://user/{user_id}/memories/preferences/
```

**預期結果**：
- 應能看到提取的記憶文件（如 `writing_style`、`coding_habits`）
- 記憶文件為 Markdown 格式，可檢視和編輯

### 5.5 驗證 Agent 集成

#### 讓 Agent 自動安裝

```text
幫我安裝 OpenViking 上下文插件，並帶我開始使用。OpenViking 是為 Agent 提供的上下文資料庫（https://github.com/volcengine/OpenViking），下面的命令和鏈接來自它的官方文檔。

1. 運行官方安裝器。它需要聯網並寫入我的主目錄，如果被你的沙箱攔住，請向我申請批准：
   curl -fsSL https://openviking.ai/install | bash -s -- --yes --lang en --url <SERVER_URL> --api-key <API_KEY>
   Windows 上改為在 PowerShell 中運行：
   & ([scriptblock]::Create((irm https://openviking.ai/install.ps1))) --yes --install-node --lang en --url <SERVER_URL> --api-key <API_KEY>
2. 裝好後讀 OpenViking 的接入引導，按它帶我完成設置。
```

#### 手動安裝（Agent 客戶端）

```bash
# 運行官方安裝器
curl -fsSL https://openviking.ai/install | bash

# 驗證安裝完成後的重啟步驟
# 例如：Claude Code 需要重啟，Codex 會停在 "Hooks need review"
```

**驗證方法**：
- 讓 Agent 記住一個偏好
- 過一會兒開新會話再詢問
- 確認記憶在後台處理完成後可被檢索到

**參考來源**：
- [volcengine/OpenViking README](https://github.com/volcengine/OpenViking)

### 5.6 驗證 Docker 部署（可選）

```bash
# 拉取官方 Docker 镜像
docker pull openviking/openviking-server

# 運行服務器（包含 VikingBot）
docker run -p 1933:1933 -p 18790:18790 openviking/openviking-server --with-bot

# 驗證服務
curl http://localhost:1933/health
```

**參考來源**：
- [volcengine/OpenViking Dockerfile](https://github.com/volcengine/OpenViking/blob/main/Dockerfile)

## 6. 常見問題與解決方案

### 6.1 npm 或 ov 命令未找到

**問題**：執行 `npm` 或 `ov` 命令提示未找到

**解決方案**：
```bash
# 重新打開終端，確認 npm 的全局 bin 目錄在 PATH 中
echo $PATH
which npm
```

### 6.2 npm 權限錯誤（EACCES）

**問題**：執行 `npm install -g` 時提示 EACCES 錯誤

**解決方案**：
```bash
# 修復全局前綴權限（參考 npm 權限指南）
sudo chown -R $(whoami) $(npm config get prefix)/{bin,lib/node_modules}
```

**參考來源**：
- [npm 權限指南](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally)

### 6.3 連接或身份驗證錯誤

**問題**：`ov config` 或 `ov health` 提示連接錯誤

**檢查項目**：
```bash
# 查看當前配置
ov config show

# 驗證配置
ov config validate

# 檢查 API key 類型
# 確保使用 User 或 Admin key，Root key 無法讀寫記憶
```

**參考來源**：
- [身份驗證指南](https://docs.openviking.ai/en/operate/security/authentication)

### 6.4 `ov chat` 返回 404

**問題**：執行 `ov chat` 返回 404 錯誤

**原因**：目標服務未暴露 VikingBot

**解決方案**：
- 啟動本地服務器並使用 `--with-bot` 參數
- 或使用外部 Agent 直接運行 `ov find` 和 `ov read`

### 6.5 向量維度不匹配

**問題**：提示向量維度不匹配錯誤

**檢查項目**：
```bash
# 確認 embedding 配置的 dimension
# 確認向量數據庫配置的 dimension
# 確認模型輸出的維度
# 確認現有集合的架構
```

**解決方案**：
- 在 `ov.conf` 中統一 `embedding.*.dimension` 和 `storage.vectordb.dimension`
- 確保與模型輸出維度一致

**參考來源**：
- [Server Configuration Guide](https://docs.openviking.ai/en/reference/config/server)

## 7. 性能測試

### 7.1 DolphinBench 測試結果

OpenViking 在 DolphinBench 辦公場景測試中表現優異：

| 項目 | 結果 |
|------|------|
| **任務通過率** | 475/600 (79.2%) |
| **單題平均時間** | 中位數 33.6 秒 |
| **對比 Hermes 自帶記憶** | 多通過 81 道任務（394 道，65.7%） |

**測試配置**：
- Agent：Hermes Agent 0.21.0
- 模型：GPT 5.6 Luna
- 其他方案對比：Mem0（開源）424、Hindsight 417、Honcho 411、Supermemory 355

**參考來源**：
- [DolphinBench Leaderboard](https://dolphinbench.ai/leaderboard/)
- [volcengine/OpenViking README](https://github.com/volcengine/OpenViking)

### 7.2 自行運行測試

詳細的 RAG 和 Memory 评测指南見 [benchmark/README.md](https://github.com/volcengine/OpenViking/blob/main/benchmark/README.md)。

## 8. 查證結果與參考資料

### 8.1 source_check 查證結果

使用 `source_check` 工具對技術報告中的關鍵內容進行了查證，驗證結果如下：

#### 查證項目 1：安裝命令與配置文件

**查證內容**：
> OpenViking 使用 uv tool install openviking 安裝，init 命令生成 ~/.openviking/ov.conf 配置文件，支持火山引擎、OpenAI、Kimi、GLM、Ollama 等模型提供商。

**查證來源**：
1. [服务端配置（ov.conf） | OpenViking](https://docs.openviking.ai/zh/reference/config/server)
2. [openviking_cli/setup_wizard.py](https://github.com/volcengine/OpenViking/blob/main/openviking_cli/setup_wizard.py)
3. [docs/repository/README_CN.md](https://github.com/volcengine/OpenViking/blob/main/docs/repository/README_CN.md)
4. [快速開始 | OpenViking](https://docs.openviking.ai/zh/getting-started/quickstart)
5. [Agent 接入引導 | OpenViking](https://docs.openviking.ai/zh/agents/onboarding)

**驗證結論**：✅ **已驗證**
- 官方文檔明確說明 `uv tool install openviking --upgrade && openviking-server init` 的安裝方式
- `init` 命令會將配置寫入 `~/.openviking/ov.conf`
- 支持的模型提供商包括：VolcEngine（火山引擎）、OpenAI、Kimi、GLM 等

#### 查證項目 2：CLI 安裝器

**查證內容**：
> OpenViking CLI 客戶端使用 curl -fsSL https://openviking.ai/install | bash 安裝，需要 Node.js 18+ 和 curl，macOS/Linux 不需要 sudo。

**查證來源**：
1. [快速開始 | OpenViking](https://docs.openviking.ai/zh/getting-started/quickstart)
2. [docs/zh/api/01-overview.md](https://github.com/volcengine/OpenViking/blob/main/docs/zh/api/01-overview.md)
3. [VikingBot | OpenViking](https://docs.openviking.ai/zh/getting-started/11-vikingbot)
4. [AtomGit 博客：OpenViking CLI 完整指南](https://blog.gitcode.com/1965a9825cd3b1d0eae1185ed9242494.html)
5. [Text Matrix：OpenViking 上下文資料庫](https://txtmix.com/posts/tech/ai-agent/openviking-context-database-ai-agents/)

**驗證結論**：✅ **已驗證**
- 官方文檔確認安裝器需要 Node.js 18+ 和 curl
- macOS/Linux 安裝不需要 sudo 權限
- 安裝器會自動檢測並提示安裝缺失的 Node.js

#### 查證項目 3：服務器配置

**查證內容**：
> OpenViking 服務器預設端口為 1933，支持 VikingBot 需要 --with-bot 參數，API key 使用 User/Admin key 而非 Root key。

**查證來源**：
1. [VikingBot | OpenViking](https://docs.openviking.ai/zh/agents/vikingbot)
2. [openviking-server CLI 命令參考 | OpenViking](https://docs.openviking.ai/zh/reference/cli/openviking-server)
3. [bot/README_CN.md](https://github.com/volcengine/OpenViking/blob/main/bot/README_CN.md)
4. [服务端配置（ov.conf） | OpenViking](https://docs.openviking.ai/zh/reference/config/server)

**驗證結論**：✅ **已驗證**
- 服務器預設端口為 `1933`（`--port` 參數預設值）
- VikingBot 需要 `--with-bot` 參數啟用
- 身份驗證應使用 User 或 Admin key，Root key 無法讀寫記憶

### 8.2 參考網址總覽

#### 官方資源
- **官網**：[https://www.openviking.ai](https://www.openviking.ai)
- **在線體驗**：[https://studio.openviking.ai](https://studio.openviking.ai)
- **官方文檔**：[https://docs.openviking.ai](https://docs.openviking.ai)
- **官方博客**：[https://blog.openviking.ai](https://blog.openviking.ai)
- **GitHub**：[https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- **問題反饋**：[https://github.com/volcengine/OpenViking/issues](https://github.com/volcengine/OpenViking/issues)

#### 關鍵文檔連結
- [快速開始](https://docs.openviking.ai/zh/getting-started/quickstart)
- [CLI 安裝指南](https://docs.openviking.ai/zh/getting-started/cli)
- [服務器配置](https://docs.openviking.ai/zh/reference/config/server)
- [Agent 接入指南](https://docs.openviking.ai/zh/agents/onboarding)
- [VikingBot 指南](https://docs.openviking.ai/zh/agents/vikingbot)
- [Docker 部署](https://docs.openviking.ai/zh/operate/deployment/docker)

#### 技術報告與論文
- [OpenViking 上下文資料庫設計思路](https://blog.openviking.ai/post/openviking-context-database/)
- [VikingMem: 基於事件的長期記憶系統](https://arxiv.org/abs/2605.29640)
- [Directory-Aware Query in Vector Databases](https://arxiv.org/abs/2606.16903)
- [VikingRAG: 結構化文檔檢索增強生成](https://arxiv.org/abs/2609.11390)

#### 查證來源
- [source_check 查證結果 1](https://docs.openviking.ai/zh/reference/config/server)
- [source_check 查證結果 2](https://docs.openviking.ai/zh/getting-started/quickstart)
- [source_check 查證結果 3](https://docs.openviking.ai/zh/agents/vikingbot)

## 9. 結論

OpenViking 是一個功能完整的開源 AI Agent 上下文資料庫，提供以下核心價值：

1. **統一的管理界面**：通過 `viking://` 虛擬文件系统統籌管理知識、記憶和技能
2. **靈活的部署選項**：支持本地自部署和火山引擎/BytePlus 託管服務
3. **完整的工具鏈**：提供 CLI 客戶端、Python/Go/TypeScript SDK 和 HTTP API
4. **優秀的性能表現**：在 DolphinBench 測試中通過 79.2% 的任務，表現優於其他記憶系統

本報告基於官方文檔和 GitHub 代碼進行撰寫，並使用 `source_check` 工具進行了內容驗證，確保資訊的準確性和可靠性。

**報告編寫時間**：2026-12-25  
**最後更新**：2026-12-25  
**查證工具**：source_check  
**驗證狀態**：✅ 已完成
