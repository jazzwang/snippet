# Harbor 技術報告 - 企業級容器鏡像倉庫

**報告日期：** 2026-12-19  
**版本：** 2.16.0+  
**來源：** [Harbor 官方網站](https://goharbor.io/) | [Harbor GitHub](https://github.com/goharbor/harbor)

## 1. 概述

Harbor 是由 CNCF（雲原生計算基金會）背書的開源企業級容器鏡像倉庫項目，提供容器鏡像的存儲、分發、安全管理與漏洞掃描等功能。本報告詳細說明 Harbor 的安裝、測試與驗證步驟。

## 2. 系統環境需求

### 2.1 最低資源需求

| 資源 | 最低要求 | 建議配置 |
|------|---------|---------|
| CPU | 2 核心 | 4 核心 |
| 記憶體 | 4 GB | 8 GB |
| 硬碟 | 40 GB | 160 GB |

### 2.2 軟體版本要求

| 軟體 | 版本 | 說明 |
|------|------|------|
| Docker Engine | > 20.10 | 基礎容器引擎 |
| Docker Compose | > 2.3 | 容器编排工具 |
| OpenSSL | Latest | 可選，用於生成憑證 |

## 3. 安裝步驟

### 步驟 1：下載安裝程序

Harbor 提供兩種安裝程序：

**在線安裝程序（推薦）：**
```bash
# 進入 Harbor 安裝目錄
cd /opt
# 下載最新版本的在線安裝程序
wget https://github.com/goharbor/harbor/releases/download/v2.16.0/harbor-online-installer-v2.16.0-linux-amd64.tar.gz
# 解壓縮
tar xvzf harbor-online-installer-v2.16.0-linux-amd64.tar.gz
```

**離線安裝程序：**
```bash
wget https://github.com/goharbor/harbor/releases/download/v2.16.0/harbor-offline-installer-v2.16.0-linux-amd64.tar.gz
```

### 步驟 2：配置 harbor.yml 文件

安裝程序會自動生成 `harbor.yml` 模板文件：

```bash
cd harbor
cp harbor.yml.tmpl harbor.yml
```

#### harbor.yml 必配參數

| 參數 | 說明 | 範例 |
|------|------|------|
| `hostname` | Harbor 訪問域名，**不可使用 localhost 或 127.0.0.1** | `registry.domain.com` |
| `http`/`https` | 端口配置 | `port: 8080` |
| `proxy` | 可選，代理設定 | `http_proxy: http://proxy.local:8080` |

#### harbor.yml 主要配置參數

```yaml
# 核心配置參數
hostname: registry.example.com
http:
  port: 8080
https:
  port: 443

# 資料庫配置
external_database:
  password: harbor_password
  database: harbor
  host: localhost
  port: 3306
  type: mysql

# 儲存後端配置
storage_service:
  filesystem:
    rootdirectory: /data

# 漏洞掃描（Trivy）配置
trivy:
  image_scan:
    enabled: true
    skip_update: false
    security_check: vuln,config,secret

# 用戶認證模式
auth_mode: db_auth
```

### 步驟 3：執行安裝腳本

#### 僅安裝 Harbor（不含 Trivy）

```bash
cd harbor
sudo ./install.sh
```

#### 安裝 Harbor + Trivy 漏洞掃描

```bash
cd harbor
sudo ./install.sh --with-trivy
```

#### 快速安裝腳本（Ubuntu 18.04）

```bash
# 執行快速安裝
curl -sSL https://get.harbor.io/ | sh
```

### 步驟 4：安裝進度

安裝過程中會顯示各容器啟動狀態：

```
[+] Running 10/10
 ✔ Container harbor-registry Started 2.0s
 ✔ Container harbor-db Started 1.3s
 ✔ Container redis Started 1.4s
 ✔ Container harbor-jobservice Started 2.2s
 ✔ Container nginx Started 2.2s
```

## 4. 測試步驟

### 4.1 檢查容器運行狀態

```bash
# 查看所有 Harbor 容器
docker ps -a | grep harbor

# 應該看到以下主要容器：
# - harbor-registry
# - harbor-db (或 harbor-redis)
# - harbor-jobservice
# - harbor-ng
# - harbor-portal
# - harbor-log
# - harbor-trivy（若啟用）
```

### 4.2 檢查容器健康狀態

```bash
# 查看容器健康檢查
docker inspect harbor-registry | grep -A 5 "HealthStatus"

# 或使用 docker-compose 查看
cd harbor
docker-compose ps
```

### 4.3 測試資料庫連接

```bash
# 測試 MySQL 連接
docker exec harbor-db mysql -u root -p -e "SELECT VERSION();"

# 測試 Redis 連接
docker exec harbor-db redis-cli ping
```

## 5. 驗證步驟

### 5.1 訪問 Harbor 管理界面

#### HTTP 模式
```bash
# 瀏覽器訪問
http://registry.example.com:8080

# 或使用 curl 測試
curl http://registry.example.com:8080
```

#### HTTPS 模式（需配置 SSL 憑證）
```bash
# 瀏覽器訪問
https://registry.example.com

# 或使用 curl 測試（忽略證書驗證）
curl -k https://registry.example.com
```

### 5.2 登入管理後台

預設管理員帳號：
- **使用者名稱：** `admin`
- **密碼：** `Harbor12345`

```bash
# 登入後台
http://registry.example.com:8080

# 使用 admin/Harbor12345 登入
```

### 5.3 創建測試專案

1. 登入後台後，點擊「專案管理」
2. 創建新專案，例如 `myproject`
3. 確認專案創建成功

### 5.4 測試 Docker 客戶端登入

```bash
# 配置 Docker 客戶端（若使用 HTTP 模式）
# 編輯 /etc/docker/daemon.json
cat > /etc/docker/daemon.json << EOF
{
  "insecure-registries": ["registry.example.com:8080"]
}
EOF
systemctl restart docker

# 測試登入
docker login registry.example.com:8080
Username: admin
Password: Harbor12345

# 或使用 API 驗證
docker login -u admin -p Harbor12345 registry.example.com:8080
```

### 5.5 測試鏡像推送與拉取

#### 推送測試鏡像

```bash
# 創建測試鏡像
echo "Hello Harbor" | docker run --rm -i alpine cat > /tmp/hello.txt
docker tag alpine myproject/hello:latest

# 推送鏡像
docker push myproject/hello:latest

# 驗證推送成功
docker images
# 應該看到 myproject/hello:latest
```

#### 拉取測試鏡像

```bash
# 拉取鏡像
docker pull myproject/hello:latest

# 驗證拉取成功
docker images
# 應該看到 myproject/hello:latest
```

### 5.6 測試漏洞掃描功能（若啟用 Trivy）

```bash
# 登入後台，進入「掃描」頁面
# 點擊「掃描所有」按鈕

# 或使用 API 測試
curl -k https://registry.example.com/api/v2.0/scans

# 檢查掃描結果
curl -k https://registry.example.com/api/v2.0/scans/myproject/hello:latest
```

### 5.7 測試權限控制

```bash
# 創建普通用戶
# 登入後台，進入「使用者管理」
# 點擊「新增使用者」

# 測試權限
docker login -u username -p password registry.example.com:8080
# 普通用戶應只能訪問其有權限的專案
```

## 6. 常見問題排查

### 6.1 安裝失敗

```bash
# 查看日誌
cd harbor
docker logs harbor-db
docker logs harbor-registry
docker logs harbor-jobservice

# 或查看所有日誌
sudo journalctl -u harbor.service
```

### 6.2 端口被佔用

```bash
# 檢查端口占用情況
netstat -tlnp | grep 8080
# 或
ss -tlnp | grep 8080
```

### 6.3 證書問題

```bash
# 生成自簽署證書
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/harbor/ssl/harbor.key \
  -out /etc/harbor/ssl/harbor.crt \
  -subj "/C=TW/ST=臺灣/L=台北/O=Harbor/CN=registry.example.com"
```

### 6.4 Trivy 掃描失敗

```bash
# 手動更新漏洞資料庫
curl -L https://harbor-trivy.s3-cn-hangzhou.aliyuncs.com/trivy-db/repo/trivy.json \
  -o /data/trivy/trivy.json
```

## 7. 安全建議

1. **修改預設密碼**：立即修改 admin 密碼
2. **啟用 HTTPS**：配置 SSL 證書，避免使用 HTTP
3. **啟用多因素認證**：為重要用戶啟用 MFA
4. **定期更新**：保持 Harbor 為最新版本
5. **啟用漏洞掃描**：啟用 Trivy 並定期掃描
6. **限制訪問**：配置防火牆規則，僅允許必要 IP 訪問
7. **啟用審計日誌**：記錄所有操作日誌

## 8. 參考文檔

- [Harbor 官方文檔](https://goharbor.io/docs/main/)
- [Harbor GitHub](https://github.com/goharbor/harbor)
- [Harbor 安裝配置文檔](https://goharbor.io/docs/main/install-config/)
- [CNCF TAG Security 自我評估](https://tag-security.cncf.io/community/assessments/projects/harbor/self-assessment/)

**報告結束**
