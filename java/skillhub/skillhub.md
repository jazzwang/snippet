# SkillHub 技術報告

**日期**: 2026-12-19  
**版本**: v0.2.25  
**作者**: 技術文檔團隊

## 1. 概述

SkillHub 是科大訊飛（iFlytek）開源的企業級智能體技能註冊中心。它為團隊提供私有、受治理的技能共享空間，支持技能包的發布、發現和管理。SkillHub 專為防火牆後的本地部署而設計，提供與公共註冊中心相同的優雅體驗。

### 核心特性

- **自託管與私有化** — 部署在您的自有基礎設施上，將專有技能保留在防火牆後，完全掌握數據主權
- **發布與版本管理** — 支持語義化版本控制、自定義標籤（`beta`、`stable`）和自動 `latest` 追蹤
- **團隊命名空間** — 在團隊或全局範圍下組織技能，每個命名空間擁有自己的成員、角色（Owner / Admin / Member）和發布策略
- **審核與治理** — 團隊管理員在其命名空間內審核；平台管理員控制向全局範圍的推廣
- **社交功能** — 收藏技能、評分並追蹤下載量
- **CLI 優先** — 原生 REST API 加上對現有 ClawHub 風格註冊中心客戶端的兼容層
- **可插拔存儲** — 開發環境使用本地文件系統，生產環境使用 S3 / MinIO
- **國際化** — 使用 i18next 支持英語、簡體中文、俄語和韓語

## 2. 系統架構

### 2.1 技術棧

#### 後端
- **語言**: Java 21
- **框架**: Spring Boot 4.1.3（可選 Spring AI 2.0.3）
- **資料庫**: PostgreSQL（預設 16，已驗證 17）+ Flyway 遷移
- **快取**: Redis 7
- **存儲**: S3 / MinIO
- **搜索**: PostgreSQL 全文搜索

#### 前端
- **語言**: TypeScript
- **框架**: React 19
- **構建工具**: Vite
- **路由**: TanStack Router
- **數據獲取**: TanStack Query
- **樣式**: Tailwind CSS + Radix UI
- **API 客戶端**: OpenAPI TypeScript（類型安全）
- **國際化**: i18next

#### 基礎設施
- **容器化**: Docker & Docker Compose
- **監控**: Prometheus + Grafana
- **部署**: Kubernetes 清單與 Helm Chart
- **CI/CD**: GitHub Actions

### 2.2 架構圖

```mermaid
graph TB
    subgraph 前端層
        Web[Web UI<br/>React + TypeScript]
        CLI[CLI<br/>Node.js]
    end
    
    subgraph 應用層
        API[REST API<br/>Spring Boot]
        Auth[認證授權]
        Search[搜索服務]
    end
    
    subgraph 基礎設施層
        DB[(PostgreSQL<br/>Flyway 遷移)]
        Redis[(Redis<br/>會話管理)]
        S3[S3/MinIO<br/>技能包存儲]
    end
    
    Web --> API
    CLI --> API
    API --> Auth
    API --> Search
    Search --> DB
    API --> DB
    Auth --> DB
    API --> Redis
    Search --> Redis
    S3 -.存儲技能包.-> API
```

## 3. 安裝步驟

### 3.1 前置要求

#### 最小要求
- Docker & Docker Compose

#### 開發環境（可選）
- Java 21+
- Node.js 22.13+（22.x，預設）或 24.x
- pnpm（版本以 `web/package.json` 為準）
- Make

### 3.2 Docker Compose 快速部署

#### 步驟 1：使用預設镜像啟動

執行以下命令啟動完整的本地環境：

```bash
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up
```

此命令會：
1. 拉取 `latest` 穩定版 Docker 镜像
2. 啟動 PostgreSQL、Redis、後端和前端服務

#### 步驟 2：配置公網訪問地址（生產環境推薦）

```bash
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --public-url https://skillhub.your-company.com
```

**重要提示**：配置 `--public-url` 參數對於生產環境至關重要：
- CLI 安裝命令會顯示正確的註冊中心地址
- Agent 設置指引會顯示正確的 skill.md URL
- OAuth 回調和設備認證鏈接能正常運作

#### 步驟 3：國內用戶使用阿里云鏡像

```bash
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --aliyun --public-url https://skillhub.your-company.com --version latest
```

**注意**：
- `--aliyun` 參數使用阿里云鏡像，適合國內用戶
- `--version latest` 拉取最新的穩定版镜像
- 重啟部署時請保留現有的運行時目錄，避免丟失自定義配置

#### 步驟 4：指定版本部署

如需使用特定版本，請使用以下命令：

```bash
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --version v0.2.25
```

或者使用 GitHub raw 模式固定部署文件與镜像版本：

```bash
curl -fsSL https://raw.githubusercontent.com/iflytek/skillhub/v0.2.25/scripts/runtime.sh | sh -s -- up --ref v0.2.25 --version v0.2.25 --home /opt/skillhub --public-url https://skillhub.your-company.com
```

### 3.3 手動部署

#### 步驟 1：複製環境模板

```bash
cp .env.release.example .env.release
```

#### 步驟 2：配置環境變量

編輯 `.env.release` 文件，設置以下關鍵參數：

```bash
# 公網訪問地址（生產環境必需）
SKILLHUB_PUBLIC_BASE_URL=https://skillhub.your-company.com

# 如果通過子路徑發布（如 /skillhub/）
SKILLHUB_WEB_BASE_PATH=/skillhub/
SKILLHUB_WEB_API_BASE_URL=/skillhub

# 自定義管理員密碼（生產環境必須修改默認值）
BOOTSTRAP_ADMIN_PASSWORD=YourStrongPassword123!

# 數據庫配置
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/skillhub
SPRING_DATASOURCE_USERNAME=skillhub
SPRING_DATASOURCE_PASSWORD=skillhub

# Redis 配置
SPRING_DATA_REDIS_HOST=localhost
SPRING_DATA_REDIS_PORT=6379

# 存儲配置（使用 S3/MinIO）
STORAGE_TYPE=s3
STORAGE_S3_ENDPOINT=http://localhost:9000
STORAGE_S3_ACCESS_KEY=minioadmin
STORAGE_S3_SECRET_KEY=minioadmin
STORAGE_S3_BUCKET=skillhub
```

**重要**：生產環境中，`validate-release-config.sh` 會拒絕默認的 `ChangeMe!2026` 密碼。

#### 步驟 3：驗證配置

```bash
make validate-release-config
```

#### 步驟 4：啟動服務

```bash
docker compose --env-file .env.release -f compose.release.yml up -d
```

#### 步驟 5：停止服務

```bash
docker compose --env-file .env.release -f compose.release.yml down
```

## 4. 測試步驟

### 4.1 本地開發環境測試

#### 步驟 1：啟動開發環境

```bash
make dev-all
```

此命令啟動：
- 後端 API（端口 8080）
- 前端 Web UI（端口 3000）
- PostgreSQL 數據庫
- Redis 快取

或者分別啟動：

```bash
make dev-server    # 僅後端
make dev-web       # 僅前端
```

#### 步驟 2：訪問應用

- Web UI: http://localhost:3000
- 後端 API: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui/index.html

#### 步驟 3：使用默認賬號登錄

本地開發模式預設創建了以下賬號：

| 用戶名 | 密碼 | 角色 | 說明 |
|--------|------|------|------|
| `local-user` | （需查看配置）| 普通用戶 | 發布和命名空間操作 |
| `local-admin` | （需查看配置）| 超級管理員 | 審核和管理流程 |

在本地開發中使用 `X-Mock-User-Id` 請求頭切換用戶。

Bootstrap 管理員預設配置：
- 用戶名：`admin`
- 密碼：`ChangeMe!2026`

#### 步驟 4：停止開發環境

```bash
make dev-all-down
```

#### 步驟 5：徹底重置（僅需刪除依賴數據時）

```bash
make dev-all-reset
```

### 4.2 冒煙測試

#### 步驟 1：運行基本冒煙測試

```bash
./scripts/smoke-test.sh http://localhost:8080
```

此測試驗證：
- 後端健康檢查端點
- 基本 API 響應

#### 步驟 2：使用管理員憑證的冒煙測試

```bash
SMOKE_ADMIN_USERNAME=admin SMOKE_ADMIN_PASSWORD='current-password' \
  ./scripts/smoke-test.sh http://localhost:8080
```

此命令運行：
- 管理員標籤管理檢查
- 審核工作流測試

#### 步驟 3：持久化環境僅運行非管理員測試

```bash
SMOKE_ADMIN_CHECKS=false \
  ./scripts/smoke-test.sh http://localhost:8080
```

### 4.3 API 合約同步測試

```bash
# 重新生成 OpenAPI 類型
make generate-api

# 驗證 API 合約同步
./scripts/check-openapi-generated.sh
```

## 5. 驗證步驟

### 5.1 功能驗證清單

#### 5.1.1 Web UI 驗證

- [ ] 訪問 http://localhost:3000 成功加載
- [ ] 管理後台能正常登錄
- [ ] 搜索功能正常運作
- [ ] 技能列表顯示正確
- [ ] 發布技能功能正常
- [ ] 命名空間管理功能正常

#### 5.1.2 API 驗證

- [ ] 訪問 `/actuator/health` 返回健康狀態
- [ ] Swagger UI 正常顯示 API 文檔
- [ ] 創建測試用戶 API 正常
- [ ] 技能搜索 API 正常

#### 5.1.3 CLI 驗證

```bash
# 安裝 CLI
npm install -g @astron-team/skillhub

# 驗證版本
skillhub version

# 搜索技能
skillhub search pdf

# 列出已安裝技能
skillhub list
```

#### 5.1.4 命令行參數錯誤處理驗證

```bash
# 測試參數驗證拒絕行為（應返回錯誤）
skillhub install @team/example-skill --scope invalid --agent codex

# 預期輸出
Error: --scope must be "user" or "project"
# 退出碼：5
```

### 5.2 集成驗證

#### 5.2.1 數據庫連接驗證

```bash
# 檢查 PostgreSQL 連接
docker exec -it skillhub-postgres-1 psql -U postgres -d skillhub -c "\dt"

# 預期：看到技能相關數據表
```

#### 5.2.2 Redis 連接驗證

```bash
# 檢查 Redis 連接
docker exec -it skillhub-redis-1 redis-cli ping

# 預期輸出：PONG
```

#### 5.2.3 存儲驗證

如果使用 S3/MinIO：

```bash
# 檢查 S3 存儲桶
mc ls myminio/skillhub
```

### 5.3 安全驗證

#### 5.3.1 驗證管理員密碼強制更改

```bash
# 生產環境不應使用默認密碼
# 驗證 validate-release-config.sh 會拒絕默認值
```

#### 5.3.2 驗證上傳白名單

```bash
# 預設允許的文件擴展名
SKILLHUB_PUBLISH_ALLOWED_FILE_EXTENSIONS=.md,.json,.xsd,.xsl,.dtd,.docx,.xlsx,.pptx

# 測試覆蓋預設白名單
export SKILLHUB_PUBLISH_ALLOWED_FILE_EXTENSIONS=.md,.txt
```

### 5.4 監控驗證

#### 5.4.1 Prometheus 和 Grafana 配置

```bash
# 進入監控目錄
cd monitoring

# 啟動監控堆疊
docker compose -f docker-compose.monitoring.yml up -d
```

驗證：
- Prometheus 端口 9090
- Grafana 端口 3001
- 替換預設的 Grafana 管理員憑證

**重要提示**：
- 默認應用程序僅暴露 `health` 和 `info` Actuator 端點
- `/actuator/prometheus` 需要 `SUPER_ADMIN` 或 `AUDITOR` 角色
- 確保刮削目標能讀取端點

## 6. 故障診斷

### 6.1 常見問題

#### 問題 1：Maven 依賴下載超時（中國用戶）

**症狀**: 執行 `make dev-all` 時 Maven 下載超時

**解決方案**: 配置阿里云鏡像

```bash
# 設置 Maven 倉庫
export MAVEN_OPTS="-Dmaven.repo.url=https://maven.aliyun.com/repository/public"
```

詳細說明請參閱 [本地開發指南](https://iflytek.github.io/skillhub/quickstart.html#本地開發)。

#### 問題 2：Docker 鏡像拉取失敗（中國用戶）

**症狀**: 拉取 GHCR 鏡像超時或失敗

**解決方案**: 使用阿里云鏡像

```bash
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --aliyun
```

#### 問題 3：後端無法啟動

**症狀**: 後端服務報錯，無法連接數據庫

**診斷步驟**:
1. 檢查 PostgreSQL 是否運行
2. 檢查 Redis 是否運行
3. 查看後端日誌
4. 驗證環境變量配置

```bash
# 查看後端日誌
docker logs skillhub-backend-1
```

#### 問題 4：前端無法加載

**症狀**: 前端頁面顯示白屏或 404

**診斷步驟**:
1. 確認後端 API 正常運行
2. 檢查前端靜態資源目錄
3. 查看瀏覽器開發工具 Console
4. 驗證 API 端點配置

### 6.2 日誌檢查命令

```bash
# 查看所有容器狀態
docker ps -a

# 查看後端日誌
docker logs skillhub-backend-1 --tail 50

# 查看前端日誌
docker logs skillhub-web-1 --tail 50

# 查看數據庫日誌
docker logs skillhub-postgres-1 --tail 50

# 查看 Redis 日誌
docker logs skillhub-redis-1 --tail 50

# 查看監控日誌
docker logs skillhub-prometheus-1
docker logs skillhub-grafana-1
```

### 6.3 健康檢查端點

```bash
# 後端健康檢查
curl http://localhost:8080/actuator/health

# 前端健康檢查
curl http://localhost:3000/health

# Prometheus 指標
curl http://localhost:8080/actuator/prometheus
```

## 7. 部署到生產環境

### 7.1 使用 Kubernetes

#### 步驟 1：準備 Kubernetes 清單

```bash
# 使用 Kubernetes 清單
kubectl apply -f deploy/k8s/configmap.yaml
kubectl apply -f deploy/k8s/secret.yaml
kubectl apply -f deploy/k8s/backend-deployment.yaml
kubectl apply -f deploy/k8s/frontend-deployment.yaml
kubectl apply -f deploy/k8s/services.yaml
kubectl apply -f deploy/k8s/ingress.yaml
```

#### 步驟 2：使用 Helm Chart（推薦）

```bash
# 構建 Helm 依賴
helm dependency build ./charts/skillhub

# 安裝 SkillHub
helm upgrade --install skillhub ./charts/skillhub \
  --namespace skillhub \
  --create-namespace \
  -f values-production.yaml
```

參見 [Helm Chart 指南](./charts/skillhub/README.md) 獲取詳細配置說明。

### 7.2 配置注意事項

#### 必須設置的生產環境參數

```bash
# 公網訪問地址（必需）
SKILLHUB_PUBLIC_BASE_URL=https://skillhub.your-company.com

# 修改預設管理員密碼（validate-release-config.sh 會拒絕默認值）
BOOTSTRAP_ADMIN_PASSWORD=StrongRandomPassword123!

# 生產環境禁用 Bootstrap 管理員
BOOTSTRAP_ADMIN_ENABLED=false

# 使用外部數據庫（推薦）
SPRING_DATASOURCE_URL=jdbc:postgresql://your-db-host:5432/skillhub
SPRING_DATASOURCE_USERNAME=skillhub_user
SPRING_DATASOURCE_PASSWORD=your_secure_password

# 使用外部 Redis
SPRING_DATA_REDIS_HOST=your-redis-host
SPRING_DATA_REDIS_PORT=6379

# 使用外部 S3/MinIO
STORAGE_TYPE=s3
STORAGE_S3_ENDPOINT=https://your-s3-endpoint
STORAGE_S3_ACCESS_KEY=your_access_key
STORAGE_S3_SECRET_KEY=your_secret_key
STORAGE_S3_BUCKET=skillhub
```

#### 子路徑部署配置

如果服務通過子路徑發布（如 `/skillhub/`）：

```bash
SKILLHUB_PUBLIC_BASE_URL=https://skillhub.your-company.com/skillhub
SKILLHUB_WEB_BASE_PATH=/skillhub/
SKILLHUB_WEB_API_BASE_URL=/skillhub
```

### 7.3 監控和日誌

#### 啟用監控

```bash
cd monitoring
docker compose -f docker-compose.monitoring.yml up -d
```

**重要提示**：
- 在啟用監控前，配置指標暴露和認證訪問路徑
- 驗證刮削器能實際讀取端點
- 不要僅為了滿足示例而使管理端點公開

#### 日誌配置

建議使用 ELK 或 Loki 等集中式日誌管理系統：

```yaml
# application.yml 中的日誌配置
logging:
  level:
    root: INFO
    com.iflytek.skillhub: DEBUG
  file:
    name: logs/skillhub.log
    max-size: 100MB
    max-history: 30
```

## 8. 維護和升級

### 8.1 版本升級

#### 使用 runtime.sh 升級

```bash
# 升級到最新版本
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up

# 升級到特定版本
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --version v0.2.25

# 使用阿里云鏡像升級
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --aliyun
```

**重要提示**：
- runtime.sh 會保留現有的 `.env.release` 文件
- 不要刪除運行時目錄，否則會丟失自定義配置
- 如果部署出問題，使用 `ps` 和 `logs` 命令檢查狀態

#### 使用 Helm Chart 升級

```bash
# 升級到最新版本
helm upgrade skillhub ./charts/skillhub -n skillhub --force

# 升級到特定版本
helm upgrade skillhub ./charts/skillhub -n skillhub --force \
  --set image.tag=v0.2.25
```

### 8.2 數據備份

#### PostgreSQL 備份

```bash
# 使用 pg_dump 備份
docker exec -it skillhub-postgres-1 pg_dump -U postgres skillhub > backup_$(date +%Y%m%d).sql

# 壓縮備份
gzip backup_$(date +%Y%m%d).sql
```

#### S3/MinIO 存儲備份

```bash
# 下載 S3 桶內容
mc cp --recursive myminio/skillhub /local/backup/skillhub
```

### 8.3 數據恢復

```bash
# 恢復 PostgreSQL
gunzip backup_$(date +%Y%m%d).sql.gz
docker exec -i skillhub-postgres-1 psql -U postgres skillhub < backup_$(date +%Y%m%d).sql

# 恢復 S3 存儲
mc cp --recursive /local/backup/skillhub myminio/skillhub
```

## 9. 參考文檔

### 9.1 官方文檔

- [用戶指南](https://iflytek.github.io/skillhub/) — 技能發布、搜索、CLI 使用等用戶操作指南
- [開發者文檔](https://zread.ai/iflytek/skillhub) — 架構設計、API 參考、本地開發、部署運維技術文檔
- [CLI 參考文檔](docs/skillhub/guide/cli.md) — 認證、安裝、升級、命名空間同步和本地庫存
- [技能套件指南](docs/skillhub/en/guide/skill-suites.md) — 安裝版本化集合並使用入口技能
- [自託管指南](docs/skillhub/en/guide/deployment.md) — Docker Compose 配置和升級
- [Kubernetes 指南](docs/skillhub/en/guide/kubernetes.md) — 集群部署

### 9.2 相關項目

- **[astron-agent](https://github.com/iflytek/astron-agent)** — 企業級、商業友好的智能體工作流平台
- **[astron-rpa](https://github.com/iflytek/astron-rpa)** — 開箱即用、面向 Agent 的 RPA 套件

### 9.3 API 參考

完整的 API 文檔可在 Swagger UI 中查看：

```
http://localhost:8080/swagger-ui/index.html
```

CLI 端點位於：`/api/cli/v1/*`

## 10. 開源貢獻

### 貢獻指南

- [中文貢獻指南](./CONTRIBUTING.zh-CN.md)
- [英文貢獻指南](./CONTRIBUTING.md)

### 行為準則

請遵守 [行為準則](./CODE_OF_CONDUCT.md)。

### 報告問題

- 社區討論：[GitHub Discussions](https://github.com/iflytek/skillhub/discussions)
- Bug 報告：[Issues](https://github.com/iflytek/skillhub/issues)
- Discord：[加入我們的服務器](https://discord.gg/qHYvtDNPHS)

## 11. 許可證

SkillHub 採用 **Apache License 2.0** 許可證。

## 附錄 A：快速命令參考

```bash
# 快速部署
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up

# 國內用戶
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --aliyun

# 指定版本
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --version v0.2.25

# 配置公網地址
curl -fsSL https://imageless.oss-cn-beijing.aliyuncs.com/runtime.sh | sh -s -- up --public-url https://skillhub.your-company.com

# 本地開發
make dev-all

# 運行測試
make test

# 冒煙測試
./scripts/smoke-test.sh http://localhost:8080

# 停止服務
make dev-all-down
/tmp/skillhub-runtime/runtime.sh down
```

## 附錄 B：默認端口

| 服務 | 端口 | 說明 |
|------|------|------|
| Web UI | 3000 | React 前端應用 |
| 後端 API | 8080 | Spring Boot REST API |
| PostgreSQL | 5432 | 數據庫 |
| Redis | 6379 | 快取服務 |
| Prometheus | 9090 | 監控系統 |
| Grafana | 3001 | 可視化儀表板 |

## 附錄 C：默認用戶賬號

| 環境 | 用戶名 | 密碼 | 用途 |
|------|--------|------|------|
| 本地開發 | `local-user` | （查看配置） | 發布和命名空間操作 |
| 本地開發 | `local-admin` | （查看配置） | 審核和管理流程 |
| Bootstrap | `admin` | `ChangeMe!2026` | 生產環境必須修改 |

**生產環境警告**：`validate-release-config.sh` 會拒絕 `ChangeMe!2026` 默認密碼。

*文檔最後更新：2026-12-19*
