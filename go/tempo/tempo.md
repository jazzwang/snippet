# Grafana Tempo 技術報告

## 簡介

Grafana Tempo 是一個開源、易於使用且高規模的分佈式追蹤後端系統。Tempo 成本效益高，僅需物件儲存即可運作，且與 Grafana、Prometheus 和 Loki 深度整合。

Tempo 支援 OpenTelemetry 標準，可接收來自 Kafka、Zipkin、Jaeger 和 OpenTelemetry 的追蹤資料，並儲存至 Azure、GCS、S3 或本地磁碟。

## 系統需求

### 基本環境

- **Docker**: Docker Engine 20.10+
- **Docker Compose**: Compose V2 API (version 3+)
- **記憶體**: 最低 4GB（建議 8GB+）
- **儲存空間**: 根據追蹤資料量調整

### 支援的儲存後端

- 本地磁碟（Local Disk）- 開發環境
- Amazon S3
- Azure Blob Storage
- Google Cloud Storage

## 安裝步驟

### 步驟 1: 準備目錄結構

```bash
# 創建必要的目錄
mkdir -p tempo-data
cd tempo-data
```

### 步驟 2: 下載配置檔案

#### 2.1 建立 tempo.yaml 配置檔

```yaml
stream_over_http_enabled: true

server:
  http_listen_port: 3200
  log_level: info

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: "tempo:4317"
        http:
          endpoint: "tempo:4318"

metrics_generator:
  registry:
    external_labels:
      source: tempo
      cluster: docker-compose
  storage:
    path: /var/tempo/generator/wal
    remote_write:
      - url: http://prometheus:9090/api/v1/write
        send_exemplars: true

query_frontend:
  mcp_server:
    enabled: true

storage:
  trace:
    backend: local
    wal:
      path: /var/tempo/wal
    local:
      path: /var/tempo/blocks

overrides:
  defaults:
    metrics_generator:
      processors: ["span-metrics", "service-graphs"]
      generate_native_histograms: both

usage_report:
  reporting_enabled: false
```

**配置參數說明：**

| 參數 | 說明 |
|------|------|
| `stream_over_http_enabled` | 啟用 HTTP 串流 |
| `server.http_listen_port` | Tempo HTTP API 端點（預設 3200） |
| `log_level` | 日誌等級（info, debug, error） |
| `distributor.receivers.otlp` | OTLP 接收器配置 |
| `metrics_generator.registry` | 度量大元設定 |
| `storage.trace.backend` | 儲存後端類型（local/s3/azure/gcs） |
| `overrides.defaults.metrics_generator.processors` | 啟用處理程序 |

#### 2.2 建立 prometheus.yaml

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```

#### 2.3 建立 grafana-datasources.yaml

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      httpMethod: POST
```

#### 2.4 建立 docker-compose.yaml

```yaml
services:
  tempo:
    image: "grafana/tempo:${TEMPO_IMAGE_TAG:-3.0.0}"
    command: "-target=all -config.file=/etc/tempo.yaml"
    restart: always
    volumes:
      - ./tempo.yaml:/etc/tempo.yaml
      - tempo-data:/var/tempo
    ports:
      - "3200:3200" # tempo
      - "4317:4317" # Tempo OTLP GRPC
      - "4318:4318" # Tempo OTLP HTTP
    environment:
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy:4318

  # Ingest pipeline（選用，用於產生追蹤資料）
  k6-tracing:
    image: ghcr.io/grafana/xk6-client-tracing:v0.0.11
    environment:
      - ENDPOINT=alloy:4317
    restart: always
    depends_on:
      - tempo
      - alloy

  alloy:
    image: grafana/alloy:v1.22.0@sha256:9acc2529bc1edb7f5b2bd801dd8334ebc80c158e3a9e5526ecd7c9a273d43189
    volumes:
      - ./config.alloy:/etc/alloy/config.alloy
    command:
      - run
      - /etc/alloy/config.alloy
      - --storage.path=/var/lib/alloy/data
      - --server.http.listen-addr=0.0.0.0:12345
    environment:
      - ALLOY_OTLP_UPSTREAM=tempo:4317
    ports:
      - "12345:12345"
      - "4319:4317"
    depends_on:
      - tempo

  # Supporting services - metrics, visualization and testing
  prometheus:
    image: prom/prometheus:latest@sha256:e04987641b57704f408e31f6373ba4138ecf27cb4a165d24aabb6c38fddd0f06
    command:
      - --config.file=/etc/prometheus.yaml
      - --web.enable-remote-write-receiver
      - --enable-feature=exemplar-storage
      - --enable-feature=native-histograms
    volumes:
      - ./prometheus.yaml:/etc/prometheus.yaml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:13.3.2@sha256:81556409ba48b2b922e0adb69a2511337d8ba7578f11962eefa6149a2d815101
    volumes:
      - ./grafana-datasources.yaml:/etc/grafana/provisioning/datasources/datasources.yaml
      - ./grafana-dashboards.yaml:/etc/grafana/provisioning/dashboards/dashboards.yaml
      - ./dashboards:/var/lib/grafana/dashboards
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
      - GF_AUTH_DISABLE_LOGIN_FORM=true
      - GF_FEATURE_TOGGLES_ENABLE=traceqlEditor metricsSummary
    ports:
      - "3000:3000"

  vulture:
    image: "grafana/tempo-vulture:${TEMPO_IMAGE_TAG:-3.0.0}"
    restart: always
    command:
      [
        "-prometheus-listen-address=:8080",
        "-tempo-query-url=http://tempo:3200",
        "-tempo-push-url=http://tempo:4317",
      ]
    depends_on:
      - tempo

volumes:
  tempo-data:
```

**Docker Compose 服務說明：**

| 服務 | 功能 | 主要端口 |
|------|------|----------|
| tempo | Tempo 主服務（分佈式追蹤後端） | 3200, 4317, 4318 |
| k6-tracing | 追蹤資料產生器 | - |
| alloy | 監控資料收集與轉發 | 12345, 4319 |
| prometheus | 度量大儲存與查詢 | 9090 |
| grafana | 可視化平台 | 3000 |
| vulture | 一致性檢查工具 | - |

## 啟動步驟

### 步驟 1: 驗證環境

```bash
# 檢查 Docker 狀態
docker --version
docker compose version

# 驗證目錄結構
ls -la
```

### 步驟 2: 啟動服務

```bash
# 啟動所有服務（背景模式）
docker compose up -d

# 或查看啟動進度
docker compose ps
```

### 步驟 3: 等待服務初始化

Tempo 需要時間初始化儲存，建議等待 30-60 秒。

## 測試步驟

### 測試 1: 健康檢查端點驗證

```bash
# 檢查 Tempo 準備就緒狀態
curl -s http://localhost:3200/ready | jq

# 預期輸出：{"status":"ready"}
```

### 測試 2: Tempo UI 存取

```bash
# 開啟瀏覽器訪問 Tempo UI
# http://localhost:3200

# 驗證頁面是否正常載入
curl -s http://localhost:3200
```

### 測試 3: Prometheus 存取

```bash
# 檢查 Prometheus 狀態
curl -s http://localhost:9090/api/v1/status/runtimeinfo | jq

# 開啟瀏覽器訪問 Prometheus
# http://localhost:9090
```

### 測試 4: Grafana 存取

```bash
# 檢查 Grafana 狀態
curl -s http://localhost:3000/api/health

# 開啟瀏覽器訪問 Grafana（預設帳號：admin, 密碼：admin）
# http://localhost:3000

# 首次登入建議修改 admin 密碼
```

### 測試 5: 追蹤資料接收測試

使用 xk6-tracing 工具產生追蹤資料：

```bash
# 在另一個終端機執行
docker compose exec k6-tracing cat

# 或手動測試 OTLP 端點
# 使用 Jaeger CLI 或 OpenTelemetry Collector 發送追蹤資料
```

## 驗證步驟

### 驗證 1: 追蹤資料儲存驗證

```bash
# 檢查 Tempo 儲存目錄
docker compose exec tempo ls -la /var/tempo/blocks

# 查看 WAL 檔案
docker compose exec tempo ls -la /var/tempo/wal
```

### 驗證 2: Grafana 數據源驗證

```bash
# 進入 Grafana
docker compose exec grafana grafana-cli --config /etc/grafana/grafana.ini plugins list

# 在 Grafana UI 中：
# 1. 設定 → Data Sources
# 2. 確認 Prometheus 數據源狀態為 "Connected"
# 3. 確認 Tempo 數據源已設定
```

### 驗證 3: Tempo 追蹤資料可視化

```bash
# 在 Grafana 中驗證：
# 1. 進入 Tempo 數據源
# 2. 執行基本 TraceQL 查詢
# 3. 確認能取得追蹤資料

# 測試 TraceQL 查詢範例：
# span.kind == "server"
# service.name == "my-service"
```

### 驗證 4: 度量大生成驗證

```bash
# 檢查 Prometheus 中的 Tempo 度量大
curl -s http://localhost:9090/api/v1/query?query=tempo_span_count | jq

# 確認有生成以下度量大：
# - tempo_span_count
# - tempo_span_duration
# - tempo_span_duration_count
```

### 驗證 5: Vulture 一致性檢查

```bash
# 手動執行 Vulture 檢查
docker compose exec vulture curl http://localhost:8080

# 或使用內建檢查機制
docker compose exec vulture curl http://localhost:3200/ready
```

### 驗證 6: 完整追蹤流程測試

```bash
# 執行完整流程測試：
# 1. 使用 Alloy 接收追蹤資料
# 2. 資料轉發至 Tempo
# 3. Tempo 儲存追蹤
# 4. Grafana 展示追蹤

# 驗證端點鏈路：
# - Alloy: http://localhost:12345
# - Tempo OTLP: http://localhost:4318
# - Tempo API: http://localhost:3200
```

## 常見問題與解決方案

### 問題 1: Tempo 無法啟動

```bash
# 檢查日誌
docker compose logs tempo

# 常見錯誤：端口衝突
# 解決方案：修改端口配置或使用不同容器名稱
```

### 問題 2: 儲存空間不足

```bash
# 清理 Tempo 暫存
docker compose exec tempo rm -rf /var/tempo/blocks/*
docker compose exec tempo rm -rf /var/tempo/wal/*

# 增加儲存空間
docker volume create tempo-data-new
docker compose down -v
docker compose up -d
```

### 問題 3: Grafana 無法連接 Prometheus

```bash
# 檢查網路連通性
docker compose exec grafana ping prometheus

# 驗證 Prometheus 可存取
docker compose exec grafana curl http://prometheus:9090/api/v1/status
```

### 問題 4: 追蹤資料未顯示

```bash
# 檢查 Tempo 接收器狀態
docker compose exec tempo grep "Received" /var/log/tempo.log

# 驗證 OTLP 端點
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/x-protobuf" \
  -d @test-trace.bin
```

## 監控與維護

### 監控命令

```bash
# 查看所有服務狀態
docker compose ps

# 查看特定服務日誌
docker compose logs -f tempo
docker compose logs -f grafana
docker compose logs -f prometheus

# 檢查資源使用
docker compose stats
```

### 維護任務

```bash
# 定期清理舊追蹤資料
# 在 tempo.yaml 中設定 retention

# 監控儲存使用
docker compose exec tempo du -sh /var/tempo/blocks

# 備份重要配置
docker compose config > backup-tempo-config.yaml
```

## 故障排除

### 1. 服務啟動失敗

```bash
# 詳細日誌
docker compose logs --tail=100 tempo

# 重新啟動特定服務
docker compose restart tempo

# 完全重啟
docker compose down
docker compose up -d --build
```

### 2. 配置錯誤

```bash
# 驗證配置
docker compose config

# 檢查 tempo.yaml 語法
docker compose exec tempo cat /etc/tempo.yaml
```

### 3. 網路問題

```bash
# 檢查容器網路
docker network inspect tempo_network

# 測試容器間通訊
docker compose exec tempo ping prometheus
docker compose exec prometheus ping tempo
```

## 參考資源

- [Grafana Tempo 官方文件](https://grafana.com/docs/tempo/latest/)
- [Tempo GitHub 倉庫](https://github.com/grafana/tempo)
- [TraceQL 查詢語言](https://grafana.com/docs/tempo/latest/traceql/)
- [Tempo API 文件](https://grafana.com/docs/tempo/latest/api_docs/)

## 版本資訊

- **Tempo**: 3.0.0+
- **Grafana**: 13.3.2+
- **Prometheus**: latest
- **Alloy**: v1.22.0+
- **Vulture**: 3.0.0+

*技術報告生成日期：$(date -I)*
