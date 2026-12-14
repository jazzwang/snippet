# MinIO 安裝、測試與驗證技術報告

**文件版本**: 1.0  
**撰寫日期**: 2026-12-12  
**來源**: https://github.com/minio/minio

## 目錄

1. [簡介](#1-簡介)
2. [系統需求](#2-系統需求)
3. [環境準備](#3-環境準備)
4. [Step-by-Step 安裝](#4-step-by-step-安裝)
   - 4.1 使用 Go 安裝
   - 4.2 使用 Docker 安裝
5. [測試步驟](#5-測試步驟)
   - 5.1 使用 MinIO Console 測試
   - 5.2 使用 MinIO Client (mc) 測試
6. [驗證步驟](#6-驗證步驟)
7. [常見問題排解](#7-常見問題排解)
8. [注意事項](#8-注意事項)

## 1. 簡介

MinIO 是高性能、S3 相容的物件儲存解決方案，採用 GNU AGPL v3.0 授權。專為 AI/ML、分析與資料密集型工作負載設計，提供業界領先的性能。

**主要特性**：
- S3 API 相容，可與現有 S3 工具無縫整合
- 為 AI 與分析優化，適合大規模資料管線
- 高表現，適合要求嚴苛的儲存工作負載

> **注意**: MinIO 社群版現在僅以來源碼分發，不再提供預編譯的二進位檔。

## 2. 系統需求

### 2.1 軟體需求

- **Go 語言環境**: Go 1.24 或更高版本
- **Docker** (選用): 如選擇使用 Docker 安裝

### 2.2 硬體需求

- **記憶體**: 最少 512MB RAM
- **儲存空間**: 根據工作負載需求配置
- **網路**: TCP 端口 9000 (S3 API)、9001 (Console)

## 3. 環境準備

### 3.1 安裝 Go 環境 (如尚未安裝)

```bash
# 前往 Go 官方安裝頁面
https://golang.org/doc/install

# 執行以下命令安裝
go version

# 驗證安裝
go env
```

### 3.2 安裝 Docker (如選擇 Docker 方式)

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install docker.io docker-ce

# 驗證安裝
docker --version
docker info
```

### 3.3 下載 MinIO Client (mc)

```bash
# 下載 mc 工具
# macOS
brew install minio/mc/minio

# Linux
wget https://dl.min.io/client/mc/latest/mc-linux-amd64 -O /usr/local/bin/mc
chmod +x /usr/local/bin/mc

# 驗證安裝
mc --version
```

## 4. Step-by-Step 安裝

### 4.1 使用 Go 安裝

#### 步驟 1: 使用 Go 安裝 MinIO

```bash
# 使用 Go 安裝最新版本
go install github.com/minio/minio@latest

# 驗證安裝
which minio
minio version
```

#### 步驟 2: 啟動 MinIO 伺服器

```bash
# 啟動 Standalone 模式的 MinIO
# 使用預設路徑 /data 作為儲存根目錄
minio server /data

# 自定義啟動參數
minio server /data --console-address ":9001"

# 在後台運行（Linux）
nohup minio server /data > minio.log 2>&1 &

# 查看日誌
tail -f minio.log
```

#### 步驟 3: 記錄預設憑證

MinIO 使用以下預設根憑證：
- **帳號**: `minioadmin`
- **密碼**: `minioadmin`

#### 步驟 4: 訪問 MinIO Console

開啟瀏覽器，前往：
```
http://127.0.0.1:9000
```

使用預設帳號密碼登入。

### 4.2 使用 Docker 安裝

#### 步驟 1: 建立 Docker Image

```bash
# 從來源碼建置 Docker Image
docker build -t myminio:minio .

# 確認 Image 已建立
docker image ls
```

#### 步驟 2: 運行 MinIO Container

```bash
# 基本運行命令
docker run -p 9000:9000 -p 9001:9001 myminio:minio server /tmp/minio --console-address :9001

# 使用卷掛載（推薦）
docker run -p 9000:9000 -p 9001:9001 \
  -v /path/to/local/data:/data \
  myminio:minio server /data --console-address :9001

# 使用 Docker Compose (推薦用於生產環境)
# 建立 docker-compose.yml 檔案
cat > docker-compose.yml << 'EOF'
version: '3'

services:
  minio:
    image: minio/minio
    container_name: minio
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    volumes:
      - /path/to/local/data:/data
    command: server /data --console-address ":9001"
    healthcheck:
      test: ["CMD", "mc", "admin", "ping", "localhost:9000"]
      interval: 30s
      timeout: 20s
      retries: 3
EOF

# 啟動 Container
docker-compose up -d

# 查看運行狀態
docker-compose ps
```

#### 步驟 3: 訪問 MinIO Console

開啟瀏覽器，前往：
```
http://127.0.0.1:9001
```

## 5. 測試步驟

### 5.1 使用 MinIO Console 測試

#### 步驟 1: 開啟瀏覽器並登入

```
http://127.0.0.1:9000
```

使用預設帳號 `minioadmin` 和密碼 `minioadmin` 登入。

#### 步驟 2: 建立 Bucket

1. 在 Console 介面中點擊 "New Bucket"
2. 輸入 Bucket 名稱（例如：`data`）
3. 點擊 "Create"

#### 步驟 3: 上傳物件

1. 進入剛建立的 Bucket
2. 點擊 "Upload"
3. 選擇要上傳的檔案
4. 點擊 "Upload"

#### 步驟 4: 驗證物件

- 檢查 Bucket 中的物件列表
- 確認物件大小與類型正確

### 5.2 使用 MinIO Client (mc) 測試

#### 步驟 1: 設定本地別名

```bash
# 設定本地 MinIO 別名
mc alias set local http://localhost:9000 minioadmin minioadmin

# 確認連線成功
mc admin info local
```

#### 步驟 2: 建立 Bucket

```bash
# 建立新的 Bucket
mc mb local/data

# 確認 Bucket 已建立
mc ls local/
```

#### 步驟 3: 上傳檔案

```bash
# 上傳檔案到 Bucket
mc cp ~/Downloads/mydata local/data/

# 上傳多個檔案
mc cp ~/Documents/*.txt local/data/

# 上傳目錄
mc cp -r ~/Projects local/data/project/
```

#### 步驟 4: 列出 Bucket 內容

```bash
# 列出 Bucket 中的所有物件
mc ls local/data/

# 詳細資訊（包含物件大小）
mc ls --json local/data/

# 列出物件數量
mc ls --count local/data/
```

#### 步驟 5: 下載檔案

```bash
# 下載單一物件
mc cp local/data/mydata ~/Downloads/

# 下載多個物件
mc cp local/data/*.txt ~/Downloads/

# 下載整個目錄
mc cp -r local/data/project ~/Downloads/project/
```

#### 步驟 6: 刪除物件

```bash
# 刪除單一物件
mc rm local/data/mydata

# 刪除整個 Bucket
mc rm local/data --recursive
```

## 6. 驗證步驟

### 6.1 基本功能驗證

#### 驗證清單 1: 伺服器啟動狀態

```bash
# 檢查 MinIO 進程
ps aux | grep minio

# 或使用 mc 檢查
mc admin info local
```

**預期結果**:
- 顯示伺服器資訊
- 顯示根使用者與密碼
- 顯示版本資訊

#### 驗證清單 2: Console 可存取

```bash
# 檢查 9000 端口
netstat -tlnp | grep 9000

# 檢查 9001 端口（Console）
netstat -tlnp | grep 9001
```

**預期結果**:
- 端口 9000 和 9001 處於 LISTEN 狀態

### 6.2 物件儲存驗證

#### 驗證清單 3: 物件上傳與下載

```bash
# 1. 上傳測試檔案
echo "Hello, MinIO!" > test.txt
mc cp test.txt local/data/test.txt

# 2. 驗證上傳成功
mc stat local/data/test.txt

# 3. 下載並驗證內容
mc cp local/data/test.txt ~/Downloads/
cat ~/Downloads/test.txt

# 預期輸出: Hello, MinIO!
```

#### 驗證清單 4: Bucket 管理

```bash
# 建立多個 Buckets
mc mb local/bucket1
mc mb local/bucket2
mc mb local/bucket3

# 列出所有 Buckets
mc ls local/

# 刪除 Bucket
mc rm local/bucket1
mc rm local/bucket2
mc rm local/bucket3
```

#### 驗證清單 5: 物件分層

```bash
# 建立物件分層
mc ls local/data/ | head -20

# 統計物件數量
mc ls --count local/data/

# 檢查物件大小總和
mc stat local/data/
```

### 6.3 性能測試

#### 驗證清單 6: 批量上傳測試

```bash
# 建立測試目錄並填入大量小檔案
mkdir -p test-upload
for i in {1..100}; do
  echo "test data $i" > test-upload/file$i.txt
done

# 批量上傳
mc cp -r test-upload local/data/upload/

# 檢查上傳結果
mc ls local/data/upload/ | wc -l
```

#### 驗證清單 7: 下載速度測試

```bash
# 下載測試檔案並記錄時間
time mc cp local/data/largefile.txt ~/Downloads/

# 或使用 dd 測試（如果上傳了大檔案）
time mc cp local/data/largefile.txt -
```

### 6.4 安全驗證

#### 驗證清單 8: 驗證憑證變更

```bash
# 使用 mc 重新登入（驗證憑證）
mc admin info local

# 應該顯示當前認證資訊
```

#### 驗證清單 9: 檢查 Console 安全

```bash
# 確認 Console 端口正確配置
mc admin config local
```

## 7. 常見問題排解

### 問題 1: 無法連線到 MinIO

**症狀**: 瀏覽器無法連線到 `http://127.0.0.1:9000`

**解決方案**:
```bash
# 檢查 MinIO 是否正在運行
ps aux | grep minio

# 檢查端口是否被監聽
netstat -tlnp | grep 9000

# 如果 MinIO 沒有運行，重新啟動
minio server /data
```

### 問題 2: mc 連線失敗

**症狀**: `mc admin info` 返回連線錯誤

**解決方案**:
```bash
# 重新設定別名
mc alias rm local
mc alias set local http://localhost:9000 minioadmin minioadmin

# 檢查 mc 版本
mc --version

# 更新 mc
mc selfupdate
```

### 問題 3: Docker Container 無法啟動

**症狀**: Docker 容器進入退出狀態

**解決方案**:
```bash
# 查看容器日誌
docker logs <container_name>

# 確認有足夠的權限
sudo chown -R $(whoami):$(whoami) /data

# 確保端口未被占用
sudo lsof -i :9000
sudo lsof -i :9001
```

### 問題 4: 記憶體不足

**症狀**: MinIO 啟動失敗，提示記憶體錯誤

**解決方案**:
```bash
# 檢查系統記憶體
free -h

# 確保有至少 512MB 可用記憶體
# 如不足，調整 swap 或增加物理記憶體
```

### 問題 5: 權限問題

**症狀**: 無法寫入資料目錄

**解決方案**:
```bash
# 設定正確的權限
sudo chown -R minio:minio /data
sudo chmod -R 755 /data

# 或使用 Docker 時，確保卷掛載目錄權限正確
```

## 8. 注意事項

### 8.1 授權說明

MinIO 採用 **GNU AGPL v3.0** 授權：

- 社群版為來源碼分發
- 使用 AGPLv3 需公開修改後的程式碼
- 商業用途請考慮 MinIO AIStor Enterprise

### 8.2 生產環境建議

- **使用卷掛載**: 生產環境務必使用持久化卷掛載
- **後台運行**: 使用 `nohup` 或 systemd 管理
- **防火牆配置**: 只開放必要端口（9000, 9001）
- **憑證管理**: 生產環境務必修改預設密碼

### 8.3 版本更新

```bash
# 更新 MinIO
go install github.com/minio/minio@latest

# 更新 mc
mc selfupdate
```

### 8.4 備份建議

```bash
# 定期備份重要資料
mc mirror local/data /backup/location/

# 或使用 tar 備份
tar -czf minio-backup-$(date +%F).tar.gz /data
```

### 8.5 監控建議

```bash
# 使用 mc 監控
mc admin info local

# 查看系統資源
top
df -h
```

## 參考資源

- **MinIO 官方文件**: https://docs.min.io/
- **MinIO Console**: https://console.min.io/
- **MinIO Client 快速開始**: https://docs.min.io/community/minio-object-store/reference/minio-mc.html
- **MinIO 社群 Slack**: https://slack.min.io/
- **MinIO GitHub**: https://github.com/minio/minio

**文件結束**
