# Grafana Loki 技術報告

**報告日期：** 2026-12-12  
**撰寫目的：** 提供 Loki 安裝、測試、驗證的完整流程，優先評估 Github Codespace + Docker 環境

---

## 一、簡介

**Grafana Loki** 是一個專為現代應用設計的 **Log Aggregation（日誌聚合）** 系統，與 ELK Stack 相比，Loki 採用 **Label-based Indexing（標籤索引）** 設計，提供：

- ⚡ **高性價比：** 專為高頻日誌設計，索引成本低
- 🎯 **高效查詢：** 使用 PromQL 語法查詢日誌
- 🔗 **完美整合：** 與 Grafana、Prometheus 生態系統無縫結合
- 💰 **成本效益：** 避免儲存大量日誌元數據

> 官方描述：*"Log aggregation, but for logs"*

---

## 二、Github Codespace + Docker 測試沙盒設定

### 2.1 環境需求

| 項目 | 要求 |
|------|------|
| GitHub 帳號 | 需有 Codespaces 存取權限 |
| 記憶體 | 建議 4GB+ |
| CPU | 建議 2 vCPU+ |
| 儲存空間 | 建議 20GB+ |

### 2.2 初始化 Codespace

```bash
# 在 GitHub Repo 按 Codespaces > New codespace
# 選擇環境設定：
# - 記憶體：4GB
# - CPU：2 vCPU
# - 儲存：20GB
```

### 2.3 啟動 Docker Engine

```bash
# 驗證 Docker 狀態
docker --version
docker info

# 拉取必要影像
docker pull grafana/loki
docker pull grafana/grafana
docker pull prom/prometheus
docker pull grafana/tempo
```

---

## 三、Step-by-Step 安裝流程

### 3.1 準備 Docker Compose 配置

建立 `docker-compose.yml`：

```yaml
version: '3.8'

services:
  # Loki 核心服務
  loki:
    image: grafana/loki:latest
    container_name: loki
    restart: unless-stopped
    ports:
      - "3100:3100"
    environment:
      - LOKI_CONFIG=/etc/loki/local.yaml
    volumes:
      - ./loki-config:/etc/loki
      - loki-data:/loki
    command: -config.file=/etc/loki/local.yaml

  # Loki 前端介面
  loki-web:
    image: grafana/loki:latest
    container_name: loki-web
    restart: unless-stopped
    ports:
      - "3101:3101"
    environment:
      - LOKI_CONFIG=/etc/loki/local.yaml
    volumes:
      - ./loki-config:/etc/loki
    command: -config.file=/etc/loki/local.yaml

  # Grafana（可選）
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on:
      - loki

  # Prometheus（可選）
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus

  # Tempo（可選）
  tempo:
    image: grafana/tempo:latest
    container_name: tempo
    restart: unless-stopped
    ports:
      - "3200:3200"
      - "4317:4317"
      - "4318:4318"
    volumes:
      - tempo-data:/tmp/tempo
    command: -config.file=/etc/tempo.yaml

volumes:
  loki-data:
  grafana-data:
  prometheus-data:
  tempo-data:
```

### 3.2 建立 Loki 配置文件

建立 `loki-config/local.yaml`：

```yaml
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096

common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

ruler:
  alertmanager_url: http://localhost:9093

limits_config:
  allow_structured_metadata: true
  ingestion:
    chunk_encoding: snappy
  query:
    max_lines: 10000
    max_time: 30m
  ingestion_rate_mb: 25
  retention:
    max_query_time: 24h

compactors:
  working_directory: /loki/blocks
  shared_running_compactors: 0
  compactor_batch_operations_per_second: 5

query_range:
  results_cache:
    cache:
      embedded_cache:
        enabled: true
        max_size_mb: 100
  max_lines: 10000
  max_time: 30m

analytics:
  reporting_enabled: false

distributor:
  chunk_store_config:
    max_look_back_period: 0s
  ring:
    kvstore:
      store: inmemory
  ingester:
    max_transfer_retries: 0
    chunk_idle_period: 5m
    max_chunk_age: 1h
    chunk_target_size: 1m
    chunk_retain_period: 168h
    max_transfer_rate: 64

ingester:
  wal:
    enabled: true
    recompile_recovery_query: true
  lifecycler:
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
  chunk_store_config:
    max_look_back_period: 0s
  metrics_interval: 1s
  max_transfer_retries: 0

```

### 3.3 啟動 Docker 容器

```bash
# 啟動所有服務
docker-compose up -d

# 查看運行狀態
docker-compose ps

# 查看日誌
docker-compose logs -f loki
```

---

## 四、測試步驟

### 4.1 驗證 Loki 可達性

```bash
# 使用 curl 測試 Loki API
curl -X GET http://localhost:3100/ready
# 預期回應：ok

# 測試 Loki 健康檢查端點
curl -X GET http://localhost:3100/healthy
# 預期回應：ok

# 測試 Loki 查詢端點
curl -X GET "http://localhost:3100/loki/api/v1/query?query=job=\"test\""
```

### 4.2 建立測試日誌

建立測試腳本 `test-logs.sh`：

```bash
#!/bin/bash

# 建立測試日誌
LOGS="
2026-12-12T10:00:00Z INFO  application started
2026-12-12T10:00:01Z INFO  database connection established
2026-12-12T10:00:02Z ERROR  failed to connect to external service
2026-12-12T10:00:03Z WARN  high memory usage detected
2026-12-12T10:00:04Z INFO  request processed successfully
"

# 使用 journalctl 或 tail 發送日誌
echo "$LOGS" | tee /tmp/test-logs.txt
```

### 4.3 測試日誌查詢

```bash
# 測試 Loki 查詢 API
curl -X GET "http://localhost:3100/loki/api/v1/query_range?query=job=\"test\"&start=2026-12-12T00:00:00Z&end=2026-12-12T23:59:59Z&limit=10"
```

---

## 五、驗證步驟

### 5.1 系統健康檢查清單

| 檢查項目 | 驗證方法 | 預期結果 |
|----------|----------|----------|
| Loki 服務狀態 | `docker-compose ps loki` | Running |
| Loki 健康檢查 | `curl http://localhost:3100/ready` | ok |
| Loki 查詢功能 | `curl /loki/api/v1/query` | 返回日誌數據 |
| Grafana 可達性 | `curl http://localhost:3000/api/health` | ok |
| 數據持久化 | 檢查 `/loki/data` 目錄 | 存在 chunks |

### 5.2 驗證日誌收集

```bash
# 確認日誌已存入 Loki
curl -X GET "http://localhost:3100/loki/api/v1/labels"
# 預期：返回所有標籤，如 {job=\"test\"}

# 查詢特定標籤的日誌
curl -X GET "http://localhost:3100/loki/api/v1/series?match[]=\"{job=\"test\"}\""
```

### 5.3 驗證日誌查詢

```bash
# 測試 PromQL 語法查詢
curl -X GET "http://localhost:3100/loki/api/v1/query?query=\"{job=\"test\"}\" | INFO\""

# 查詢時間範圍內的日誌
curl -X GET "http://localhost:3100/loki/api/v1/query_range?query=\"{job=\"test\"}\" | ERROR\"" \
  &start=2026-12-12T00:00:00Z&end=2026-12-12T23:59:59Z"
```

### 5.4 驗證數據持久化

```bash
# 檢查 Loki 數據目錄
ls -la /loki-data/

# 檢查 BoltDB 索引文件
ls -la /loki-data/index_*/
```

---

## 六、常見配置參數

### 6.1 重要配置參數說明

| 參數 | 說明 | 建議值 |
|------|------|--------|
| `chunk_target_size` | 日誌 chunk 目標大小 | 1MB |
| `chunk_idle_period` | Chunk 閒置時間 | 5m |
| `max_chunk_age` | Chunk 最大年齡 | 1h |
| `retention.max_query_time` | 查詢保留時間 | 24h |
| `ingestion_rate_mb` | 日誌攝取速率 | 25MB/s |
| `results_cache.max_size_mb` | 查詢結果快取大小 | 100MB |

### 6.2 最佳實踐

1. **分片策略：** 使用 `compactor` 定期合併 chunk
2. **快取配置：** 啟用 `results_cache` 提升查詢效能
3. **數據保留：** 設定適當的 `retention` 策略
4. **監控：** 部署 Prometheus 監控 Loki 自身健康
5. **警報：** 設定日誌攝取速率警報

---

## 七、故障排查

### 7.1 常見問題

| 問題 | 解決方法 |
|------|----------|
| Loki 無法啟動 | 檢查端口衝突，確認配置正確 |
| 查詢返回空結果 | 檢查標籤格式，確認日誌已提交 |
| 性能緩慢 | 增加 `results_cache` 大小，啟用 compactor |
| 日誌遺失 | 檢查 `chunk_store_config` 設定 |

### 7.2 日誌查看

```bash
# 查看 Loki 日誌
docker-compose logs loki

# 查看完整日誌
docker-compose logs -f loki

# 過濾錯誤日誌
docker-compose logs loki | grep ERROR
```

---

## 八、參考資源

- [官方 GitHub 倉庫](https://github.com/grafana/loki)
- [官方文檔](https://grafana.com/oss/loki/)
- [Loki 配置參考](https://grafana.com/docs/loki/latest/configuration/)
- [Grafana 日誌監控指南](https://grafana.com/docs/loki/latest/getting-started/quick-start/)

---

**報告結束**
