# DataHub 技術報告

**生成日期：** 2026-12-16

## 摘要

DataHub 是由 LinkedIn 創建並開放為 Apache 2.0 許可的開源元數據平台，用於將企業數據轉換為可信賴的上下文（trusted context），支援人類與 AI Agent 的決策。DataHub 管理超過 1000 萬個資產，並被 Netflix、Visa、Etsy、Apple 等 3000+ 組織採用。

本文報告涵蓋 DataHub 開源版本的安裝、測試、驗證步驟，包含快速啟動（Quickstart）與完整開發環境設定。

## 一、系統需求

### 1.1 基本需求

| 項目 | 版本/規格 | 備註 |
|------|----------|------|
| Docker | Docker Desktop / Docker for Linux | Windows/Mac 需 Docker Desktop |
| Docker Compose | v2.24.0+ | Linux 系統需要獨立安裝 |
| Python | 3.10+ | 用於 CLI 工具 |
| RAM | 8GB+ | 建議至少 8GB 分配給 Docker |
| CPU | 2-4 核心 | 建議配置 |

### 1.2 完整開發環境需求（從源碼編譯）

| 項目 | 版本 | 用途 |
|------|------|------|
| Java | JDK 17+ | 編譯後端 GMS 服務 |
| Node.js | 22.x | 編譯 React 前端 |
| Yarn | - | 前端依賴管理 |
| pip | - | Python 包管理 |

## 二、安裝步驟

### 2.1 快速啟動安裝（推薦用於測試與元數據匯入開發）

#### 步驟 1：安裝 Python 虛擬環境

```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# 或 Windows
venv\Scripts\activate
```

#### 步驟 2：升級 pip 並安裝 DataHub CLI

```bash
pip install --upgrade pip wheel setuptools
pip install acryl-datahub
```

#### 步驟 3：驗證安裝

```bash
datahub version
```

預期輸出應包含 DataHub CLI 版本資訊。

#### 步驟 4：啟動本地 DataHub 實例

```bash
datahub docker quickstart
```

此命令會自動拉取預先建置的 Docker 影像（MySQL、Elasticsearch、DataHub GMS 後端、DataHub Frontend），並自動啟動所有容器。

### 2.2 完整開發環境設定（用於貢獻程式碼）

#### 步驟 1：複製 DataHub 儲存庫

```bash
git clone https://github.com/datahub-project/datahub.git
cd datahub
```

#### 步驟 2：設定 Python CLI 用於本地元數據匯入

```bash
cd metadata-ingestion/
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip wheel setuptools
./scripts/dev_setup.sh
cd ..
```

#### 步驟 3：選擇性編譯核心元件

**編譯後端（GMS - Generalized Metadata Service）：**

```bash
./gradlew :metadata-service:war:build
```

**編譯前端分發版：**

```bash
./gradlew :datahub-frontend:dist -x yarnTest -x yarnLint
```

> 注意：避免編譯整個專案（包含單元測試套件），因為編譯時間會非常長。

#### 步驟 4：部署本地環境

使用本地編譯的後端與前端影像啟動 Docker 基礎設施：

```bash
./gradlew quickstartDebug
```

或使用 Docker Compose 直接啟動容器。

#### 步驟 5：前端開發熱重新整理（可選）

若開發 React UI 變更，可獨立啟動前端開發伺服器：

```bash
cd datahub-web-react
yarn install
yarn start
```

- 開啟 `http://localhost:3000` 預覽前端變更。

## 三、測試步驟

### 3.1 驗證服務啟動

#### 檢查 DataHub 狀態

```bash
datahub docker check
```

預期輸出應顯示所有容器運行正常：
- datahub-gms（後端）
- datahub-frontend（前端）
- 資料庫服務（MySQL）
- 搜尋服務（Elasticsearch/OpenSearch）
- Kafka 訊息佇列

#### 停止 DataHub 容器

```bash
datahub docker nuke
```

此命令會停止並清理本地 Docker 資源。

### 3.2 測試元數據匯入

#### 執行快速啟動匯入範例

```bash
datahub docker me-ingest
```

此命令會匯入測試用的範例元數據，驗證 DataHub 的元數據攝取功能。

### 3.3 測試 Web UI

1. 開啟瀏覽器訪問：
   - **URL:** `http://localhost:9002`
   - **使用者名稱:** `datahub`
   - **密碼:** `datahub`

2. 驗證以下功能：
   - 成功登入系統
   - 看見 DataHub 儀表板
   - 搜尋功能正常運作
   - 元數據瀏覽功能正常

## 四、驗證步驟

### 4.1 功能驗證清單

| 功能 | 驗證方法 | 預期結果 |
|------|---------|---------|
| 使用者登入 | 使用預設憑證登入 | 成功進入儀表板 |
| 元數據搜尋 | 搜尋測試資料 | 顯示搜尋結果 |
| 數據系譜（Lineage） | 查看欄位系譜 | 顯示欄位間關聯 |
| 元數據匯入 | 執行 ingestion 指令 | 成功匯入並顯示 |
| GraphQL API | 執行查詢 | 返回正確 JSON |
| SDK 存取 | 使用 Python SDK | 成功查詢元數據 |

### 4.2 系統資源驗證

檢查 Docker 容器資源使用：

```bash
docker stats
```

預期檢查項目：
- GMS 容器使用 Java 記憶體（建議 2-4GB）
- Elasticsearch 容器使用記憶體（建議 4GB+）
- Kafka 容器運行穩定

### 4.3 端口衝突驗證

快速啟動配置需要以下端口為空：

| 端口 | 用途 |
|------|------|
| 3306 | MySQL |
| 9200 | OpenSearch（搜尋索引） |
| 9092 | Kafka Broker |
| 9002 | DataHub Web 應用程式 |
| 8080 | DataHub Metadata 服務 |
| 4319 | datahub-gms 管理端點 |

驗證命令：

```bash
# 檢查端口占用
netstat -an | grep -E '3306|9200|9092|9002|8080|4319'
```

### 4.4 記憶體不足錯誤驗證

確保 Docker Desktop 分配至少 8GB RAM。若記憶體不足，Elasticsearch/OpenSearch 和 Java GMS 可能會崩潰。

### 4.5 錯誤診斷驗證

若啟動失敗，檢查日誌：

```bash
# 檢查 GMS 後端日誌
datahub docker logs gms

# 檢查前端日誌
datahub docker logs frontend

# 檢查所有容器
datahub docker logs
```

## 五、故障排除

### 5.1 常見問題

#### 問題 1：容器啟動失敗（記憶體不足）

**症狀：** Elasticsearch 或 GMS 容器快速崩潰
**解決方案：**
1. 增加 Docker Desktop 記憶體分配至 8GB+
2. 減少 Elasticsearch 的 heap 設定
3. 使用 `docker stats` 監控記憶體使用

#### 問題 2：端口衝突

**症狀：** 容器無法啟動，報錯端口已占用
**解決方案：**
1. 使用 `datahub docker nuke` 清理現有容器
2. 檢查並終止占用端口的進程
3. 或修改 `docker-compose.yml` 中的端口映射

#### 問題 3：Kafka 啟動失敗

**症狀：** Kafka 容器無法正常啟動
**解決方案：**
1. 檢查 Kafka 日誌
2. 確認 ZooKeeper 和 Schema Registry 正常運行
3. 重新啟動 Kafka 容器：`docker compose up -d kafka`

### 5.2 快速診斷命令

```bash
# 檢查所有容器狀態
docker ps -a

# 查看特定容器狀態
docker ps --filter "name=datahub"

# 查看容器日誌
docker logs <container_name>

# 停止並清理所有 DataHub 容器
datahub docker nuke

# 重新啟動
datahub docker quickstart
```

## 六、部署模式比較

| 特性 | 快速啟動（Quickstart） | 完整開發環境 | Kubernetes（Helm） |
|------|---------------------|-------------|-------------------|
| 適用對象 | 測試、開發、小型團隊 | 貢獻者、整合開發 | 生產環境 |
| 設定時間 | < 2 分鐘 | 15-30 分鐘 | 30+ 分鐘 |
| 記憶體需求 | 8GB+ | 8GB+ | 16GB+ |
| 編譯需求 | 無 | JDK 17+ + Node.js | 無 |
| 持續整合 | 適中 | 高 | 高 |
| 熱重新整理 | 否 | 是（前端） | 否 |

## 七、整合與擴展

### 7.1 150+ 整合支援

DataHub 支援以下主要平台整合：

| 類別 | 平台 |
|------|------|
| 數據倉儲 | Snowflake, BigQuery, Databricks, Redshift |
| 數據轉換 | dbt |
| 數據視覺化 | Looker, Tableau, Power BI |
| 工作流 | Airflow |
| 儲存 | Amazon S3 |
| 數據同步 | Fivetran |

### 7.2 自訂連接器開發

若缺少所需來源，可建置自訂連接器：

```bash
# 查看自訂匯入來源範例
./metadata-ingestion/docs/developing_ingestion_plugins.md
```

**DataHub Skills** 可協助 AI 程式碼助理規劃與審查自訂連接器。

### 7.3 AI Agent 整合

- **MCP Server** - 官方 Model Context Protocol 伺服器
- **Analytics Agent** - 基於 DataHub 目錄的開源分析 Agent
- 支援自然語言查詢，返回 SQL、結果與圖表

## 八、資源與參考

### 8.1 官方資源

- **官方文檔：** https://docs.datahub.com/
- **快速啟動指南：** https://docs.datahub.com/docs/quickstart
- **開發者指南：** https://docs.datahub.com/docs/developers
- **整合文檔：** https://docs.datahub.com/integrations
- **社群：** https://datahub.com/slack/
- **YouTube：** https://www.youtube.com/@DataHubCloud

### 8.2 生態系統

- [Analytics Agent](https://github.com/datahub-project/analytics-agent) - 開源分析 Agent
- [MCP Server](https://github.com/acryldata/mcp-server-datahub) - 官方 MCP 伺服器
- [DataHub Skills](https://github.com/datahub-project/datahub-skills) - Agent 技能套件

### 8.3 客戶案例

DataHub 被 Netflix、Visa、Etsy、Slack、Apple、FIS、Miro 等 3000+ 組織採用。

## 九、回報與貢獻

- **回報問題：** https://github.com/datahub-project/datahub/issues
- **功能請求：** https://datahubspace.slack.com/archives/C02FWNS2F08
- **貢獻指南：** https://github.com/datahub-project/datahub/blob/master/CONTRIBUTING.md

## 附錄 A：快速命令參考

```bash
# 安裝
pip install acryl-datahub

# 啟動
datahub docker quickstart

# 檢查狀態
datahub docker check

# 停止
datahub docker nuke

# 匯入測試資料
datahub docker me-ingest

# 驗證版本
datahub version

# 查看日誌
datahub docker logs
```

## 附錄 B：端口配置

| 端口 | 服務 | 說明 |
|------|------|------|
| 3306 | MySQL | 資料庫 |
| 9200 | OpenSearch | 搜尋索引 |
| 9092 | Kafka | 訊息佇列 |
| 9002 | datahub-frontend | Web 應用程式 |
| 8080 | datahub-gms | 元數據服務 |
| 4319 | Spring Actuator | 管理端點 |

**報告結束**
