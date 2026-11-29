# OpenFGA 技術報告

**生成日期**: 2026-11-28

## 概述

OpenFGA 是一個開源的細粒度存取控制（Fine-Grained Access Control, FGAC）引擎，基於 Google Zanzibar 論文設計，專為處理複雜的權限管理需求而打造。本報告涵蓋 OpenFGA 的安裝、配置、測試和驗證的完整流程。

## 一、安裝步驟

### 1.1 使用 Docker 安裝（推薦）

#### 前置條件

- 安裝 Docker（如未安裝）
- 確保 Docker 正在運行

#### 步驟

1. **拉取 OpenFGA Docker 映像檔**

   ```bash
   docker pull openfga/openfga
   ```

2. **啟動 OpenFGA 服務**

   使用預設配置（內存儲存引擎，不適用於生產環境）：

   ```bash
   docker run -p 8080:8080 -p 8081:8081 -p 3000:3000 openfga/openfga run
   ```

   **端口說明**：
   - `8080`: HTTP API
   - `8081`: gRPC API
   - `3000`: Playground 開發工具

3. **驗證服務是否啟動**

   開啟瀏覽器訪問 `http://localhost:3000` 查看 Playground 介面。

### 1.2 使用 go 二進位檔安裝

#### 步驟

1. **從 GitHub 克隆開源項目**

   ```bash
   git clone https://github.com/openfga/openfga.git
   cd openfga
   ```

2. **構建二進位檔**

   ```bash
   make build
   ```

3. **執行 OpenFGA**

   ```bash
   ./openfga run
   ```

   或直接使用已安裝的 `openfga` 命令：

   ```bash
   openfga run
   ```

## 二、配置步驟

### 2.1 配置方式

OpenFGA 支持三種子配置方式：

1. **配置檔案** (`config.yaml`)
2. **環境變數**
3. **命令列參數**（優先級最高）

### 2.2 配置檔案範例

```yaml
# /etc/openfga/config.yaml
storage:
  engine: postgres
  postgres:
    host: localhost
    port: 5432
    user: openfga
    password: password
    database: openfga
    migrations:
      enabled: true
server:
  http:
    listen_addr: 0.0.0.0:8080
  grpc:
    listen_addr: 0.0.0.0:8081
```

### 2.3 使用環境變數

```bash
export STORAGE_ENGINE=postgres
export STORAGE_POSTGRES_HOST=localhost
export STORAGE_POSTGRES_PORT=5432
export OPENFGA_HTTP_PORT=8080
export OPENFGA_GRPC_PORT=8081
```

## 三、授權模型配置

### 3.1 什麼是授權模型（Authorization Model）

授權模型定義了用戶和對象之間的關係，以及這些關係如何決定權限。

### 3.2 模型語法範例

#### 基本範例：文件訪問控制

```yaml
model
  schema 1.1

  type user

  type document
    relations
      define viewer: [user]
      define editor: [user]
      define owner: [user]
```

#### 複雜範例：組織與團隊權限

```yaml
model
  schema 1.1

  type user

  type organization
    relations
      define admin: [user]
      define member: [user]

  type team
    relations
      define member: [user]
      define parent: [organization]

  type folder
    relations
      define owner: [user]
      define editor: [user, team#member]
      define viewer: [user, team#member]

  type document
    relations
      define owner: [user]
      define editor: [user, team#member]
      define viewer: [user, team#member]
```

### 3.3 使用 API 配置模型

```bash
curl -X POST http://localhost:8080/stores \
  -H "Content-Type: application/json" \
  -d '{
    "schema": "1.1",
    "model": {
      "schema_version": "1.1",
      "types": {
        "user": {},
        "document": {
          "relations": {
            "viewer": {
              "direct": ["user"]
            },
            "editor": {
              "direct": ["user"]
            }
          }
        }
      }
    }
  }'
```

### 3.4 使用 .fga.yaml 檔案（推薦）

```yaml
# model.fga
model
  schema 1.1

  type user

  type document
    relations
      define viewer: [user]
      define editor: [user]
      define owner: [user]
```

```yaml
# store.fga.yaml
name: "My Store"
model_file: "./model.fga"

model: |
  model
    schema 1.1

    type user

    type document
      relations
        define viewer: [user]
        define editor: [user]
        define owner: [user]

tuples:
  - user: user:alice
    relation: owner
    object: document:report

  - user: user:bob
    relation: viewer
    object: document:report

  - user: user:charlie
    relation: editor
    object: document:report
```

## 四、測試與驗證步驟

### 4.1 使用 Playground 測試

1. 開啟瀏覽器訪問 `http://localhost:3000`
2. 在左侧選擇 "Stores"
3. 點擊 "Create a store" 創建商店
4. 在 "Authorization Models" 標籤中定義模型
5. 在 "Tuples" 標籤中寫入關係
6. 在 "Check" 標籤中測試權限檢查

### 4.2 使用 API 進行權限檢查（Check API）

#### 基本檢查

```bash
curl -X POST http://localhost:8080/stores/{store_id}/check \
  -H "Content-Type: application/json" \
  -d '{
    "user": "user:alice",
    "object": "document:report",
    "relation": "editor"
  }'
```

**預期回應**：

```json
{
  "allowed": true,
  "resolution": "user:alice is an editor of document:report"
}
```

#### 使用用戶集（Userset）檢查

```bash
curl -X POST http://localhost:8080/stores/{store_id}/check \
  -H "Content-Type: application/json" \
  -d '{
    "user": "group:admins#member",
    "object": "folder:marketing",
    "relation": "can_edit"
  }'
```

### 4.3 使用 SDK 測試

#### Python SDK 範例

```python
from openfga_api_client import ApiClient, OpenFgaApi

# 配置 API 客戶端
configuration = Configuration()
configuration.api_key['Authorization'] = 'Bearer YOUR_API_KEY'
api_client = ApiClient(configuration)
api_instance = OpenFgaApi(api_client)

# 執行權限檢查
response = api_instance.check(
    store_id='store_id',
    user='user:alice',
    object='document:report',
    relation='editor'
)

print(f"Allowed: {response.allowed}")
print(f"Resolution: {response.resolution}")
```

#### JavaScript SDK 範例

```javascript
import { createClient } from '@openfga/sdk'

const client = createClient({
  baseUrl: 'http://localhost:8080',
})

async function checkPermission() {
  const result = await client.check({
    storeId: 'store_id',
    user: 'user:alice',
    object: 'document:report',
    relation: 'editor'
  })

  console.log('Allowed:', result.allowed)
  console.log('Resolution:', result.resolution)
}

checkPermission()
```

### 4.4 測試模型文件（Testing Models）

#### 創建測試模型文件

```yaml
# test.fga.yaml
name: "Test Store"
model_file: "./model.fga"
model: |
  model
    schema 1.1

    type user

    type document
      relations
        define viewer: [user]
        define editor: [user]
        define owner: [user]

tuples:
  - user: user:alice
    relation: owner
    object: document:report

tests:
  - name: "user:alice should be owner of document:report"
    check:
      user: user:alice
      object: document:report
      relation: owner
    expected: true

  - name: "user:bob should be viewer of document:report"
    check:
      user: user:bob
      object: document:report
      relation: viewer
    expected: true

  - name: "user:bob should NOT be owner of document:report"
    check:
      user: user:bob
      object: document:report
      relation: owner
    expected: false
```

#### 執行測試

使用 OpenFGA 命令行工具：

```bash
openfga test-store --store-file test.fga.yaml
```

或使用 OpenFGA VS Code 擴展進行語法驗證。

### 4.5 使用 Read API 讀取關係

```bash
curl -X POST http://localhost:8080/stores/{store_id}/read \
  -H "Content-Type: application/json" \
  -d '{
    "filter": {
      "user": "user:alice",
      "relation": "viewer"
    }
  }'
```

### 4.6 使用 ListObjects API 獲取對象列表

```bash
curl -X POST http://localhost:8080/stores/{store_id}/list-objects \
  -H "Content-Type: application/json" \
  -d '{
    "filter": {
      "user": "user:alice",
      "relation": "viewer"
    }
  }'
```

## 五、生產環境部署建議

### 5.1 使用數據庫後端

```yaml
storage:
  engine: postgres
  postgres:
    host: db.example.com
    port: 5432
    user: openfga
    password: secure_password
    database: openfga
    migrations:
      enabled: true
    connection_pool:
      enabled: true
      min_connections: 10
      max_connections: 100
```

### 5.2 使用 Kubernetes 部署

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openfga
spec:
  replicas: 3
  selector:
    matchLabels:
      app: openfga
  template:
    metadata:
      labels:
        app: openfga
    spec:
      containers:
      - name: openfga
        image: openfga/openfga:latest
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 8081
          name: grpc
        env:
        - name: STORAGE_ENGINE
          value: "postgres"
        - name: STORAGE_POSTGRES_HOST
          valueFrom:
            secretKeyRef:
              name: openfga-db
              key: host
        - name: STORAGE_POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: openfga-db
              key: password
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
```

### 5.3 監控與日誌

- 配置 Prometheus 監控
- 使用 OpenTelemetry 收集日誌
- 設置健康檢查端點

## 六、常見問題排查

### 6.1 權限檢查返回錯誤

**問題**：Check API 返回 400 Bad Request

**原因**：用戶或對象在模型中未定義

**解決方案**：檢查授權模型是否包含對應的類型定義

### 6.2 數據不持久化

**問題**：服務重啟後數據丟失

**原因**：使用內存儲存引擎

**解決方案**：配置持久化儲存後端（如 PostgreSQL、MySQL）

### 6.3 性能問題

**問題**：大量權限檢查導致延遲

**原因**：複雜的用戶集關係或深度嵌套

**解決方案**：
- 使用 Redis 等快取層
- 優化授權模型
- 考慮使用批量操作

## 七、參考文獻

1. [OpenFGA 官方文檔](https://openfga.dev/docs/getting-started)
2. [OpenFGA GitHub](https://github.com/openfga/openfga)
3. [OpenFGA Docker Hub](https://hub.docker.com/r/openfga/openfga)
4. [Zanzibar 論文](https://research.google/pubs/zanzibar-scalable-fine-grained-access-control-at-google/)
5. [OpenFGA API 參考](https://openfga.dev/docs/api/service)
6. [配置語言](https://openfga.dev/docs/configuration-language)

*本報告根據 OpenFGA 官方文檔和社區資源編寫，最後更新日期：2026-11-28*
