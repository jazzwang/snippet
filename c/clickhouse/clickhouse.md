# ClickHouse 技術報告

**日期：** 2026-12-12  
**來源：** [ClickHouse GitHub 倉庫](https://github.com/clickhouse/clickhouse)  
**版本：** 26.9 (最新發行版本)

## 目錄

1. [簡介](#簡介)
2. [系統需求](#系統需求)
3. [快速安裝](#快速安裝)
4. [詳細安裝步驟](#詳細安裝步驟)
5. [啟動與驗證](#啟動與驗證)
6. [測試查詢](#測試查詢)
7. [常見問題排查](#常見問題排查)
8. [參考資源](#參考資源)

## 簡介

ClickHouse® 是一個開源的欄位導向（column-oriented）資料庫管理系統，允許在即時環境中產生分析性數據報告。它專為高速數據查詢和分析而設計，特別適合處理大規模數據集的即席查詢和 OLAP（在線分析處理）工作負載。

### 主要特性

- **高速查詢性能**：利用欄位導向存儲和向量化執行引擎，查詢速度比行導向資料庫快 10-400 倍
- **水平擴展能力**：支援分布式查詢和多副本配置
- **實時分析**：適合流式數據處理和實時分析場景
- **豐富的聚合函數**：內建大量用於分析數據的聚合函數
- **壓縮效率高**：數據壓縮比可達 10 倍以上

## 系統需求

### 最低要求

- **作業系統**：
  - Linux（推薦 CentOS 7/8、Ubuntu 18.04+、Debian 10+）
  - macOS（x86_64 和 ARM64）
  - Windows Subsystem for Linux (WSL)
  - FreeBSD

- **CPU**：建議至少 2 核心

- **記憶體**：建議至少 4 GB RAM

- **磁碟空間**：
  - 安裝至少需要 2.5 GB
  - 數據存儲需求取決於實際使用量

### 生產環境建議

- **記憶體**：建議 8 GB 或以上
- **磁碟**：SSD 最佳，建議使用 10 Gbit 或更高頻寬的網路
- **Swap**：在生產環境中建議禁用交換分區或交換文件

## 快速安裝

### 使用 curl 安裝（推薦用於開發環境）

此方法會下載並安裝單個可執行文件（同時安裝 `clickhousectl` 命令線工具）：

```bash
curl https://clickhouse.com/ | sh
```

**注意**：
- 該腳本會自動偵測您的作業系統並選擇適合的二進制文件
- 在 Linux 和 macOS（x86_64 和 ARM64）上，這還會將 `clickhousectl` 安裝到 `~/.local/bin`
- 如果腳本提示 `~/.local/bin` 不在您的 `PATH` 中，請執行以下命令：

```bash
export PATH="$HOME/.local/bin:$PATH"
```

**執行安裝後**：
```bash
./clickhouse
```

您應該會看到一個微笑表情符號，表示 ClickHouse 伺服器正在啟動：

```
local-host :)
```

## 詳細安裝步驟

### 方法一：使用官方 Deb 軟件包（Debian/Ubuntu）

#### 1. 預先檢查

在安裝之前，請確認以下事項：

```bash
# 檢查是否有足夠的磁碟空間
df -h

# 建議禁用 Swap（生產環境）
sudo swapoff -a
```

#### 2. 添加官方倉庫

```bash
# 安裝必要的工具
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg

# 添加 ClickHouse GPG 金鑰
curl -fsSL 'https://packages.clickhouse.com/rpm/lts/repodata/repomd.xml.key' \
  | sudo gpg --dearmor -o /usr/share/keyrings/clickhouse-keyring.gpg

# 設定軟體源（根據系統架構）
ARCH=$(dpkg --print-architecture)
echo "deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg arch=${ARCH}] \
    https://packages.clickhouse.com/deb stable main" \
  | sudo tee /etc/apt/sources.list.d/clickhouse.list
```

#### 3. 安裝 ClickHouse

```bash
sudo apt-get update
sudo apt-get install -y clickhouse-server clickhouse-client
```

#### 4. 設定服務

```bash
# 設定 ClickHouse 服務
sudo clickhouse-server config --config-file /etc/clickhouse-server/config.xml

# 啟用並啟動服務
sudo systemctl enable clickhouse-server
sudo systemctl start clickhouse-server

# 查看服務狀態
sudo systemctl status clickhouse-server
```

### 方法二：使用 RPM 軟件包（CentOS/RHEL/Fedora）

#### 1. 添加官方倉庫

```bash
# 安裝 yum-utils
sudo yum install -y yum-utils

# 添加 ClickHouse 倉庫
sudo yum-config-manager --add-repo https://packages.clickhouse.com/rpm/clickhouse.repo
```

#### 2. 安裝 ClickHouse

```bash
sudo yum install -y clickhouse-server clickhouse-client
```

#### 3. 啟動服務

```bash
# 啟動並設定自動啟動
systemctl enable --now clickhouse-server
systemctl status clickhouse-server
```

### 方法三：使用 tgz 壓縮檔（通用 Linux 發行版）

```bash
# 下載最新的穩定版本
wget https://packages.clickhouse.com/deb/stable/clickhouse-latest/clickhouse-server-<version>-<arch>.tgz

# 解壓縮
tar -xzf clickhouse-server-<version>-<arch>.tgz

# 複製二進制文件到系統目錄
sudo cp clickhouse-server-<version>-<arch>/usr/bin/clickhouse* /usr/bin/
sudo cp clickhouse-server-<version>-<arch>/etc/clickhouse-server/ /etc/
sudo cp clickhouse-server-<version>-<arch>/etc/init.d/clickhouse-server /etc/init.d/

# 設定並啟動
sudo update-rc.d clickhouse-server defaults
sudo /etc/init.d/clickhouse-server start
```

### 方法四：使用 Docker（開發環境推薦）

```bash
# 拉取官方镜像
docker pull clickhouse/clickhouse-server

# 啟動容器
docker run -d --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  --network=host \
  clickhouse/clickhouse-server

# 查看容器狀態
docker ps -a
```

**注意**：
- 從 ClickHouse 24.11 開始，Ubuntu 镜像使用 `ubuntu:22.04` 作為基礎镜像
- 要求 Docker 版本 >= 20.10.10

## 啟動與驗證

### 使用 clickhousectl 啟動（推薦）

```bash
# 啟動本地 ClickHouse 伺服器
clickhouse local start

# 查看伺服器狀態
clickhouse local status
```

### 使用命令行客戶端連接

```bash
# 使用 CLI 客戶端連接（預設本地）
clickhouse-client

# 或使用簡寫
clickhouse local

# 進入交互模式後，應看到類似以下提示：
Connected to ClickHouse server version xx.xx.x. :)
```

### 驗證服務狀態

```bash
# 檢查服務是否運行（Linux）
systemctl status clickhouse-server

# 使用 curl 檢查 HTTP 介面（預設端口 8123）
curl http://localhost:8123/ping

# 使用 telnet 檢查端口
telnet localhost 9000
telnet localhost 8123
```

### 查看伺服器資訊

```bash
# 在 CLI 中執行
clickhouse-client -q "SELECT version()"

# 查看伺服器配置
clickhouse-client -q "SHOW CREATE DATABASE system"

# 查看伺服器資訊
clickhouse-client -q "SELECT name, value FROM system.settings WHERE database = 'system'"
```

## 測試查詢

### 步驟 1：創建資料庫

```sql
-- 創建資料庫（如果不存在）
CREATE DATABASE IF NOT EXISTS test_db;

-- 驗證資料庫創建成功
SHOW DATABASES;
```

### 步驟 2：創建測試表格

```sql
-- 創建測試表
CREATE TABLE test_db.users (
    user_id UInt32,
    message String,
    timestamp DateTime,
    metric Float32
) ENGINE = MergeTree()
PRIMARY KEY (user_id);
```

### 步驟 3：插入測試數據

```sql
-- 插入測試數據
INSERT INTO test_db.users VALUES
    (1, 'Hello, ClickHouse!', now(), 1.5),
    (2, 'Testing data insertion', now(), 2.5),
    (3, 'Another test record', now(), 3.5),
    (100, 'High user ID test', now(), 10.5),
    (1000, 'Large ID test', now(), 100.5);
```

### 步驟 4：執行查詢測試

```sql
-- 測試基本選擇查詢
SELECT * FROM test_db.users ORDER BY user_id;

-- 測試聚合查詢
SELECT 
    count() AS total_rows,
    sum(metric) AS total_metric,
    avg(metric) AS avg_metric,
    min(metric) AS min_metric,
    max(metric) AS max_metric
FROM test_db.users;

-- 測試過濾查詢
SELECT * FROM test_db.users 
WHERE metric > 5.0 
ORDER BY user_id;

-- 測試時間範圍查詢
SELECT * FROM test_db.users 
WHERE timestamp >= now() - INTERVAL 1 DAY
ORDER BY timestamp;

-- 測試 GROUP BY 查詢
SELECT 
    metric,
    count() AS user_count
FROM test_db.users
GROUP BY metric
ORDER BY user_count DESC;
```

### 步驟 5：測試性能查詢

```sql
-- 測試大型數據集性能
SELECT 
    count() AS row_count,
    sum(toUInt64(user_id)) AS sum_user_id
FROM test_db.users
WHERE user_id > 0
GROUP BY (user_id % 10)
ORDER BY (user_id % 10);

-- 測試 ORDER BY 性能
SELECT * FROM test_db.users ORDER BY timestamp DESC LIMIT 10;

-- 測試多條件過濾
SELECT 
    user_id,
    message,
    metric
FROM test_db.users
WHERE user_id IN (1, 100, 1000)
  AND metric > 1.0
ORDER BY metric DESC;
```

### 步驟 6：測試系統查詢

```sql
-- 查看系統表
SHOW TABLES FROM system;

-- 查看伺服器版本
SELECT version() AS clickhouse_version;

-- 查看伺服器資訊
SELECT 
    name,
    value
FROM system.settings
WHERE database = 'system';

-- 查看當前執行中的查詢
SELECT 
    query,
    query_type,
    started_at,
    duration,
    rows_read,
    rows_written
FROM system.query_log
ORDER BY started_at DESC
LIMIT 10;
```

## 常見問題排查

### 問題 1：無法連接伺服器

```bash
# 檢查伺服器是否正在運行
systemctl status clickhouse-server

# 檢查端口是否開放
netstat -tlnp | grep -E '8123|9000'

# 檢查防火牆設定
sudo ufw status
# 或
sudo firewall-cmd --list-all
```

**解決方案**：
```bash
# 允許 8123 和 9000 端口通過防火牆
sudo ufw allow 8123/tcp
sudo ufw allow 9000/tcp
# 或
sudo firewall-cmd --add-port=8123/tcp --permanent
sudo firewall-cmd --add-port=9000/tcp --permanent
sudo firewall-cmd --reload
```

### 問題 2：記憶體不足

```bash
# 檢查記憶體使用情況
free -h

# 查看 ClickHouse 進程
ps aux | grep clickhouse
```

**解決方案**：
```bash
# 臨時增加 Swap（不建議用於生產環境）
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 或在 config.xml 中調整記憶體設定
```

### 問題 3：端口被占用

```bash
# 檢查端口占用情況
lsof -i :8123
lsof -i :9000

# 殺掉占用進程
sudo kill -9 <PID>
```

### 問題 4：數據庫權限問題

```sql
-- 創建管理員用戶
CREATE USER IF NOT EXISTS admin IDENTIFIED BY 'admin';

-- 授予所有權限
GRANT ALL ON *.* TO admin;

-- 刷新配置
FLUSH SETTINGS;

-- 測試連接
clickhouse-client --user admin --password admin
```

### 問題 5：無法執行查詢

```sql
-- 檢查是否有足夠的表空間
SHOW CREATE TABLE test_db.users;

-- 查看表引擎
SHOW TABLES FROM test_db;

-- 檢查表結構
DESCRIBE test_db.users;
```

### 問題 6：Docker 容器無法啟動

```bash
# 檢查容器日誌
docker logs some-clickhouse-server

# 檢查容器狀態
docker inspect some-clickhouse-server

# 重新創建容器
docker rm some-clickhouse-server
docker run -d --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  --network=host \
  clickhouse/clickhouse-server
```

## 參考資源

### 官方文件

- [ClickHouse 官方網站](https://clickhouse.com/)
- [官方文檔](https://clickhouse.com/docs/)
- [安裝指南](https://clickhouse.com/docs/zh/get-started/setup/install)
- [快速安裝](https://clickhouse.com/docs/zh/get-started/setup/self-managed/quick-install)
- [使用 clickhousectl 安裝](https://clickhouse.com/docs/zh/get-started/setup/self-managed/clickhousectl)
- [在 Debian/Ubuntu 上安裝](https://clickhouse.com/docs/zh/get-started/setup/self-managed/debian-ubuntu)
- [在 RPM 系統上安裝](https://clickhouse.com/docs/zh/get-started/setup/self-managed/redhat)

### 學習資源

- [ClickHouse Cloud](https://console.clickhouse.cloud/signUp) - 免費的雲端服務
- [ClickHouse Playground](https://clickhouse.com/playground) - 線上沙盒環境
- [YouTube 頻道](https://www.youtube.com/c/ClickHouseDB) - 教學影片
- [Blog](https://clickhouse.com/blog/) - 技術文章

### 社群資源

- [Slack](https://clickhouse.com/slack) - 即時社群討論
- [Telegram](https://telegram.me/clickhouse_en) - 社群頻道
- [GitHub Issues](https://github.com/ClickHouse/ClickHouse/issues) - 問題回報

### 相關工具

- `clickhouse-client` - 命令行客戶端
- `clickhouse-local` - 本地查詢工具
- `clickhouse-benchmark` - 效能測試工具

*本文檔最後更新：2026-12-12*
