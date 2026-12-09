# Litestream 技術報告

## 概述

Litestream 是一個獨立的 SQLite 災難復原工具。它會在後台運轉，追蹤 SQLite 寫入前（Write-Ahead Logging，WAL）日誌的變化，並增量複製它們到本地檔案或支援的遠端儲存後端。

**主要特性：**
- 持續串流 SQLite 變更到您的偏好雲儲存或本地檔案
- 若伺服器當機，可快速復原到最近的已複製交易
- 作為獨立運算單位運作，無需修改現有程式碼
- 僅需極低成本的物件儲存空間

## 安裝步驟

### 方法一：使用預先編譯的二進位檔案（推薦）

Litestream 提供預先編譯的二進位檔案，支援以下平台：

- **Linux**: amd64, arm64, armv6, armv7
- **macOS**: amd64, arm64

#### macOS（使用 Homebrew）

```bash
# 安裝 Homebrew（如尚未安裝）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 使用 Homebrew 安裝 Litestream
brew tap benbjohnson/litestream
brew install litestream

# 驗證安裝
litestream version
```

#### Linux（Debian/Ubuntu）

```bash
# 下載最新版本（請視情況更換版本號）
wget https://github.com/benbjohnson/litestream/releases/download/v0.5.20/litestream-0.5.20-linux-x86_64.deb

# 安裝
sudo dpkg -i litestream-0.5.20-linux-x86_64.deb

# 驗證安裝
litestream version
```

#### 從原始碼編譯

```bash
# 克隆原始碼庫
git clone https://github.com/benbjohnson/litestream.git
cd litestream

# 編譯
make

# 或使用 go build
go build -o litestream ./cmd/litestream

# 驗證
./litestream version
```

### 方法二：Docker

```bash
# 使用 Docker 安裝
docker pull litestream/litestream

# 驗證
docker run --rm litestream/litestream version
```

## 測試步驟

### 步驟一：準備測試環境

```bash
# 1. 建立測試目錄
mkdir -p /tmp/litestream-test
cd /tmp/litestream-test

# 2. 建立測試 SQLite 資料庫（使用 WAL 模式）
sqlite3 test.db <<EOF
PRAGMA journal_mode=WAL;
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL
);
CREATE INDEX idx_users_email ON users(email);
INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
INSERT INTO users (name, email) VALUES ('Bob', 'bob@example.com');
EOF

# 3. 驗證資料庫內容
sqlite3 test.db "SELECT * FROM users;"
```

### 步驟二：設定環境變數（如使用 S3 儲存）

```bash
# 設定 MinIO 環境變數（如需使用 S3 後端）
export LITESTREAM_ACCESS_KEY_ID=minioadmin
export LITESTREAM_SECRET_ACCESS_KEY=minioadmin
```

### 步驟三：啟動複製（Replication）

#### 方式 A：使用配置檔案（推薦用於生產環境）

建立 `/etc/litestream.yml` 或專案目錄下的 `litestream.yml`：

```yaml
dbs:
  - path: /tmp/litestream-test/test.db
    replica:
      type: file
      path: /tmp/litestream-test/backup/test.db
```

或使用 S3 後端：

```yaml
dbs:
  - path: /tmp/litestream-test/test.db
    replica:
      type: s3
      bucket: my-test-bucket
      path: test.db
      endpoint: http://localhost:9000
      region: us-east-1
      access-key-id: ${LITESTREAM_ACCESS_KEY_ID}
      secret-access-key: ${LITESTREAM_SECRET_ACCESS_KEY}
```

啟動 Litestream：

```bash
# 使用配置檔案
litestream replicate /etc/litestream.yml

# 或直接指定資料庫和備份位置
litestream replicate /tmp/litestream-test/test.db /tmp/litestream-test/backup/test.db
```

#### 方式 B：命令列模式（快速測試）

```bash
# 啟動複製
litestream replicate /tmp/litestream-test/test.db /tmp/litestream-test/backup/test.db

# 或使用 S3 後端
litestream replicate /tmp/litestream-test/test.db s3://mybkt.localhost:9000/test.db
```

### 步驟四：驗證複製運作

```bash
# 查看 Litestream 狀態
litestream status

# 列出管理的資料庫
litestream list

# 查看詳細資訊（需要正在運行的 daemon）
litestream info
```

**預期輸出：**
```
Running databases:
  /tmp/litestream-test/test.db
    replica: /tmp/litestream-test/backup/test.db
      last sync: 2024-01-15 10:30:45
      txid: 5
      WAL size: 1234 bytes
```

## 驗證步驟

### 步驟一：檢查本地資料庫狀態

```bash
# 查看資料庫的交易 ID 和 WAL 檔案大小
litestream status

# 或手動檢查 WAL 檔案
ls -la /tmp/litestream-test/test.db-*
```

### 步驟二：驗證備份完整性

```bash
# 強制同步並等待完成
litestream sync -wait

# 查看同步結果
litestream sync -json
```

**預期 JSON 輸出：**
```json
{
  "db_path": "/tmp/litestream-test/test.db",
  "txid": 5,
  "replica_txid": 5,
  "duration_ms": 150
}
```

### 步驟三：復原並驗證（Restore）

```bash
# 復原到新的檔案（不會覆蓋現有檔案）
litestream restore -o /tmp/litestream-test/test-restored.db /tmp/litestream-test/backup/test.db

# 驗證資料庫完整性
sqlite3 /tmp/litestream-test/test-restored.db "PRAGMA integrity_check;"

# 驗證資料內容
sqlite3 /tmp/litestream-test/test-restored.db "SELECT * FROM users;"
```

**預期輸出：**
```
# PRAGMA integrity_check 應該返回
ok

# SELECT * FROM users 應該返回
1|Alice|alice@example.com
2|Bob|bob@example.com
```

### 步驟四：時點復原（Point-in-Time Recovery）

```bash
# 列出可用的 LTX 檔案（包含歷史備份）
litestream ltx /tmp/litestream-test/test.db

# 復原到特定時間點（需使用時間戳記）
litestream restore -timestamp 2024-01-15T10:30:00Z -o /tmp/restore-point.db /tmp/litestream-test/backup/test.db

# 復原到特定交易 ID
litestream restore -txid 3 -o /tmp/txid-3.db /tmp/litestream-test/backup/test.db
```

### 步驟五：持續復原模式（Follow Mode）

```bash
# 啟動持續復原模式（將備份作為唯讀副檔本）
litestream restore -f -o /tmp/follow-readonly.db /tmp/litestream-test/backup/test.db
```

### 步驟六：資料完整性檢查

```bash
# 快速完整性檢查（僅檢查結構）
sqlite3 /tmp/litestream-test/test-restored.db "PRAGMA quick_check;"

# 完整完整性檢查（包括索引內容和 UNIQUE 約束）
sqlite3 /tmp/litestream-test/test-restored.db "PRAGMA integrity_check;"

# 驗證行數
sqlite3 /tmp/litestream-test/test-restored.db "SELECT COUNT(*) FROM users;"
```

### 步驟七：中斷測試（模擬伺服器當機）

```bash
# 1. 停止 Litestream
litestream stop

# 2. 刪除本地資料庫（模擬資料遺失）
rm /tmp/litestream-test/test.db*

# 3. 從備份復原
litestream restore -o /tmp/litestream-test/test-recovered.db /tmp/litestream-test/backup/test.db

# 4. 驗證復原成功
sqlite3 /tmp/litestream-test/test-recovered.db "SELECT * FROM users;"
```

## 常用命令參考

### 監控命令

```bash
# 查看資料庫狀態
litestream status

# 列出所有管理的資料庫
litestream list

# 查看 daemon 資訊
litestream info

# 強制同步 WAL 到備份
litestream sync
litestream sync -wait      # 等待同步完成
litestream sync -json      # 以 JSON 格式輸出
```

### 控制命令

```bash
# 啟動複製（需要已註冊的資料庫）
litestream start DB_PATH

# 停止複製（保留資料庫配置）
litestream stop DB_PATH

# 重置資料庫（刪除備份）
litestream reset DB_PATH
```

### 復原命令

```bash
# 復原最新備份
litestream restore -o /path/to/restored.db SOURCE_URL

# 時點復原
litestream restore -timestamp 2024-01-15T10:30:00Z -o /tmp/db SOURCE_URL

# 特定交易 ID 復原
litestream restore -txid 1000 -o /tmp/db SOURCE_URL

# 持續復原模式
litestream restore -f -o /tmp/follow.db SOURCE_URL

# 復原時執行完整性檢查
litestream restore -integrity-check quick /path/to/db SOURCE_URL
```

### 其他命令

```bash
# 查看 LTX 檔案歷史
litestream ltx DB_PATH

# 顯示版本
litestream version

# 列出已註冊的資料庫
litestream list
```

## 配置檔案範例

### 基本配置

```yaml
# /etc/litestream.yml 或專案目錄下的 litestream.yml
dbs:
  - path: /var/lib/myapp/database.db
    replica:
      type: file
      path: /var/backups/database.db
```

### S3 配置

```yaml
dbs:
  - path: /var/lib/myapp/database.db
    replica:
      type: s3
      bucket: myapp-backups
      path: database.db
      region: us-east-1
      access-key-id: ${AWS_ACCESS_KEY_ID}
      secret-access-key: ${AWS_SECRET_ACCESS_KEY}
```

### 多後端配置

```yaml
dbs:
  - path: /var/lib/myapp/database.db
    replica:
      type: s3
      bucket: primary-backups
      path: database.db
      region: us-east-1
      access-key-id: ${PRIMARY_ACCESS_KEY}
      secret-access-key: ${PRIMARY_SECRET_KEY}
    replica:
      type: s3
      bucket: secondary-backups
      path: database.db
      region: eu-west-1
      access-key-id: ${SECONDARY_ACCESS_KEY}
      secret-access-key: ${SECONDARY_SECRET_KEY}
```

### 自訂同步間隔

```yaml
dbs:
  - path: /var/lib/myapp/database.db
    replica:
      type: file
      path: /var/backups/database.db
      sync-interval: 1s  # 自訂同步間隔
```

## systemd 服務設定

### 基本服務檔案

```ini
# /etc/systemd/system/litestream.service
[Unit]
Description=Litestream - SQLite replication daemon
After=network.target

[Service]
Type=simple
Restart=always
RestartSec=5s
ExecStart=/usr/bin/litestream replicate -config /etc/litestream.yml
User=www-data
Group=www-data
Environment="LITESTREAM_ACCESS_KEY_ID=your-access-key"
Environment="LITESTREAM_SECRET_ACCESS_KEY=your-secret-key"
WorkingDirectory=/var/lib/myapp
StandardOutput=journal
StandardError=journal
SyslogIdentifier=litestream

[Install]
WantedBy=multi-user.target
```

### 啟動服務

```bash
# 載入服務設定
sudo systemctl daemon-reload

# 啟用並啟動服務
sudo systemctl enable --now litestream

# 查看服務狀態
sudo systemctl status litestream

# 查看日誌
sudo journalctl -u litestream -f

# 手動停止
sudo systemctl stop litestream
```

## 環境變數參考

| 變數名稱 | 說明 |
|---------|------|
| `LITESTREAM_ACCESS_KEY_ID` | S3 存取金鑰 ID |
| `LITESTREAM_SECRET_ACCESS_KEY` | S3 機密存取金鑰 |
| `LITESTREAM_CONFIG` | 配置檔案路徑（預設 `/etc/litestream.yml`） |
| `AWS_ACCESS_KEY_ID` | AWS 存取金鑰 ID（與 LITESTREAM_ACCESS_KEY_ID 相容） |
| `AWS_SECRET_ACCESS_KEY` | AWS 機密存取金鑰（與 LITESTREAM_SECRET_ACCESS_KEY 相容） |

**重要：** 環境變數的優先順序高於配置檔案。如果設定衝突，環境變數會覆蓋配置檔案的值。

## 故障排除

### 常見問題

#### 問題 1：資料庫損壞

```bash
# 1. 停止 Litestream
litestream stop

# 2. 執行 SQLite 完整性檢查
sqlite3 /path/to/db.sqlite "PRAGMA integrity_check;"

# 3. 如果損壞，從備份復原
litestream restore -o /path/to/recovered.db /path/to/db.sqlite
```

#### 問題 2：同步延遲

```bash
# 查看當前狀態
litestream status

# 強制立即同步
litestream sync -wait

# 查看詳細同步資訊
litestream sync -json
```

#### 問題 3：權限錯誤

```bash
# 確保資料庫和備份目錄有正確權限
sudo chown -R www-data:www-data /var/lib/myapp
sudo chown -R www-data:www-data /var/backups
sudo chmod 755 /var/backups

# 設定檔案權限
sudo chmod 644 /var/lib/myapp/database.db
sudo chmod 644 /var/backups/database.db
```

#### 問題 4：無法連接到 S3

```bash
# 檢查環境變數
echo $LITESTREAM_ACCESS_KEY_ID
echo $LITESTREAM_SECRET_ACCESS_KEY

# 測試 S3 連接
aws s3 ls s3://bucket-name/path/to/file

# 檢查網路連線
curl http://localhost:9000/
```

## 最佳實踐

### 1. 使用 WAL 模式

```bash
sqlite3 database.db "PRAGMA journal_mode=WAL;"
```

### 2. 定期驗證備份

```bash
#!/bin/bash
# litestream-verify.sh

litestream restore -o /tmp/verify.db s3://my-app-backups/prod/app.db
sqlite3 /tmp/verify.db "PRAGMA integrity_check;"
sqlite3 /tmp/verify.db "SELECT COUNT(*) FROM users;"
```

### 3. 使用環境變數而非配置檔案

```yaml
# 不要在配置檔案中明文存放金鑰
dbs:
  - path: /path/to/db
    replica:
      type: s3
      bucket: ${BUCKET_NAME}
      path: db
      endpoint: ${S3_ENDPOINT}
      region: ${S3_REGION}
      access-key-id: ${LITESTREAM_ACCESS_KEY_ID}
      secret-access-key: ${LITESTREAM_SECRET_ACCESS_KEY}
```

### 4. 設定自動重啟

使用 systemd 服務的 `Restart=always` 選項確保 Litestream 在異常後自動重啟。

### 5. 監控和告警

```bash
# 監控腳本範例
#!/bin/bash
# litestream-monitor.sh

# 檢查 Litestream 是否運行
if ! pgrep -x litestream > /dev/null; then
    echo "WARNING: Litestream is not running!" | mail -s "Litestream Alert" admin@example.com
    systemctl start litestream
fi

# 檢查最後一次同步時間
LAST_SYNC=$(litestream status | grep "last sync" | head -1)
echo "Last sync: $LAST_SYNC"
```

## 參考資源

- **官方網站**: https://litestream.io
- **原始碼庫**: https://github.com/benbjohnson/litestream
- **GitHub Issues**: https://github.com/benbjohnson/litestream/issues
- **配置參考**: https://litestream.io/reference/config/
- **S3 後端指南**: https://litestream.io/guides/s3/
- **Systemd 服務指南**: https://litestream.io/guides/systemd/
- **故障排除**: https://litestream.io/docs/troubleshooting/

## 版本資訊

- **最新版本**: v0.5.20
- **狀態**: Beta（活躍維護中）
- **授權條款**: MIT License
- **Docker Pulls**: [查看統計](https://hub.docker.com/r/litestream/litestream/)

*技術報告生成日期：2024-01-15*
*基於 Litestream 官方文件及最佳實踐彙整*
