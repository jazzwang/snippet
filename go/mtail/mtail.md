# mtail 技術報告

**日期**: 2026-12-12

## 1. 簡介

mtail 是一個從應用程式日誌中提取監控指標的工具，可將這些指標導出到時序資料庫（如 Prometheus）進行告警和儀表板展示。它填補了監控的空白，成為不主動輸出自身狀態的應用程式與現有監控系統之間的黏合劑。

```
mtail - extract internal monitoring data from application logs for collection into a timeseries database
```

## 2. 安裝步驟

### 2.1 使用預編譯的二進位檔（推薦）

從 GitHub Releases 頁面下載最新穩定版的二進位檔：

```bash
# 前往 Releases 頁面
https://github.com/google/mtail/releases

# 下載適合作業系統的二進位檔
# Windows, macOS 和 Linux 均有支援
```

安裝步驟（以 Linux 為例）：

```bash
# 下載並解壓縮
wget https://github.com/google/mtail/releases/download/vX.Y.Z/mtail-X.Y.Z-linux-amd64.tar.gz
tar -xzf mtail-X.Y.Z-linux-amd64.tar.gz

# 移動到系統路徑
sudo mv mtail /usr/local/bin/

# 驗證安裝
mtail --version
```

### 2.2 從原始碼編譯（適合開發者）

#### 2.2.1 準備環境

```bash
# 安裝 Go（建議使用最新穩定版本）
# https://golang.org/dl/

# 確認 Go 安裝
go version
```

#### 2.2.2 快速安裝（不推薦用於生產環境）

```bash
# 直接使用 go install
go install github.com/google/mtail/cmd/mtail

# 驗證
mtail --help
```

> ⚠️ 注意：此方式不會取得版本資訊，不建議用於生產環境。

#### 2.2.3 正確安裝方式（推薦）

```bash
# 設定 GOPATH（如未設定）
export GOPATH=$HOME/go
export PATH=$GOPATH/bin:$PATH

# 克隆原始碼
git clone https://github.com/google/mtail
cd mtail

# 建置並測試
make test
make install

# 驗證
mtail --version
```

### 2.3 使用 Docker（無 Go 環境）

```bash
# 建置 Docker 映像
docker build -t mtail .

# 執行並檢查
docker run -it --rm mtail --help
```

## 3. 測試步驟

### 3.1 編譯時錯誤檢查

使用 `--compile_only` 旗標僅執行編譯器，檢查程式語法：

```bash
# 建立測試目錄
mkdir -p progs

# 建立簡單的 mtail 程式範例
cat > progs/linecount.mtail << 'EOF'
counter lines_total
/$/ {
  lines_total++
}
EOF

# 執行編譯檢查
mtail --compile_only --progs ./progs
```

### 3.2 單一模式測試（one_shot）

使用 `--one_shot` 旗標編譯並執行程式，讀取指定的日誌檔案：

```bash
# 建立測試日誌檔案
cat > testdata/sample.log << 'EOF'
2026-12-12 10:00:00 INFO Starting application
2026-12-12 10:00:01 INFO Processing request
2026-12-12 10:00:02 ERROR Failed to connect
2026-12-12 10:00:03 INFO Request completed
EOF

# 執行測試
mtail --one_shot --progs ./progs/linecount.mtail --logs testdata/sample.log

# 檢查輸出日誌
cat /tmp/mtail.INFO
```

### 3.3 完整功能測試

```bash
# 執行完整測試套件
make test

# 執行 race 偵測測試（較慢）
make testrace

# 執行冒煙測試
make smoke
```

### 3.4 使用黃金測試（Golden Tests）

```bash
# 建立黃金測試資料
cat > testdata/golden_test.log << 'EOF'
2026-12-12 10:00:00 INFO event1
2026-12-12 10:00:01 INFO event2
EOF

# 建立對應的黃金輸出
mkdir -p progs
cat > progs/test.mtail << 'EOF'
counter events by type
EOF

# 執行測試
mtail --compile_only --progs ./progs

# 使用 golden 測試驗證輸出
# mtail 會自動比較輸出與黃金結果
```

## 4. 驗證步驟

### 4.1 基本功能驗證

建立測試環境並驗證 mtail 能否正確提取指標：

```bash
# 建立測試目錄結構
mkdir -p {progs,logs}

# 建立測試日誌
cat > logs/messages.log << 'EOF'
2026-12-12 10:00:00 INFO User login: user1
2026-12-12 10:00:01 INFO User login: user2
2026-12-12 10:00:02 ERROR User login failed: user3
2026-12-12 10:00:03 INFO User logout: user1
EOF

# 建立 mtail 程式
cat > progs/login_counter.mtail << 'EOF'
# 計數使用者登入事件
counter logins_total
counter logins_failed

# 匹配成功登入
/ INFO User login: / {
  logins_total++
}

# 匹配失敗登入
/ ERROR User login failed: / {
  logins_failed++
}
EOF

# 執行測試（輸出到標準錯誤）
mtail --one_shot \
      --logtostderr \
      --progs progs/login_counter.mtail \
      --logs logs/messages.log

# 查看結果
cat /tmp/mtail.INFO
```

預期輸出應包含：
- `logins_total` 計數為 2
- `logins_failed` 計數為 1

### 4.2 維度（Dimension）驗證

測試 mtail 能否正確建立多維度指標：

```bash
cat > logs/requests.log << 'EOF'
2026-12-12 10:00:00 INFO Request GET /api/users status=200 duration=100ms
2026-12-12 10:00:01 INFO Request POST /api/users status=201 duration=200ms
2026-12-12 10:00:02 INFO Request GET /api/users status=200 duration=150ms
2026-12-12 10:00:03 INFO Request GET /api/users status=500 duration=50ms
EOF

cat > progs/requests.mtail << 'EOF'
# 記錄請求計數和延遲
counter requests_total by method, endpoint, status
gauge response_time_ms by method, endpoint, status

# 匹配請求行
/ Request / {
  # 提取 HTTP 方法
  const METHOD /GET|POST|PUT|DELETE/
  const ENDPOINT /\/[a-zA-Z0-9\/]+/
  const STATUS /\d{3}/
  
  # 使用 strptime 解析時間戳
  strptime($date, "Jan 02 15:04:05")
  
  requests_total[$METHOD][$ENDPOINT][$STATUS]++
  response_time_ms[$METHOD][$ENDPOINT][$STATUS] = 100  # 假設值
}
EOF

# 執行並驗證
mtail --one_shot --progs progs/requests.mtail --logs logs/requests.log
```

### 4.3 時間戳解析驗證

驗證 `strptime` 函數能否正確解析時間戳：

```bash
cat > logs/timestamp.log << 'EOF'
2026-12-12 10:00:00 INFO Event occurred
EOF

cat > progs/timestamp.mtail << 'EOF'
counter events
gauge event_time by event_type

# 解析時間戳（Go 時間格式）
/(\w+\s+\d+\s+\d+:\d+:\d+)/ {
  strptime($1, "Jan 02 15:04:05")
  events++
}
EOF

# 執行並檢查時間戳是否正確記錄
mtail --one_shot --progs progs/timestamp.mtail --logs logs/timestamp.log
cat /tmp/mtail.INFO
```

### 4.4 Prometheus 輸出驗證

驗證 mtail 能否正確輸出 Prometheus 格式：

```bash
# 執行 mtail 並啟動 HTTP 伺服器
mtail --progs progs/login_counter.mtail \
      --logs logs/messages.log \
      --one_shot \
      --web.listen_addr=:3903 \
      --web.export_format=prometheus

# 使用 curl 查詢指標
curl http://localhost:3903/metrics

# 預期輸出格式：
# # HELP logins_total Total number of logins
# # TYPE logins_total counter
# logins_total 2
```

### 4.5 整合測試

測試與 Prometheus 的完整整合：

```yaml
# prometheus.yml 配置
scrape_configs:
  - job_name: 'mtail'
    static_configs:
      - targets: ['localhost:3903']
    metrics_path: '/metrics'
```

```bash
# 啟動 mtail
mtail --progs progs/*.mtail --logs /var/log/*.log --web.listen_addr=:3903

# 啟動 Prometheus
prometheus --config.file=prometheus.yml &

# 查看 Prometheus 儀表板
# http://localhost:9090
```

## 5. 常見錯誤與解決方案

### 5.1 編譯錯誤

```
Error: unknown identifier 'lines_total'
```

**原因**: 變量未宣告

**解決方案**:
```bash
# 先宣告變量
counter lines_total

/$/ {
  lines_total++
}
```

### 5.2 正則表達式錯誤

```
Error: regex parse error: /.../
```

**原因**: RE2 風格的正則表達式不支援部分特性

**解決方案**:
```bash
# 避免使用後退匹配
# 避免使用 (?P<name>...) 命名群組（使用 ?P<name> 語法）
```

### 5.3 記憶體洩漏

```
Warning: memory usage increasing
```

**原因**: 未使用 `del` 清理隱藏變量

**解決方案**:
```bash
# 使用 hidden 變量並主動清理
hidden counter session_start by session

/end/ {
  del session_start[$session] after 24h
}
```

## 6. 參考資源

- [mtail 官方文件](https://github.com/google/mtail)
- [程式設計指南](docs/Programming-Guide.md)
- [語言參考](docs/Language.md)
- [測試指南](docs/Testing.md)
- [建置指南](docs/Building.md)
- [故障排除](docs/Troubleshooting.md)

## 7. 範例程式

```bash
# 查看官方範例
ls examples/

# 範例包括：
# - apache_combined.mtail: Apache 日誌解析
# - dhcpd.mtail: DHCP 伺服器日誌
# - linecount.mtail: 簡單計數
# - mysql_slowqueries.mtail: MySQL 慢查詢
```

## 8. 聯絡與回報問題

- GitHub Discussions: https://github.com/google/mtail/discussions
- 使用者郵件清單: https://groups.google.com/g/mtail-users
- 問題回報: https://github.com/google/mtail/issues/new
