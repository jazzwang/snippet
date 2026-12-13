# Langfuse 自訂部署技術報告

**報告日期**: 2026-12-12  
**主題**: Langfuse 自我主機的安裝、測試與驗證指南  
**版本**: v4 (最新)

## 1. 簡介

Langfuse 是一個開源的 AI 工程化平台，專注於 agent 評估與可觀察性。它提供單一平台追蹤公司所有的 AI 呼叫與 agent，支援追蹤使用量與成本、trace 與評估 agent，並利用生產數據優化 AI 應用。

### 核心功能

- **AI 可觀察性**: 基於 OpenTelemetry 的追蹤系統
- **Topic 分群**: 自動分組生產 trace，快速了解 agent 使用情況
- **Prompt 管理**: 集中管理、版本控制與協作迭代 prompts
- **Skill Management**: 支援 agent skill 的版本化與標籤
- **評估系統**: 支援 LLM-as-a-judge、程式碼評估、用戶回饋等
- **AI Gateway**: 統一 endpoint 呼叫 model 提供者
- **指標與儀表板**: 追蹤延遲、成本與品質

## 2. 系統需求

### 最低硬體規格

| 項目 | 規格 |
|------|------|
| CPU | 至少 4 核心 |
| 記憶體 | 至少 16 GiB |
| 磁碟空間 | 至少 100 GiB |
| 作業系統 | Linux (Ubuntu 推薦), macOS, Windows (WSL2) |

### 網路端口需求

| 服務 | 端口 | 用途 |
|------|------|------|
| langfuse-web | 3000 | Web UI |
| MinIO | 9090 | 物件儲存 (S3) |
| AI Gateway | 3031 | AI Gateway (可選) |

## 3. 環境準備

### 3.1 安裝 Docker 與 Docker Compose

#### 本地環境 (macOS/Windows)

```bash
# macOS
brew install --cask docker

# Windows (使用 WSL2 或 Docker Desktop)
# Docker Desktop 安裝：https://www.docker.com/products/docker-desktop
```

#### Linux (Ubuntu)

```bash
# 新增 Docker 官方 GPG key
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 新增 Docker 套件儲存庫
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# 安裝 Docker 套件
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### 驗證安裝

```bash
# 確認 Docker 可執行
docker run hello-world

# 確認 Docker Compose 版本
docker compose version
```

## 4. 安裝步驟

### 4.1 複製 Langfuse 儲存庫

```bash
# 克隆最新版的 Langfuse 儲存庫
git clone https://github.com/langfuse/langfuse.git
cd langfuse
```

### 4.2 建立環境變數

Run this in the `langfuse` folder. 它會為 compose 檔案標記 `# CHANGEME` 的每個 secret 生成隨機值，並保留現有的 `.env`。

```bash
if [ -f .env ]; then echo ".env 已存在，不會覆蓋"
elif ! command -v openssl >/dev/null; then echo "未找到 openssl，請先安裝"
else
PG=$(openssl rand -hex 16)
MINIO=$(openssl rand -hex 16)
cat > .env <<ENV
DATABASE_URL=postgresql://postgres:${PG}@postgres:5432/postgres
POSTGRES_PASSWORD=${PG}
SALT=$(openssl rand -hex 16)
ENCRYPTION_KEY=$(openssl rand -hex 32)
NEXTAUTH_SECRET=$(openssl rand -hex 32)
CLICKHOUSE_PASSWORD=$(openssl rand -hex 16)
REDIS_AUTH=$(openssl rand -hex 16)
MINIO_ROOT_PASSWORD=${MINIO}
LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY=${MINIO}
LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY=${MINIO}
LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY=${MINIO}
ENV
fi
```

**重要說明**:
- `DATABASE_URL` 包含 Postgres 密碼
- 三個 S3 secret keys 必須等於 MinIO root password
- `.env` 中 `=` 兩邊不要有空格
- 如果之前使用過預設 secrets，舊的 volumes 會保留舊密碼：使用 `docker compose down -v` 刪除所有資料

### 4.3 啟動 Langfuse

```bash
# 以 detached 模式啟動所有容器
docker compose up -d
```

### 4.4 等待服務就緒

```bash
# 等待健康檢查通過 (最多 5 分鐘)
ok=; for i in $(seq 1 60); do 
  curl -sf http://localhost:3000/api/public/health && { ok=1; break; }
  sleep 5
done
[ -n "$ok" ] || echo "5 分鐘後仍不就緒，檢查：docker compose logs langfuse-web"
docker compose ps
```

**預期輸出**: 健康檢查會印出 `{"status":"OK","version":"..."}`，通常在 2-3 分鐘內完成。

## 5. 測試步驟

### 5.1 訪問 Web UI

```bash
# 在瀏覽器中開啟
http://localhost:3000
```

**預期結果**:
- 看到 Langfuse 登入頁面
- 沒有預設的登入資訊
- Langfuse 不預設內建管理員帳號或密碼
- 點擊 **Sign up** 建立第一個使用者

### 5.2 建立組織與專案

1. 建立第一個使用者
2. 建立組織 (Organization)
3. 建立專案 (Project)

### 5.3 測試 API 健康檢查

```bash
# 基本健康檢查
curl -sf http://localhost:3000/api/public/health

# 預期回應
{"status":"OK","version":"..."}
```

### 5.4 測試 API Gateway (如果啟用)

```bash
# 檢查 AI Gateway 狀態
curl http://localhost:3031

# 預設會返回 503 (尚未配置)
```

### 5.5 測試 OpenTelemetry 端點

```bash
# 測試 OTLP 端點
curl -X POST http://localhost:8080/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resource": {"attributes": {}},
    "scope": {"attributes": {}},
    "scopeSchemaUrl": "",
    "instrumentationLibrary": {"attributes": {}},
    "instrumentationLibrarySchemaUrl": "",
    "scopeInfo": {},
    "instrumentationScope": {"attributes": {}},
    "instrumentationScopeSchemaUrl": "",
    "span": {
      "traceId": "d4cd91c5de76f587",
      "spanId": "f1e2d3c4b5a6",
      "traceState": "",
      "parentId": "",
      "name": "test-span",
      "kind": 1,
      "timestamp": 1234567890123456789,
      "traceFlags": 1,
      "attributes": {},
      "droppedAttributesCount": 0,
      "links": [],
      "droppedLinksCount": 0,
      "startTimeUnixNano": 1234567890123456789,
      "endTimeUnixNano": 1234567890123456789,
      "events": [],
      "droppedEventsCount": 0,
      "cause": null,
      "attributes": {},
      "droppedAttributesCount": 0
    }
  }'
```

## 6. 驗證步驟

### 6.1 驗證所有容器運行正常

```bash
# 檢查容器狀態
docker compose ps

# 預期輸出 - 所有容器應為 "up" 狀態
# langfuse-ai-gateway - Up (healthy)
# langfuse-clickhouse - Up
# langfuse-minio - Up (healthy)
# langfuse-postgres - Up (healthy)
# langfuse-redis - Up (healthy)
# langfuse-worker - Up
# langfuse-web - Up (healthy)
```

### 6.2 驗證資料庫連接

```bash
# 進入 Postgres 容器
docker compose exec langfuse-postgres psql -U postgres -d postgres

# 執行基本查詢
SELECT version();

# 退出
\q
```

### 6.3 驗證 Redis 連接

```bash
# 進入 Redis 容器
docker compose exec langfuse-redis redis-cli ping

# 預期回應: PONG
```

### 6.4 驗證 MinIO 物件儲存

```bash
# 進入 MinIO 容器
docker compose exec -it langfuse-minio sh

# 檢查 MinIO 版本
mc version

# 退出
exit
```

### 6.5 驗證 ClickHouse

```bash
# 進入 ClickHouse 容器
docker compose exec langfuse-clickhouse clickhouse-client --query="SELECT version();"

# 預期回應: 返回 ClickHouse 版本
```

### 6.6 驗證 AI Gateway

```bash
# 檢查 AI Gateway 是否啟動
docker compose logs langfuse-ai-gateway | grep "Starting AI Gateway"

# 驗證 gateway 配置
cat .env | grep "LANGFUSE_AI_GATEWAY"
```

### 6.7 驗證健康檢查端點

```bash
# Web 容器健康檢查
curl http://localhost:3000/api/public/health

# 預期回應
{"status":"OK","version":"..."}
```

## 7. 常見問題排除

### 7.1 容器無法啟動

```bash
# 檢查容器日誌
docker compose logs

# 檢查特定容器
docker compose logs langfuse-web
```

### 7.2 磁碟空間不足

```bash
# 檢查 Docker 容器使用的磁碟空間
docker system df

# 清理未使用的資源
docker system prune -a
```

### 7.3 端口衝突

```bash
# 檢查端口 3000 是否被佔用
lsof -i :3000

# 更改端口 (修改 docker-compose.yml)
# 例如: 3001:3000 (主機：容器)
```

### 7.4 Multimodal tracing 不工作

```bash
# MinIO 預設不支援外部直接上載
# 參考: https://langfuse.com/self-hosting/deployment/infrastructure/blobstorage
```

### 7.5 網路問題

```bash
# 確保防火牆允許端口 3000 和 9090
# AWS EC2: 設定 Security Group
# Azure: 設定 NSG
# GCP: 設定 Firewall Rules
```

## 8. 升級

```bash
# 停止容器並重新啟動 (使用最新標籤)
docker compose up -d --pull always
```

**注意事項**:
- 升級前備份重要數據
- 確保新版本的 `.env` 配置相容
- 升級可能涉及資料庫遷移

## 9. 停止服務

```bash
# 停止所有容器
docker compose down

# 移除 volumes (會刪除所有數據)
docker compose down -v
```

**重要**: 在雲端提供者介面停止 VM 實例，避免不必要的費用。

## 10. 安全性建議

### 10.1 生產環境配置

```bash
# 啟用 SSO/SSO
# 配置 Data Masking
# 設定 Network Policies
# 啟用 Encryption
```

### 10.2 最小化網路暴露

```bash
# 只開放必要端口 (3000, 9090)
# 限制 AI Gateway (預設 3031) 綁定到 127.0.0.1
# 使用反向代理 (如 Nginx) 提供 TLS
```

### 10.3 定期更新

```bash
# 定期檢查更新
docker compose pull
docker compose up -d

# 監控安全漏洞
# 定期更新 Docker 基礎映像
```

## 11. 參考資源

- [Langfuse 官方文件](https://langfuse.com/docs)
- [自我主裝指南](https://langfuse.com/self-hosting)
- [Docker Compose 部署](https://langfuse.com/self-hosting/deployment/docker-compose)
- [Kubernetes (Helm) 部署](https://langfuse.com/self-hosting/deployment/kubernetes-helm)
- [Troubleshooting & FAQ](https://langfuse.com/self-hosting/troubleshooting-and-faq)
- [GitHub Issues](https://github.com/langfuse/langfuse/issues)
- [GitHub Discussions](https://github.com/langfuse/langfuse/discussions)

## 12. 支援

- **Discord**: https://discord.com/invite/7NXusRtqYU
- **GitHub Discussions**: https://github.com/langfuse/langfuse/discussions
- **問 AI**: https://langfuse.com/docs/ask-ai (即時解答)

*報告生成時間: 2026-12-12*  
*Langfuse 版本: v4*
