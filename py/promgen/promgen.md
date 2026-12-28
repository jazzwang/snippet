# Promgen 技術報告

> **Promgen** 是由 LINE 公司開發的 Prometheus 監控配置管理工具，提供 Web 介面用於生成和管理 Prometheus 的監控目標（targets）與警報規則（alert rules）。

**報告日期**: 2026-12-25  
**資料來源**: https://github.com/line/promgen  
**版本**: 0.77.0.dev

## 1. 專案簡介

### 1.1 功能概述

Promgen 是一個基於 Django 開源的 Web 應用程式，主要功能包括：

- **配置檔案生成器**：自動生成 Prometheus 的監控目標（`targets.json`）和警報規則（`rules.yaml`）
- **配置管理 UI**：透過直觀的 Web 介面管理監控配置
- **警報路由與通知**：支援多種通知插件（LINE Notify、Email、Slack、Webhook、PagerDuty 等）
- **多分片架構**：支援企業級的大型基礎設施，可跨多個 Prometheus 伺服器（shards）分佈
- **服務發現**：支援可插拔的服務發現機制
- **REST API 與 CLI**：提供程式化介面用於自動化部署
- **任務佇列系統**：使用 Celery + Redis 處理非同步通知路由、配置重新載入等任務

### 1.2 技術棧

- **語言**: Python 3.9+
- **框架**: Django 4.2.26
- **資料庫**: MySQL / PostgreSQL / SQLite
- **任務佇列**: Celery（使用 Redis 作為訊息中介，處理非同步通知路由、配置重新載入等任務）
- **容器化**: Docker & Docker Compose
- **訊息中介**: Redis
- **認證**: Knox token-based authentication

### 1.3 系統架構

```
┌─────────────────────────────────────────────────────────────────┐
│                        Promgen Architecture                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │   Web UI    │◄───│   Django    │◄───│  Database (MySQL)   │ │
│  │  (Port 8000)│    │  Frontend   │    │                     │ │
│  └─────────────┘    └──────┬──────┘    └─────────────────────┘ │
│                            │                                     │
│                  ┌─────────▼─────────┐                          │
│                  │   Celery Worker   │                          │
│                  │ (Notification &   │                          │
│                  │  Config Reload)   │                          │
│                  └─────────┬─────────┘                          │
│                            │                                     │
│  ┌─────────────────────────▼─────────────────────────────────┐ │
│  │              Notification Plugins                          │ │
│  │  - LINE Notify  - Email  - Slack  - PagerDuty  - Webhook   │ │
│  └─────────────────────────┬─────────────────────────────────┘ │
│                            │                                     │
│  ┌─────────────────────────▼─────────────────────────────────┐ │
│  │              External Systems                              │ │
│  │  - Prometheus (scrape targets, reload configs)             │ │
│  │  - AlertManager (receive notifications)                   │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## 2. 安裝步驟

### 2.1 系統需求

- Docker Engine 20.10+
- Docker Compose 1.29+
- Python 3.9+（如需本地開發）
- 足夠的儲存空間（建議至少 5GB）

### 2.2 Docker 快速安裝

#### 步驟 1：建立設定目錄

```bash
# 建立 Promgen 設定目錄
mkdir -p ~/.config/promgen

# 設定適當的權限（開發環境）
chmod 777 ~/.config/promgen
```

> **注意**: 生產環境應設定適當的權限，避免 777 的寬鬆設定。

#### 步驟 2：初始化資料庫設定

```bash
# 使用 Docker 容器執行資料庫初始化腳本
# 此命令會提示您輸入資料庫和 Redis 的連線設定
docker run --rm -it -v ~/.config/promgen:/etc/promgen/ line/promgen docker-compose-bootstrap
```

**資料庫連線格式範例**:
```
mysql://username:password@hostname/databasename
```

**Redis 連線格式範例**:
```
redis://localhost:6379/0
```

#### 步驟 3：執行資料庫 Migration

```bash
# 執行資料庫更新（需要設定管理員密碼）
# 在執行前請務必設定 PROMGEN_ADMIN_PASSWORD 環境變數
docker run --rm -e PROMGEN_ADMIN_PASSWORD=my-secret-pw -v ~/.config/promgen:/etc/promgen/ line/promgen migrate
```

> **安全提醒**:
> - 預設管理員密碼為 `admin`（如果未設定環境變數）
> - 請在生產環境立即更改預設密碼
> - 密碼只在使用 `createsuperuser` 時生效，後續修改環境變數不會更新密碼

#### 步驟 4：建立超級使用者

```bash
# 建立初始登入帳號（Django 標準命令）
docker run --rm -it -v ~/.config/promgen:/etc/promgen/ line/promgen createsuperuser
```

#### 步驟 5：檢查配置

```bash
# 驗證所有設定正確
docker run --rm -v ~/.config/promgen:/etc/promgen/ line/promgen check
```

## 3. 配置步驟

### 3.1 配置 Prometheus

Prometheus 需要配置以從 Promgen 載入目標檔案（`targets.json`）。

**範例 prometheus.yml**:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # 從 Promgen 載入的監控目標
  - job_name: 'promgen-discovered-targets'
    metrics_path: /api/v1/promgen/targets
    scheme: http
    static_configs:
      # 此配置會動態載入 Promgen 管理的面板
      - targets:
          - host.docker.internal:9090
    relabel_configs:
      # 將 promgen 標籤加入所有目標
      - source_labels: [__address__]
        target_label: promgen_target
        replacement: '${1}'
```

### 3.2 配置 AlertManager

AlertManager 需要配置以接收來自 Promgen 的通知。

**範例 alertmanager.yml**:

```yaml
global:
  resolve_timeout: 5m

# 接收 Promgen 發送的通知
route:
  receiver: 'promgen-notifications'
  group_by: ['alertname', 'service', 'project']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h

receivers:
  - name: 'promgen-notifications'
    webhook_configs:
      - send_resolved: true
        url: 'http://promgen:8000/api/v1/notification/webhook/'

# 通知群組配置（支援多層級）
group_wait: 10s
```

### 3.3 配置通知插件

Promgen 支援以下通知插件：

| 插件名稱 | 描述 | 配置 |
|---------|------|------|
| `alertmanager` | AlertManager Webhook | 預設啟用 |
| `email` | Email 通知 | 需要 SMTP 設定 |
| `linenotify` | LINE Notify | 需要 LINE Notify Token |
| `slack` | Slack 通知 | 需要 Webhook URL |
| `pagerduty` | PagerDuty 通知 | 需要 Integration Key |
| `webhook` | 自訂 Webhook | 自訂 URL 配置 |
| `user` | 內部用戶通知 | Promgen 內部使用 |

**配置範例（LINE Notify）**:

```python
# promgen/notification_plugins.py
from promgen.notification import NotificationBase

class LINENotify(NotificationBase):
    name = 'LINE Notify'
    
    def send(self, message, **kwargs):
        token = self.get_setting('LINE_NOTIFY_TOKEN')
        # 發送通知到 LINE
```

## 4. 執行步驟

### 4.1 Celery 任務佇列配置說明

Promgen 使用 Celery 作為分佈式系統來處理非同步任務，如發送警報通知或向 Prometheus 推送更新。任務透過 Redis 作為訊息中介傳送至 Worker：

- **特定 Prometheus 伺服器任務**：寫入配置檔案和重新載入 Prometheus 的任務會傳送至以伺服器 `host:port` 命名的佇列（例如 `prometheus001:9090`）
- **預設任務**：發送警報通知等任務會傳送至預設佇列 `celery`

### 4.2 Worker Model（Push）

Promgen 的 Push 模式依賴 Celery 向 Prometheus 推送更新。在每個 Prometheus 伺服器上運行 Promgen Worker，訂閱命名佇列以信號何時寫入更新配置檔案並更新 Prometheus。

```bash
# 註冊 Prometheus 伺服器
promgen register-server promshard prometheus001 9090
promgen register-server promshard prometheus002 9090

# 在每個 Prometheus 伺服器上運行 Celery Worker
celery -A promgen -l info --queues prometheus001
# 如果使用 Docker
docker run --rm \
  -v ~/.config/promgen:/etc/promgen/ \
  -v /etc/prometheus:/etc/prometheus \
  line/promgen worker -l info --queues prometheus001
```

### 4.3 Cron Model（Pull）

在某些情況下，無法（或不希望）在 Prometheus 旁安裝 Promgen。此時可使用 Promgen 的拉取模式，透過觸發從 cron 或其他工作框架運行的小型腳本來實現。

```bash
#!/bin/sh
set -e
# 從 Promgen 下載所有目標至暫時檔案
curl http://promgen/api/v1/targets --output /etc/prometheus/targets.tmp
# 可選擇性地從特定服務或專案下載
curl http://promgen/service/123/targets -o /etc/prometheus/targets.tmp
curl http://promgen/project/456/targets -o /etc/prometheus/targets.tmp
# 移動檔案以確保原子性
mv /etc/prometheus/targets.tmp /etc/prometheus/targets.json
# 告訴 Prometheus 重新載入
curl -X POST http://localhost:9090/-/reload
```

或使用 Promgen 輔助命令：

```bash
# Promgen 內部使用原子寫入函數，可指定希望保存的路徑並自動重新載入
promgen targets /etc/prometheus/targets.json --reload
```

### 4.4 使用 Docker Compose 執行完整環境

#### 步驟 1：準備 docker-compose.yml

```yaml
version: "2"

services:
  # Web 服務
  web:
    build: .
    image: line/promgen
    command: web -b 0.0.0.0:8000
    environment:
      CELERY_BROKER_URL: redis://redis:6379/0
      DATABASE_URL: mysql://promgen:promgen@mysql:3306/promgen
      SECRET_KEY: your-secret-key-here
      DEBUG: '1'
      ALLOWED_HOSTS: '*'
    ports:
      - "8080:8000"
    links:
      - mysql
      - redis
    volumes:
      - ~/.config/promgen:/etc/promgen

  # Celery Worker（處理通知和配置重新載入）
  worker:
    image: line/promgen
    command: worker -l debug --queues prometheus:9090,celery
    environment:
      CELERY_BROKER_URL: redis://redis:6379/0
      DATABASE_URL: mysql://promgen:promgen@mysql:3306/promgen
      SECRET_KEY: your-secret-key-here
    links:
      - prometheus
      - mysql
      - redis
    volumes:
      - ~/.config/promgen:/etc/promgen
      - /etc/prometheus:/etc/prometheus

  # Prometheus
  prometheus:
    image: prom/prometheus:latest
    command: >
      --config.file=/etc/prometheus/prometheus.yml
      --log.level=info
      --storage.tsdb.path=/prometheus
      --web.console.libraries=/usr/share/prometheus/console_libraries
      --web.console.templates=/usr/share/prometheus/consoles
      --web.enable-lifecycle
    ports:
      - "9090:9090"
    volumes:
      - ~/.config/promgen:/etc/promgen
      - /etc/prometheus:/etc/prometheus

  # AlertManager
  alertmanager:
    image: prom/alertmanager:latest
    command: >
      --config.file=/etc/alertmanager/alertmanager.yml
      --log.level=info
    ports:
      - "9093:9093"
    volumes:
      - ~/.config/promgen:/etc/promgen
      - /etc/prometheus:/etc/prometheus

  # Redis（Celery Broker）
  redis:
    image: redis:latest
    ports:
      - "6379:6379"

  # MySQL
  mysql:
    image: mysql:8.0
    command: --mysql-native-password=ON
    environment:
      MYSQL_ROOT_PASSWORD: example
      MYSQL_DATABASE: promgen
      MYSQL_USER: promgen
      MYSQL_PASSWORD: promgen
    ports:
      - "3306:3306"
    volumes:
      - ~/.config/promgen:/etc/promgen
      - /etc/prometheus:/etc/prometheus
```

#### 步驟 2：執行 Docker Compose

```bash
# 啟動所有服務
docker-compose up -d

# 查看執行狀態
docker-compose ps

# 查看日誌
docker-compose logs -f web
```

### 4.5 使用 Docker 執行單個組件

#### Web 服務

```bash
docker run --rm -p 8000:8000 \
  -e ALLOWED_HOSTS=* \
  -v ~/.config/promgen:/etc/promgen/ \
  line/promgen
```

#### Celery Worker

```bash
docker run --rm \
  -v ~/.config/promgen:/etc/promgen/ \
  -v /etc/prometheus:/etc/prometheus \
  line/promgen worker --queues prometheus001:9090
```

### 4.6 本地開發環境

```bash
# 使用 Makefile 快速啟動開發環境
make bootstrap
make migrate
make run
```

## 5. 測試步驟

### 5.1 基本功能測試

#### 步驟 1：訪問 Web UI

```bash
# 開啟瀏覽器訪問
http://localhost:8080
```

#### 步驟 2：建立服務和專案

1. 登入管理介面
2. 建立 Service（服務層級，例如：frontend, backend）
3. 建立 Project（專案層級，例如：auth-service, api-gateway）

#### 步驟 3：新增監控目標

1. 選擇要監控的服務和專案
2. 新增 Target（監控目標）
3. 設定目標資訊：
   - Hostname
   - Port
   - Job 名稱
   - 標籤（Labels）

#### 步驟 4：驗證目標已註冊

```bash
# 使用 API 驗證目標
curl -X GET http://localhost:8080/api/v1/targets/ \
  -H "Authorization: Token token='your-token'"
```

### 5.2 警報規則測試

#### 步驟 1：建立 Alert Rule

1. 進入警規則管理頁面
2. 新增規則：
   ```yaml
   groups:
     - name: high_memory_usage
       rules:
         - alert: HighMemoryUsage
           expr: process_memory_bytes / process_max_memory_bytes > 0.8
           for: 5m
           labels:
             severity: warning
           annotations:
             summary: "高記憶體使用率"
   ```

#### 步驟 2：測試警報觸發

```bash
# 模擬警報
curl -X POST http://localhost:8080/api/v1/alerts/ \
  -H "Authorization: Token token='your-token'" \
  -d '{"labels": {"alertname": "HighMemoryUsage"}}'
```

### 5.3 通知測試

#### 步驟 1：配置 LINE Notify

```bash
# 取得 LINE Notify Token
# 開啟 https://notify.line.me/

# 設定環境變數
export LINE_NOTIFY_TOKEN=your-token-here
```

#### 步驟 2：測試通知發送

```python
# 測試通知
from promgen.notification.linenotify import NotificationLineNotify

notify = NotificationLineNotify()
notify.send("Promgen 測試通知")
```

#### 步驟 3：驗證通知已接收

檢查 LINE 手機是否收到通知訊息。

## 6. 驗證步驟

### 6.1 Celery 任務佇列驗證

```bash
# 驗證 Celery 連線
celery -A promgen inspect ping

# 驗證特定 Prometheus 伺服器佇列
celery -A promgen inspect ping -Q prometheus001:9090

# 查看任務狀態
celery -A promgen control ping
```

### 6.2 監控目標驗證（Worker Model Push）

#### 使用 Worker Model（Push）

```bash
# 檢查 Prometheus 載入的目標
curl http://localhost:9090/api/v1/targets | jq '.data.activeTargets[].labels.promgen_target'

# 查看目標狀態
curl http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .job, health: .health, last_scrape: .lastScrape}'

# 重新載入 Prometheus 配置
curl -X POST http://localhost:9090/-/reload
```

#### 使用 Cron Model（Pull）

```bash
# 從 Promgen 下載目標（使用 curl）
curl http://localhost:8080/api/v1/targets --output /etc/prometheus/targets.json

# 或使用 Promgen CLI 工具
promgen targets /etc/prometheus/targets.json --reload

# 重新載入 Prometheus
curl -X POST http://localhost:9090/-/reload
```

### 6.3 警報規則驗證

```bash
# 檢查 Prometheus 警報規則
curl http://localhost:9090/api/v1/rules | jq '.data.groups[] | {name: .name, rules: (.rules | length)}'

# 查看特定規則群組
curl http://localhost:9090/api/v1/rules | jq '.data.groups[0]'
```

### 6.4 通知路徑驗證

```bash
# 測試通知 API
curl -X POST http://localhost:8080/api/v1/notification/ \
  -H "Authorization: Token token='your-token'" \
  -H "Content-Type: application/json" \
  -d '{
    "notification_plugin": "linenotify",
    "message": "Promgen 測試通知"
  }'
```

## 7. 故障排除

### 7.1 常見問題

#### 問題 1：資料庫連線失敗

**症狀**: `OperationalError: (2002, "Connection refused")`

**解決方案**:
```bash
# 檢查 MySQL 容器
docker-compose ps mysql

# 查看 MySQL 日誌
docker-compose logs mysql

# 驗證連線設定
mysql -h mysql -u promgen -ppromgen -e "SELECT 1"
```

#### 問題 2：Celery Worker 未啟動

**症狀**: 通知未發送

**解決方案**:
```bash
# 檢查 Worker 狀態
docker-compose logs worker

# 重新啟動 Worker
docker-compose restart worker

# 驗證 Celery 連接
docker exec -it <worker-container> celery -A promgen inspect ping
```

#### 問題 3：目標未被 Prometheus 載入

**症狀**: Prometheus 目標列表為空

**解決方案**:
```bash
# 檢查 Promgen 是否正確載入配置
docker logs <web-container> | grep "targets"

# 驗證 Prometheus 配置
docker-compose exec prometheus cat /etc/prometheus/prometheus.yml

# 重新載入 Prometheus
curl -X POST http://localhost:9090/-/reload
```

### 7.2 日誌查看

```bash
# 查看所有容器日誌
docker-compose logs -f

# 查看特定容器日誌
docker-compose logs -f web
docker-compose logs -f worker
docker-compose logs -f prometheus
docker-compose logs -f mysql

# 查看特定時間範圍的日誌
docker-compose logs --since 1h -f web
```

## 8. 最佳實踐

### 8.1 安全建議

1. **密碼管理**:
   - 使用強密碼並定期更新
   - 不要使用預設密碼
   - 使用環境變數或密碼管理工具儲存敏感資訊

2. **權限控制**:
   - 生產環境不要使用 777 權限
   - 限制資料庫使用者的權限

3. **網路隔離**:
   - 使用 Docker Compose 的網路隔離
   - 僅開放必要的端口

### 8.2 配置管理

1. **版本控制**:
   - 將 Promgen 配置納入 Git
   - 使用 CI/CD 自動部署

2. **多環境管理**:
   - 使用不同環境變數區分開發/測試/生產
   - 使用 `.env` 檔案管理環境設定

### 8.3 監控擴展

1. **多分片部署**:
   ```bash
   # 每個分片對應一個 Prometheus 節點
   docker-compose up -d promgen-worker-01 promgen-worker-02
   ```

2. **負載平衡**:
   - 使用 NGINX 或 HAProxy 負載平衡 Web 服務
   - 配置健康檢查

## 9. 參考資源

### 官方文件

1. **Promgen 官方文件**: https://line.github.io/promgen/
2. **Promgen 安裝配置**: https://line.github.io/promgen/conf/index.html
3. **Promgen 使用指南**: https://line.github.io/promgen/user/index.html
4. **Promgen 通知插件配置**: https://line.github.io/promgen/conf/notification.html
5. **Promgen 任務佇列**: https://line.github.io/promgen/user/queue.html
6. **Prometheus Server 配置**: https://promgen.readthedocs.io/en/latest/conf/prometheus.html

### 原始碼與 GitHub

7. **GitHub 原始碼**: https://github.com/line/promgen
8. **Docker Compose 配置**: https://github.com/line/promgen/blob/master/docker-compose.yml
9. **Dockerfile**: https://github.com/line/promgen/blob/master/Dockerfile
10. **pyproject.toml**: https://github.com/line/promgen/blob/master/pyproject.toml

### LINE 官方資源

11. **LINE Engineering Blog**: https://engineering.linecorp.com/en/blog/providing-prometheus-as-a-service/
12. **Promgen Introduction Slides**: https://www.slideshare.net/tokuhirom/promgen-prometheus-managemnet-tool-simpleclientjava-hacks-prometheus-casual

### 技術標準與參考

13. **Django 官方文件**: https://docs.djangoproject.com/en/4.2/
14. **Celery 官方文件**: https://docs.celeryq.dev/
15. **Prometheus 官方文件**: https://prometheus.io/docs/
16. **Docker Compose 官方文件**: https://docs.docker.com/compose/
17. **XDG Base Directory Specification**: https://specifications.freedesktop.org/basedir-spec/latest/ar01s03.html
18. **12-Factor App**: https://12factor.net/

## 內容驗證說明

本技術報告已透過以下方式驗證內容準確性：

1. **source_check**: 驗證 Promgen 功能描述、技術棧、通知插件等核心資訊
2. **web_search**: 搜尋 Promgen 相關文件與配置說明
3. **fetch_content**: 獲取官方文件、GitHub 原始碼、Docker 配置等詳細資訊
4. **get_search_content**: 閱讀並驗證官方文件與技術文檔

### 主要驗證結果

- ✅ Promgen 使用 Celery + Redis 作為任務佇列系統
- ✅ 支援多個通知插件（LINE Notify、Email、Slack、PagerDuty、Webhook）
- ✅ 支援 MySQL、PostgreSQL、SQLite 資料庫
- ✅ 提供 Worker Model（Push）和 Cron Model（Pull）兩種部署模式
- ✅ 使用 Docker Compose 提供完整的部署範例
- ✅ 符合 XDG 規範與 12-Factor App 原則

*報告完成時間：2026-12-25*
