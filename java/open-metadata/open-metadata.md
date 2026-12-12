# OpenMetadata 技術報告

**撰寫日期：** 2026-12-12  
**版本：** 1.0  
**作者：** AI 技術助手

## 摘要

OpenMetadata 是最大且成長最快的開源 AI 上下文層（Context Layer）專案，專為資料編目、元資料管理與治理而設計。本報告提供完整的安裝、測試與驗證步驟，幫助開發者快速部署並驗證 OpenMetadata 系統。

## 1. 系統概觀

### 1.1 專案介紹

OpenMetadata 是為 AI 助手、AI Agent 和所有資料使用者打造的開源平台，提供受信任的資料上下文、組織記憶和業務語義。它將技術元資料、資料品質信號、系譜（lineage）、欄位級系譜、擁有權、使用情況、政策、對話、記憶、詞彙庫、分類、指標、領域、資料合約和資料產品整合到統一的元資料知識圖譜中。

### 1.2 核心功能

| 功能 | 說明 |
|------|------|
| **上下文 (Context)** | 技術、營運、信任、使用和系譜元資料 |
| **語義 (Semantics)** | 透過詞彙庫、指標、分類、領域、政策和知識圖譜提供業務含義 |
| **知識圖譜 (Knowledge Graph)** | 連接資產、欄位、人員、團隊、品質、系譜、政策、記憶、合約和業務概念的關係 |
| **記憶 (Memory)** | 保存對話、AI 線程、決策、假設、運行手冊和可重複使用的記憶塊 |
| **啟用 (Activation)** | MCP、語義搜尋、API、SDK、事件和工作流 |

### 1.3 主要特性

- **150+ 連接器**：支援各種資料來源
- **語義搜尋**：依據含義而非關鍵字搜尋
- **MCP Server**：透過自然語言與元資料圖譜互動
- **API 和 SDK**：Python、TypeScript、Java 等多語言支援
- **Open Standards**：符合 DCAT、PROV-O、OpenLineage、ODCS 等標準

## 2. 環境需求

### 2.1 硬體需求

| 項目 | 最低規格 | 建議規格 |
|------|----------|----------|
| CPU | 2 核心 | 4 核心以上 |
| 記憶體 | 4GB RAM | 8GB RAM 以上 |
| 儲存空間 | 10GB | 20GB 以上 |

### 2.2 軟體需求

| 組件 | 版本 | 說明 |
|------|------|------|
| Docker | 20.10+ | 容器化部署 |
| Docker Compose | 1.29+ | 容器编排 |
| MySQL | 8.0+ | 元資料儲存（建議 8.4.13）|
| Elasticsearch | 9.3+ | 搜尋引擎 |

## 3. 安裝步驟

### 3.1 快速啟動安裝（推薦）

#### 步驟 1：下載快速啟動配置

```bash
# 複製快速啟動目錄
mkdir -p openmetadata-quickstart
cd openmetadata-quickstart

# 下載 docker-compose 配置
curl -L "https://raw.githubusercontent.com/open-metadata/OpenMetadata/main/docker/docker-compose-quickstart/docker-compose.yml" > docker-compose.yml
```

#### 步驟 2：建立必要目錄

```bash
# 建立資料卷目錄
mkdir -p docker-volume/db-data
```

#### 步驟 3：自訂環境變數（可選）

建立 `.env` 檔案來自訂配置：

```bash
# 建立環境變數檔案
cat > .env << 'EOF'
# 基本配置
OPENMETADATA_CLUSTER_NAME=openmetadata
SERVER_PORT=8585
SERVER_ADMIN_PORT=8586
LOG_LEVEL=INFO

# 資料庫配置
MYSQL_ROOT_PASSWORD=password
DB_USER=openmetadata_user
DB_USER_PASSWORD=openmetadata_password

# Elasticsearch 配置
ELASTICSEARCH_HOST=elasticsearch
ELASTICSEARCH_PORT=9200

# JWT 配置
JWT_ISSUER=open-metadata.org
EOF
```

#### 步驟 4：啟動 Docker 容器

```bash
# 啟動所有服務
docker compose up -d

# 查看啟動狀態
docker compose ps
```

**預期輸出：**
```
NAME                    IMAGE                                     STATUS
mysql                   openmetadata_mysql:2.0.0-SNAPSHOT        Up (healthy)
elasticsearch           elasticsearch:9.3.0                      Up (healthy)
execute-migrate-all     openmetadata_server:2.0.0-SNAPSHOT       Completed
openmetadata-server     openmetadata_server:2.0.0-SNAPSHOT       Up
ingestion               openmetadata_ingestion:2.0.0-SNAPSHOT    Up
```

#### 步驟 5：等待服務初始化

執行以下命令監控服務狀態：

```bash
# 監控服務啟動
docker compose logs -f mysql elasticsearch openmetadata-server

# 等待所有服務健康檢查通過
# MySQL 和 Elasticsearch 的 healthcheck 會自動驗證
```

### 3.2 自訂安裝配置

#### 步驟 1：配置 MySQL 參數

在 `docker-compose.yml` 中修改 MySQL 配置：

```yaml
services:
  mysql:
    container_name: openmetadata_mysql
    image: docker.getcollate.io/openmetadata/db:2.0.0-SNAPSHOT
    command: "--sort_buffer_size=10M"
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: your_secure_password
    expose:
      - 3306
    ports:
      - "3306:3306"
    volumes:
      - ./docker-volume/db-data:/var/lib/mysql
    networks:
      - app_net
    healthcheck:
      test: mysql --user=root --password=$$MYSQL_ROOT_PASSWORD --silent --execute "use openmetadata_db"
      interval: 15s
      timeout: 10s
      retries: 10
```

#### 步驟 2：配置 Elasticsearch 參數

```yaml
  elasticsearch:
    container_name: openmetadata_elasticsearch
    image: docker.elastic.co/elasticsearch/elasticsearch:9.3.0
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms1024m -Xmx1024m
      - xpack.security.enabled=false
    networks:
      - app_net
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - es-data:/usr/share/elasticsearch/data
    healthcheck:
      test: "curl -s http://localhost:9200/_cluster/health?pretty | grep status | grep -qE 'green|yellow' || exit 1"
      interval: 15s
      timeout: 10s
      retries: 10
```

#### 步驟 3：配置 OpenMetadata Server

在 `openmetadata-server` 服務中配置以下重要參數：

```yaml
  openmetadata-server:
    container_name: openmetadata_server
    image: docker.getcollate.io/openmetadata/server:2.0.0-SNAPSHOT
    environment:
      # 伺服器端口
      SERVER_PORT: 8585
      SERVER_ADMIN_PORT: 8586
      LOG_LEVEL: INFO
      
      # 認證配置
      AUTHORIZER_CLASS_NAME: org.openmetadata.service.security.DefaultAuthorizer
      AUTHORIZER_REQUEST_FILTER: org.openmetadata.service.security.JwtFilter
      AUTHORIZER_ADMIN_PRINCIPALS: [admin]
      AUTHORIZER_INGESTION_PRINCIPALS: [ingestion-bot]
      
      # 認證提供者
      AUTHENTICATION_PROVIDER: basic
      AUTHENTICATION_ENABLE_SELF_SIGNUP: true
      
      # JWT 配置
      JWT_ISSUER: open-metadata.org
      
      # 資料庫配置
      DB_SCHEME: mysql
      DB_HOST: mysql
      DB_PORT: 3306
      OM_DATABASE: openmetadata_db
      DB_USER: openmetadata_user
      DB_USER_PASSWORD: openmetadata_password
      
      # Elasticsearch 配置
      SEARCH_TYPE: elasticsearch
      ELASTICSEARCH_HOST: elasticsearch
      ELASTICSEARCH_PORT: 9200
      
      # 堆記憶體配置
      OPENMETADATA_HEAP_OPTS: --Xmx1G -Xms1G
      
      # 電子郵件配置（可選）
      AUTHORIZER_ENABLE_SMTP: false
      
      # 網路安全配置
      WEB_CONF_HSTS_ENABLED: false
      WEB_CONF_XSS_PROTECTION_ENABLED: false
```

## 4. 測試步驟

### 4.1 服務健康檢查

#### 步驟 1：檢查 MySQL 健康狀態

```bash
# 查看 MySQL 日誌
docker compose logs mysql

# 預期輸出應該顯示資料庫正常運行
# 包含 "MySQL server started" 或類似訊息

# 直接測試資料庫連接
docker compose exec mysql mysql --user=root --password=password -e "SELECT VERSION();"
```

**預期結果：**
```
+-----------+
| version() |
+-----------+
| 8.4.13    |
+-----------+
```

#### 步驟 2：檢查 Elasticsearch 健康狀態

```bash
# 查看 Elasticsearch 健康狀態
curl http://localhost:9200/_cluster/health?pretty

# 預期輸出：
# {
#   "cluster_name" : "docker-cluster",
#   "status" : "yellow",  # 單節點環境 yellow 是正常的
#   "number_of_nodes" : 1,
#   ...
# }

# 或直接查看日誌
docker compose logs elasticsearch
```

#### 步驟 3：檢查 OpenMetadata Server 健康狀態

```bash
# 等待執行遷移任務完成
# execute-migrate-all 容器會自動執行資料庫遷移

# 檢查遷移完成狀態
docker compose logs execute-migrate-all

# 檢查 Server 健康檢查端點
curl http://localhost:8586/healthcheck

# 預期輸出：
# {
#   "status": "HEALTHY",
#   "version": "2.0.0-SNAPSHOT",
#   ...
# }
```

#### 步驟 4：檢查 Ingestion 服務狀態

```bash
# 查看 Ingestion 服務日誌
docker compose logs ingestion

# 確認 Airflow 服務正常啟動
# 預期的 Airflow 端點：http://localhost:8080
```

### 4.2 功能測試

#### 步驟 1：驗證 API 端點

```bash
# 測試系統配置 API
curl -X GET "http://localhost:8585/api/v1/system/config" \
  -H "Content-Type: application/json" \
  -u admin:admin

# 測試健康檢查 API
curl -X GET "http://localhost:8585/api/v1/health-check"

# 測試元資料 API
curl -X GET "http://localhost:8585/api/v1/tables"
```

**預期結果：** 返回 JSON 格式的 API 響應，包含適當的 HTTP 狀態碼（200 OK）。

#### 步驟 2：測試使用者登入

```bash
# 測試基本認證登入
curl -X POST "http://localhost:8585/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin"}'

# 或使用 JWT 認證
# 獲取 JWT 令牌後用於後續 API 請求
```

#### 步驟 3：測試元資料 CRUD 操作

```bash
# 建立測試表格
curl -X POST "http://localhost:8585/api/v1/tables" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "name": "test_table",
    "description": "測試表格",
    "databaseService": {
      "name": "test_db"
    }
  }'

# 取得測試表格
curl -X GET "http://localhost:8585/api/v1/tables" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# 更新測試表格
curl -X PUT "http://localhost:8585/api/v1/tables" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "id": "TABLE_ID_FROM_PREVIOUS_RESPONSE",
    "name": "test_table_updated",
    "description": "更新的測試表格描述"
  }'

# 刪除測試表格
curl -X DELETE "http://localhost:8585/api/v1/tables" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"id": "TABLE_ID_FROM_PREVIOUS_RESPONSE"}'
```

### 4.3 整合測試

#### 步驟 1：測試資料匯入功能

```bash
# 啟動 Ingestion 服務並測試資料匯入
# 使用 openmetadata-ingestion 套件

# 建立測試連接器
pip install openmetadata-ingestion

# 建立測試配置
cat > test_connector.yaml << 'EOF'
# 建立測試連接器配置
connection:
  connection_type: mysql
  name: test_mysql
  host: localhost
  port: 3306
  user: openmetadata_user
  password: openmetadata_password
  database: test_db

# 配置資料匯入
ingestion:
  enabled: true
  schedule: "*/5 * * * *"  # 每 5 分鐘執行
EOF
```

#### 步驟 2：測試語義搜尋功能

```bash
# 測試語義搜尋 API
curl -X POST "http://localhost:8585/api/v1/search" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "query": "customer data",
    "type": "TABLE"
  }'
```

#### 步驟 3：測試系譜追蹤功能

```bash
# 測試系譜查詢
curl -X GET "http://localhost:8585/api/v1/tables/{table_id}/upstream" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

curl -X GET "http://localhost:8585/api/v1/tables/{table_id}/downstream" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## 5. 驗證步驟

### 5.1 基本功能驗證清單

| 驗證項目 | 預期結果 | 驗證方法 |
|----------|----------|----------|
| MySQL 服務正常運行 | 容器狀態為 Up，健康檢查通過 | `docker compose ps` |
| Elasticsearch 正常運行 | 集群狀態為 yellow 或 green | `curl http://localhost:9200/_cluster/health` |
| OpenMetadata Server 啟動 | API 端點返回 200 OK | `curl http://localhost:8585/api/v1/health-check` |
| Ingestion 服務正常 | Airflow 服務可訪問 | `curl http://localhost:8080` |
| 資料庫遷移完成 | execute-migrate-all 容器已完成 | 檢查日誌輸出 |

### 5.2 安全性驗證

#### 步驟 1：驗證基本認證功能

```bash
# 測試無認證訪問（應被拒絕）
curl http://localhost:8585/api/v1/tables
# 預期：返回 401 Unauthorized

# 測試有認證訪問
curl -X GET "http://localhost:8585/api/v1/tables" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
# 預期：返回 200 OK
```

#### 步驟 2：驗證 JWT 認證

```bash
# 獲取 JWT 令牌
JWT_TOKEN=$(curl -X POST "http://localhost:8585/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin"}' \
  | jq -r '.jwt_token')

# 使用 JWT 進行 API 請求
curl -X GET "http://localhost:8585/api/v1/health-check" \
  -H "Authorization: Bearer $JWT_TOKEN"
```

### 5.3 效能驗證

#### 步驟 1：檢查伺服器資源使用

```bash
# 查看容器資源使用情況
docker stats

# 預期輸出應該顯示合理的 CPU 和記憶體使用率
# OpenMetadata Server 預設使用 2GB 記憶體（-Xmx1G -Xms1G）
```

#### 步驟 2：測試 API 回應時間

```bash
# 測試 API 回應時間
time curl -X GET "http://localhost:8585/api/v1/health-check" \
  -o /dev/null -s -w "HTTP Status: %{http_code}\nTime: %{time_total}s\n"

# 預期回應時間應小於 1 秒
```

### 5.4 完整功能驗證腳本

建立驗證腳本 `validate.sh`：

```bash
#!/bin/bash

set -e

echo "=== OpenMetadata 完整功能驗證 ==="
echo "開始時間：$(date)"

# 等待服務啟動
echo "等待服務啟動..."
sleep 30

# 1. 檢查容器狀態
echo "=== 檢查容器狀態 ==="
docker compose ps
if [ $? -ne 0 ]; then
    echo "錯誤：容器啟動失敗"
    exit 1
fi

# 2. 檢查 MySQL 健康狀態
echo "=== 檢查 MySQL 健康狀態 ==="
docker compose logs mysql | grep -i "started\|ready"
if [ $? -ne 0 ]; then
    echo "警告：MySQL 日誌中未找到預期訊息"
fi

# 3. 檢查 Elasticsearch 健康狀態
echo "=== 檢查 Elasticsearch 健康狀態 ==="
ES_STATUS=$(curl -s http://localhost:9200/_cluster/health | grep -o '"status": "[^"]*"' | cut -d'"' -f4)
echo "Elasticsearch 狀態：$ES_STATUS"
if [[ "$ES_STATUS" != "green" && "$ES_STATUS" != "yellow" ]]; then
    echo "警告：Elasticsearch 狀態異常"
fi

# 4. 檢查 OpenMetadata Server 健康狀態
echo "=== 檢查 OpenMetadata Server 健康狀態 ==="
HEALTH_RESPONSE=$(curl -s http://localhost:8586/healthcheck)
HEALTH_STATUS=$(echo "$HEALTH_RESPONSE" | grep -o '"status": "[^"]*"' | cut -d'"' -f4)
echo "Server 健康狀態：$HEALTH_STATUS"
if [ "$HEALTH_STATUS" != "HEALTHY" ]; then
    echo "錯誤：Server 未正常運行"
    exit 1
fi

# 5. 測試 API 端點
echo "=== 測試 API 端點 ==="
API_RESPONSE=$(curl -s http://localhost:8585/api/v1/health-check)
API_STATUS=$(echo "$API_RESPONSE" | grep -o '"status": "[^"]*"' | cut -d'"' -f4)
echo "API 健康狀態：$API_STATUS"

# 6. 測試登入功能
echo "=== 測試登入功能 ==="
LOGIN_RESPONSE=$(curl -s -X POST "http://localhost:8585/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin"}')
echo "登入響應：$LOGIN_RESPONSE"

# 7. 測試元資料 CRUD
echo "=== 測試元資料 CRUD 操作 ==="

# 建立測試表格
CREATE_RESPONSE=$(curl -s -X POST "http://localhost:8585/api/v1/tables" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"name": "test_table", "description": "驗證測試表格"}')
echo "建立表格響應：$CREATE_RESPONSE"

# 取得表格列表
LIST_RESPONSE=$(curl -s -X GET "http://localhost:8585/api/v1/tables" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN")
echo "表格列表：$LIST_RESPONSE"

# 8. 生成驗證報告
echo "=== 驗證報告 ==="
END_TIME=$(date)
echo "驗證完成時間：$END_TIME"
echo "總驗證時間：$(echo "$END_TIME" | cut -d' ' -f1 - $(echo "$START_TIME" | cut -d' ' -f1))秒"

echo "=== 驗證完成 ==="
exit 0
```

執行驗證腳本：

```bash
chmod +x validate.sh
./validate.sh
```

## 6. 常見問題與解決方案

### 6.1 容器啟動失敗

**問題：** Docker 容器無法正常啟動

**解決方案：**

```bash
# 1. 查看日誌
docker compose logs --tail=100

# 2. 檢查端口衝突
netstat -tlnp | grep -E "8585|8586|9200|3306"

# 3. 清除並重啟
docker compose down -v
docker compose up -d --build
```

### 6.2 資料庫連接失敗

**問題：** MySQL 無法連接或健康檢查失敗

**解決方案：**

```bash
# 1. 檢查 MySQL 配置
docker compose exec mysql mysql --user=root --password -e "SHOW DATABASES;"

# 2. 檢查資料庫是否存在
docker compose exec mysql mysql --user=root --password -e "CREATE DATABASE IF NOT EXISTS openmetadata_db;"

# 3. 重新執行遷移
docker compose restart execute-migrate-all
```

### 6.3 Elasticsearch 健康檢查失敗

**問題：** Elasticsearch 健康狀態為 red

**解決方案：**

```bash
# 1. 查看 Elasticsearch 日誌
docker compose logs elasticsearch | grep -i "error\|exception"

# 2. 檢查記憶體配置
docker compose exec elasticsearch cat /etc/elasticsearch/jvm.options

# 3. 增加堆記憶體（可選）
# 修改 docker-compose.yml 中的 ES_JAVA_OPTS
```

### 6.4 認證失敗

**問題：** JWT 認證返回 401 Unauthorized

**解決方案：**

```bash
# 1. 檢查 JWT 令牌是否有效
echo "Bearer YOUR_JWT_TOKEN" | grep "Bearer"

# 2. 重新獲取 JWT 令牌
JWT_TOKEN=$(curl -s -X POST "http://localhost:8585/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin"}')

# 3. 使用新的令牌進行請求
curl -X GET "http://localhost:8585/api/v1/health-check" \
  -H "Authorization: Bearer $JWT_TOKEN"
```

## 7. 後續步驟

### 7.1 啟用資料匯入

```bash
# 1. 配置 Ingestion 服務
# 訪問 http://localhost:8080 配置資料來源

# 2. 建立測試連接器
# 使用 openmetadata-ingestion 套件

# 3. 執行資料匯入
docker compose logs ingestion -f
```

### 7.2 部署 MCP Server

```bash
# 1. 訪問 MCP 端點
http://localhost:8585/mcp

# 2. 配置 MCP 客戶端
# 使用支持的 MCP 客戶端工具

# 3. 測試 MCP 功能
# 透過自然語言查詢元資料
```

### 7.3 使用 API 和 SDK

```bash
# Python SDK 示例
pip install openmetadata-ingestion
# 參考 https://docs.open-metadata.org/latest/sdk/python

# TypeScript SDK 示例
npm install @openmetadata/ai-sdk
# 參考 https://www.npmjs.com/package/@openmetadata/ai-sdk

# Java SDK 示例
# 參考 https://central.sonatype.com/artifact/org.open-metadata/ai-sdk
```

## 8. 參考資源

- **官方文件：** https://docs.open-metadata.org/
- **專案首頁：** https://github.com/open-metadata/OpenMetadata
- **API 參考：** https://docs.open-metadata.org/latest/main-concepts/metadata-standard/apis
- **MCP Server 指南：** https://docs.open-metadata.org/latest/how-to-guides/mcp
- **貢獻指南：** https://docs.open-metadata.org/latest/developers/contribute
- **Slack 社群：** https://slack.open-metadata.org/

## 9. 附錄

### 9.1 環境變數參考

| 變數名稱 | 說明 | 預設值 |
|----------|------|--------|
| OPENMETADATA_CLUSTER_NAME | 集群名稱 | openmetadata |
| SERVER_PORT | API 服務端口 | 8585 |
| SERVER_ADMIN_PORT | 管理端口 | 8586 |
| LOG_LEVEL | 日誌級別 | INFO |
| DB_USER | 資料庫用戶 | openmetadata_user |
| DB_USER_PASSWORD | 資料庫密碼 | openmetadata_password |
| JWT_ISSUER | JWT 發行者 | open-metadata.org |
| AUTHENTICATION_PROVIDER | 認證提供者 | basic |

### 9.2 預設憑證

| 角色 | 用戶名 | 密碼 |
|------|--------|------|
| Admin | admin | admin |
| Ingestion Bot | ingestion-bot | (自動生成) |

### 9.3 端口映射

| 服務 | 容器端口 | 主機端口 | 說明 |
|------|----------|----------|------|
| MySQL | 3306 | 3306 | 元資料儲存 |
| Elasticsearch | 9200/9300 | 9200/9300 | 搜尋引擎 |
| OpenMetadata API | 8585 | 8585 | REST API |
| OpenMetadata Admin | 8586 | 8586 | 管理端點 |
| Ingestion (Airflow) | 8080 | 8080 | 資料匯入 |

**報告結束**

*此報告基於 OpenMetadata GitHub 專案（https://github.com/open-metadata/OpenMetadata）於 2026 年 12 月 12 日撰寫。*
