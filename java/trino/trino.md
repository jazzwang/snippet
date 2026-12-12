# Trino 安裝、測試與驗證技術報告

**建立時間：** 2026-12-12  
**版本：** Trino 484  
**撰寫目的：** 提供完整的 Trino 安裝、測試與驗證步驟，包含 Docker 容器化部署方式

## 目錄

1. [前言](#前言)
2. [系統需求](#系統需求)
3. [安裝步驟](#安裝步驟)
4. [配置設定](#配置設定)
5. [測試與驗證](#測試與驗證)
6. [常見問題排解](#常見問題排解)

## 前言

Trino 是一個快速的分佈式 SQL 查詢引擎，用於大資料分析。本報告提供完整的安裝、測試與驗證步驟，採用 Docker 容器化部署方式，適合開發測試與快速驗證環境。

## 系統需求

### 基本要求

- **作業系統：** Linux 或 macOS
- **記憶體：** 至少 2GB（建議 4GB 以上）
- **磁碟空間：** 至少 1GB（用於配置檔案與日誌）
- **網路：** 可存取 Docker Hub 或 Maven 中央倉庫

### Docker 要求

- **Docker Engine：** 最新版
- **Docker Compose（選用）：** 用於自動化部署
- **端口：** 8080（預設 Trino HTTP 端口）

### Java 要求（如需自行編譯）

- **Java 版本：** Java 25.0.1+，64-bit
- **Maven：** 最新版本

## 安裝步驟

### 方法一：使用 Docker 快速啟動（推薦）

#### 步驟 1：拉取 Trino 影像

```bash
docker pull trinodb/trino:latest
```

或使用特定版本：

```bash
docker pull trinodb/trino:484
```

#### 步驟 2：啟動 Trino 容器

基本命令：

```bash
docker run --name trino -d -p 8080:8080 trinodb/trino
```

#### 步驟 3：驗證容器狀態

```bash
docker ps
```

預期輸出應顯示：

```
CONTAINER ID   IMAGE               COMMAND                  STATUS
955c3b3d3d0a   trinodb/trino:390   "/usr/lib/trino/bin/…"   Up 39 hours (healthy)
```

容器狀態應為 `(healthy)` 或 `(health: starting)`。

### 方法二：使用 Docker Compose（推薦用於持續運轉環境）

#### 步驟 1：建立 Docker Compose 配置檔案

建立 `docker-compose.yml` 檔案：

```yaml
version: '3.8'

services:
  trino:
    image: trinodb/trino:latest
    container_name: trino
    ports:
      - "8080:8080"
    volumes:
      - ./etc:/etc/trino
      - ./data:/data/trino
    environment:
      - CATALOG_MANAGEMENT=dynamic
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:8080/jdbc"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    restart: unless-stopped
```

#### 步驟 2：啟動服務

```bash
docker-compose up -d
```

#### 步驟 3：查看日誌

```bash
docker-compose logs -f trino
```

等待看到以下訊息表示啟動完成：

```
INFO      main    io.trino.server.Server  ======== SERVER STARTED ========
```

## 配置設定

### 預設配置

Trino 影像包含預設配置，包含以下範本目錄：

- `/etc/trino/node.properties` - 節點屬性
- `/etc/trino/config.properties` - 主要配置
- `/etc/trino/log.properties` - 日誌設定
- `/etc/trino/catalog/tpch.properties` - TPC-H 範例資料庫

### 自訂配置

#### 步驟 1：建立配置目錄結構

```bash
mkdir -p ~/trino/etc
mkdir -p ~/trino/data
```

#### 步驟 2：自訂節點配置（node.properties）

```properties
node.id=localhost
node.environment=development
node.data-dir=/data/trino
node.zookeeper-servers=
node.http-server.http.port=8080
node.web-ui.enabled=true
node.rpc.enabled=true
node.log.max-history=4
node.log.max-bytes=104857600
node.log.file-size-limit=104857600
node.log.max-files=32
```

#### 步驟 3：自訂主要配置（config.properties）

```properties
# 節點屬性
node.id=localhost

# 伺服器屬性
http.server.http.enabled=true
http.server.http.port=8080
http.server.https.enabled=false

# 記憶體配置
query.max-memory=4GB
query.max-memory-per-node=1GB
coordinator.max-memory=4GB
worker.max-memory=4GB

# 執行緒池
max-threads=2048

# 日誌
log.max-history=4
log.max-bytes=104857600
log.file-size-limit=104857600
log.max-files=32
```

#### 步驟 4：使用自訂配置啟動容器

```bash
docker run --name trino -d \
  -p 8080:8080 \
  -v ~/trino/etc:/etc/trino \
  -v ~/trino/data:/data/trino \
  trinodb/trino
```

### 配置參數說明

| 參數 | 說明 | 預設值 |
|------|------|--------|
| `node.id` | 節點識別名稱 | 主機名稱 |
| `http.server.http.port` | HTTP 伺服器端口 | 8080 |
| `query.max-memory` | 查詢最大記憶體 | 未設定 |
| `max-threads` | 最大執行緒數 | 2048 |
| `catalog-management` | 目錄管理方式 | static |

## 測試與驗證

### 方法一：使用 Docker CLI 執行測試查詢

#### 步驟 1：進入 Trino 容器

```bash
docker exec -it trino trino
```

#### 步驟 2：執行測試查詢

查看節點資訊：

```sql
SELECT * FROM system.runtime.nodes;
```

預期結果應顯示至少一個節點，狀態為 `ONLINE`：

```
node_tag        node_id      type    state    max_memory        memory_used    scheduler_id
--------------- ------------ ------- -------- ----------------- -------------- -----------------
localhost       localhost    COORDINATOR   ONLINE     17179869184      0              8080-0
```

查看 TPC-H 範例資料庫：

```sql
SELECT * FROM tpch.tiny.region;
```

預期結果：

```
region
-------
AMERICA
ANTARCTICA
ARCTIC
AFRICA
EUROPE
ASIA
```

#### 步驟 3：執行聚合查詢

測試查詢效能：

```sql
SELECT COUNT(*) FROM tpch.sf1.nation;
```

預期結果：

```
_count_
--------
    25
```

#### 步驟 4：執行連接查詢測試

```sql
SELECT n.name, r.name as region
FROM tpch.sf1.nation n
JOIN tpch.sf1.region r ON n.r_regionkey = r.regionkey
WHERE r.name = 'AMERICA'
LIMIT 5;
```

#### 步驟 5：退出 CLI

```
quit
```

### 方法二：使用外部 Trino CLI 連接

#### 步驟 1：安裝 Trino CLI（選用）

```bash
# Linux / macOS
wget https://repo1.maven.org/maven2/io/trino/trino-cli/484/trino-cli-484-executable.jar

# 或使用 Docker
docker pull trinodb/trino-cli:latest
```

#### 步驟 2：執行查詢

```bash
java -jar trino-cli-484-executable.jar
```

預設連接 `localhost:8080`。

執行測試查詢：

```sql
SELECT * FROM system.runtime.nodes;
```

### 方法三：使用 Web UI 驗證

#### 步驟 1：開啟瀏覽器

訪問：

```
http://localhost:8080
```

#### 步驟 2：驗證介面

應看到 Trino Web UI 首頁，包含：

- 快速統計（Queries, Splits, 行數等）
- 查詢記錄列表
- 配置資訊

#### 步驟 3：使用 Web UI 執行查詢

在查詢輸入框執行：

```sql
SELECT * FROM system.runtime.nodes LIMIT 10;
```

### 方法四：使用 JDBC 驅動測試

#### 步驟 1：建立測試連接（Java 範例）

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class TrinoTest {
    public static void main(String[] args) throws Exception {
        String url = "jdbc:trino:";
        String user = "trino";
        
        try (Connection conn = DriverManager.getConnection(url, user);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery("SELECT * FROM system.runtime.nodes")) {
            
            while (rs.next()) {
                String nodeId = rs.getString("node_id");
                String state = rs.getString("state");
                System.out.println("Node: " + nodeId + ", State: " + state);
            }
        }
    }
}
```

### 驗證清單

| 檢查項目 | 命令 | 預期結果 |
|----------|------|----------|
| 容器運行中 | `docker ps` | STATUS 包含 `Up` |
| 容器健康狀態 | `docker ps` | 狀態顯示 `(healthy)` |
| Trino 服務啟動 | `docker logs trino` | 看到 `SERVER STARTED` |
| 節點查詢 | `SELECT * FROM system.runtime.nodes` | 至少一個 ONLINE 節點 |
| TPC-H 資料 | `SELECT * FROM tpch.tiny.region` | 返回 7 個區域 |
| Web UI 可存取 | 瀏覽器訪問 8080 | 顯示 Trino 介面 |

## 常見問題排解

### 問題 1：端口 8080 被佔用

**症狀：** `BindException: Address already in use`

**解決方案：**

```bash
# 殺掉占用端口的程序
lsof -i :8080
kill -9 <PID>

# 或使用其他端口
docker run --name trino -d -p 8081:8080 trinodb/trino
```

### 問題 2：容器無法啟動

**症狀：** 容器狀態為 `Exited`

**診斷：**

```bash
# 查看日誌
docker logs trino

# 查看容器狀態
docker inspect trino
```

**常見原因：**

- Java 版本不支援（需要 Java 25+）
- 記憶體不足
- 端口衝突

### 問題 3：查詢失敗，找不到資料

**症狀：** `Catalog tpch not found`

**解決方案：**

```sql
-- 列出所有目錄
SHOW CATALOGS;

-- 如果目錄不存在，使用動態目錄管理
CREATE CATALOG tpch 
  WITH (
    'type' = 'file',
    'catalog.properties.dir' = '/etc/trino/catalog'
  );
```

### 問題 4：查詢速度很慢

**優化建議：**

```properties
# 增加記憶體配置
query.max-memory=8GB
query.max-memory-per-node=2GB

# 增加執行緒池
max-threads=4096

# 啟用查詢預取
query.result-storage.enabled=true
```

### 問題 5：需要連接外部資料來源

**配置 MySQL 連接範例：**

在 `/etc/trino/catalog/mysql.properties` 建立：

```properties
connector.name=mysql
mysql.hosts=your-db-host:3306
mysql.user=your-username
mysql.password=your-password
```

## 參考資源

- [Trino 官方文件](https://trino.io/docs/current/)
- [Trino 下載頁面](https://trino.io/download.html)
- [Trino Docker 影像](https://hub.docker.com/r/trinodb/trino)
- [Trino Slack 社群](https://trino.io/slack.html)
- [Trino 貢獻指南](https://github.com/trinodb/trino/blob/master/.github/CONTRIBUTING.md)

## 附錄

### A. 完整啟動流程範例

```bash
#!/bin/bash
# trino-setup.sh - Trino 快速部署腳本

set -e

echo "=== Trino 安裝與驗證 ==="

# 拉取影像
echo "1. 拉取 Trino 影像..."
docker pull trinodb/trino:latest

# 啟動容器
echo "2. 啟動 Trino 容器..."
docker run --name trino -d -p 8080:8080 trinodb/trino

# 等待容器健康檢查通過
echo "3. 等待服務啟動..."
sleep 30

# 驗證容器狀態
echo "4. 驗證容器狀態..."
docker ps | grep trino

# 執行測試查詢
echo "5. 執行測試查詢..."
docker exec trino trino -c "SELECT * FROM system.runtime.nodes;"

# 顯示 Web UI 連結
echo ""
echo "=== Trino 已啟動 ==="
echo "Web UI: http://localhost:8080"
echo "CLI: docker exec trino trino"
echo ""
echo "祝您使用愉快！"
```

### B. 容器清理腳本

```bash
#!/bin/bash
# trino-cleanup.sh

echo "=== 停止 Trino 容器 ==="
docker stop trino

echo "=== 移除 Trino 容器 ==="
docker rm trino

echo "=== 清理完成 ==="
```

**文件版本：** 1.0  
**最後更新：** 2026-12-12  
**作者：** AI Assistant
