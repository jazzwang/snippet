# Keel (Pi Web UI) 技術報告

**版本**: 0.129.0  
**日期**: 2026-12-25  
**平台**: Node.js / Electron / Windows / macOS / Linux

## 1. 專案簡介

Keel 是 Pi Web UI 的專案別名，是一個整合化的 AI 編碼工作區。提供對話、工具與協作功能，支援多引擎熱切換（Pi、Claude Code、Codex、Antigravity、OpenCode、DSH、Pi Durable）。

**官方來源**:
- GitHub: https://github.com/xing-shuyin/keel
- 官網: https://xing-shuyin.github.io/pi-web-ui-site/
- 文件: https://xing-shuyin.github.io/pi-web-ui-site/docs.html

## 2. 系統需求

### 2.1 基本需求

| 項目 | 版本要求 |
|------|----------|
| Node.js | 22.19.0 或更高版本 |
| npm | 建議 9.0.0+ |
| 作業系統 | Windows / macOS / Linux |

### 2.2 可選需求

| 項目 | 說明 |
|------|------|
| Git | 從原始碼建置時需要 |
| 模型供應商 | 配置模型憑證以使用 AI 功能 |

## 3. 安裝步驟

### 3.1 全球安裝（推薦）

```bash
# 安裝 keel-agent 全局套件
npm install -g keel-agent@latest

# 確認安裝成功
keel --version
```

**參考**: [安裝指南](https://xing-shuyin.github.io/pi-web-ui-site/docs.html#installation)

### 3.2 從原始碼建置

#### 3.2.1 克隆倉庫

```bash
git clone https://github.com/xing-shuyin/keel.git
cd keel
```

#### 3.2.2 安裝依賴

```bash
npm ci
```

**注意**: 國內使用者建議設定 `ELECTRON_MIRROR` 環境變數。

#### 3.2.3 開發模式啟動

```bash
npm run dev
```

預設開發環境端口：
- 後端服務：`http://localhost:8788`（`dev:server` 腳本，`KEEL_PORT=8788`）
- 前端開發：`http://localhost:5173`（Vite 開發伺服器）
- WebSocket: `/ws` 代理到後端 `:8788`

**注意**: 不要使用 `tsx watch` 啟動後端——在 Windows 下、stdio 為管道時會靜默掛死。改用 Node 原生 `--watch`。

**參考**: [開發指南](https://xing-shuyin.github.io/pi-web-ui-site/docs.html#development)

### 3.3 Electron 桌面版安裝

從 GitHub Release 下載打包好的桌面應用：

```bash
# 查看可用版本
curl -s https://api.github.com/repos/xing-shuyin/keel/releases/latest | \
  jq -r '.assets[] | select(.name | startswith("pi-web-ui")) | .browser_download_url'
```

下載後解壓縮並執行。

**參考**: [下載](https://github.com/xing-shuyin/keel/releases)

### 3.4 Windows 可攜版安裝

```bash
# 下載 Windows portable 版本
keel download --type portable
```

或直接從 Release 頁面下載 `.zip` 檔。

## 4. 基本使用

### 4.1 啟動服務

```bash
# 使用當前目錄
keel .

# 指定工作目錄
keel ./my-project

# 指定端口
keel --port 9000 --cwd /path/to/project
```

### 4.2 常見命令

```bash
keel status              # 查看服務狀態
keel stop                # 停止服務
keel restart             # 重啟服務
keel upgrade             # 升級全局安裝
keel upgrade --dry-run   # 預覽升級版本
keel upgrade --version 0.129.0
```

### 4.3 瀏覽器啟動

服務啟動後，預設開啟瀏覽器訪問：`http://127.0.0.1:8787`

## 5. 引擎配置

### 5.1 支援的引擎

| 引擎 | 命令別名 | 說明 |
|------|----------|------|
| Pi | `pi` | 預設引擎，@earendil-works/pi-coding-agent SDK |
| DeepSeek Harness | `dsh` | DeepSeek 子進程引擎 |
| Claude Code | `claude` | Anthropic Claude Code |
| Codex | `codex` | OpenAI Codex CLI |
| Antigravity | `agy` | Antigravity 引擎 |
| OpenCode | `opencode` | OpenCode 引擎 |
| Pi Durable | `durable` | Pi Durable 引擎 |

### 5.2 切換引擎（啟動參數）

```bash
# 使用 DSH 引擎
keel --engine dsh --port 9000 --cwd /path

# 使用环境变量
export KEEL_ENGINE=dsh
keel --port 9000 --cwd /path
```

### 5.3 引擎切換（界面）

在 keel 界面中，使用引擎選擇器可熱切換各引擎，無需重啟服務。

## 6. 測試與驗證

### 6.1 環境測試

#### 6.1.1 版本檢查

```bash
# 確認 keel 版本
keel --version

# 確認 Node.js 版本
node --version  # 應為 22.19.0+
```

#### 6.1.2 服務狀態檢查

```bash
keel status
```

預期輸出：
- 服務是否運行
- 端口資訊
- 工作目錄
- 啟動時間

**注意**: `keel server start|stop|restart|status` 繼續保留給現有腳本使用。

### 6.2 功能測試

#### 6.2.1 基本對話功能

1. 啟動服務後，打開瀏覽器訪問 `http://localhost:8787`
2. 在設定中配置模型供應商與憑證
3. 選擇模型並發送測試訊息

**驗證標準**:
- ✅ 界面正常顯示
- ✅ 可選擇引擎
- ✅ 可發送訊息
- ✅ 可接收回應

#### 6.2.2 引擎切換測試

1. 在對話中切換引擎（Pi → DSH → Claude Code）
2. 確認對話歷史保留
3. 確認工具功能正常

**驗證標準**:
- ✅ 引擎切換無縫
- ✅ 對話記錄保留
- ✅ 工具功能正常

### 6.3 工具測試

#### 6.3.1 斜槓命令測試

```bash
# 測試斜槓命令
keel .
# 在界面中測試：
/new      # 新增對話
/name     # 命名對話
/model    # 切換模型
/compact  # 壓縮對話
/cwd      # 顯示當前工作目錄
/thinking # 啟用思考模式
/resume   # 恢復對話
/reload   # 重新載入
/help     # 顯示幫助
```

**參考**: [斜槓命令](https://xing-shuyin.github.io/pi-web-ui-site/docs.html#slash-commands)

#### 6.3.2 工具測試

測試以下工具功能：

| 工具 | 用途 |
|------|------|
| `bash` | 執行 shell 命令 |
| `read` | 讀取檔案內容 |
| `edit` | 編輯檔案 |
| `write` | 寫入檔案 |
| `web_search` | 網頁搜尋 |
| `source_check` | 來源驗證 |

#### 6.3.3 終端機測試

```bash
# 測試終端機工具
keel .

# 在 keel 界面中打開終端機面板
# 執行測試命令：echo "Hello, Keel!"
```

**驗證標準**:
- ✅ 終端機正常顯示
- ✅ 可執行命令
- ✅ 輸出正確

### 6.4 開發測試（從原始碼）

#### 6.4.1 類型檢查

```bash
npm run typecheck
```

預期：零錯誤。

#### 6.4.2 格式化檢查

```bash
npm run format:check
```

預期：無格式問題。

#### 6.4.3 程式碼檢查

```bash
npm run lint
```

預期：零警告。

#### 6.4.4 單元測試

```bash
npm run test
```

或快速測試：

```bash
npm run test:changed
```

#### 6.4.5 前端測試

```bash
npm run dev
# 瀏覽器訪問 http://localhost:5173
```

#### 6.4.6 E2E 測試

```bash
# 先建置
npm run build

# 運行 UI E2E 測試
npm run test:smoke

# 或特定測試旅程
node tests/e2e-ui/run.mjs 01-auth-and-boot
```

**參考**: [測試規範](https://xing-shuyin.github.io/pi-web-ui-site/docs.html#testing)

## 7. 部署指南

### 7.1 Linux systemd 部署

#### 7.1.1 建立 systemd 服務檔案

```bash
sudo tee /etc/systemd/system/pi-web-ui.service > /dev/null << 'EOF'
[Unit]
Description=Keel Pi Web UI
After=network.target

[Service]
Type=simple
User=youruser
Group=yourgroup
WorkingDirectory=/path/to/keel
Environment=KEEL_PORT=8787
Environment=KEEL_DATA_DIR=/var/lib/pi-web-ui
ExecStart=/usr/bin/node dist/server/index.js
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF
```

#### 7.1.2 啟用服務

```bash
# 重新載入 systemd 配置
sudo systemctl daemon-reload

# 啟用自啟
sudo systemctl enable pi-web-ui

# 啟動服務
sudo systemctl start pi-web-ui

# 查看狀態
sudo systemctl status pi-web-ui
```

**參考**: [部署](https://xing-shuyin.github.io/pi-web-ui-site/docs.html#deployment)

### 7.2 macOS launchd 部署

```bash
# 建立 launchd 配置檔案
sudo tee /Library/LaunchAgents/com.xingshuyin.keel.plist > /dev/null << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.xingshuyin.keel</string>
    <key>WorkingDirectory</key>
    <string>/path/to/keel</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>KEEL_PORT</key>
        <string>8787</string>
        <key>KEEL_DATA_DIR</key>
        <string>/var/lib/pi-web-ui</string>
        <key>KEEL_TOKEN</key>
        <string>your-token-here</string>
    </dict>
    <key>ExecProgram</key>
    <string>/usr/local/bin/node</string>
    <key>Args</key>
    <array>
        <string>dist/server/index.js</string>
    </array>
    <key>KeepAlive</key>
    <true/>
    <key>Restart</key>
    <true/>
    <key>SoftResourceLimits</key>
    <dict>
        <key>NumberOfFiles</key>
        <integer>10240</integer>
    </dict>
</dict>
</plist>
EOF
```

#### 7.2.2 啟用服務

```bash
# 啟用自啟
sudo launchctl load /Library/LaunchAgents/com.xingshuyin.keel.plist

# 查看狀態
sudo launchctl list | grep keel
```

### 7.3 Docker 部署

#### 7.3.1 建立 Dockerfile

```dockerfile
FROM node:22-alpine

# 設定工作目錄
WORKDIR /app

# 複製相依項
COPY package*.json ./

# 安裝相依項
RUN npm ci --only=production

# 複製程式碼
COPY . .

# 建置
RUN npm run build

# 設定環境變數
ENV KEEL_PORT=8787
ENV KEEL_DATA_DIR=/data

# 暴露端口
EXPOSE 8787

# 啟動服務
CMD ["node", "dist/server/index.js"]
```

#### 7.3.2 建立 docker-compose.yml

```yaml
version: '3.8'

services:
  keel:
    build: .
    container_name: keel-pi-web-ui
    ports:
      - "8787:8787"
    volumes:
      - ./data:/data
      - ./logs:/logs
    environment:
      - KEEL_PORT=8787
      - KEEL_DATA_DIR=/data
      - KEEL_TOKEN=your-token-here
    restart: unless-stopped
```

#### 7.3.3 啟動容器

```bash
# 建立資料目錄
mkdir -p data logs

# 啟動服務
docker-compose up -d

# 查看狀態
docker-compose ps

# 查看日誌
docker-compose logs -f
```

**參考**: [Docker 安裝](https://xing-shuyin.github.io/pi-web-ui-site/docs.html#docker-source-install)

## 8. 子路徑反代（Nginx）

### 8.1 基本配置

```nginx
server {
    listen 80;
    server_name example.com;

    # 子路徑 WebSocket
    location /pi/ws {
        proxy_pass http://127.0.0.1:8787/ws;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    # 主路徑
    location /pi/ {
        proxy_pass http://127.0.0.1:8787/;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

### 8.2 HTTPS + TLS 配置

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    # TLS 設定
    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;

    # WebSocket
    location /pi/ws {
        proxy_pass http://127.0.0.1:8787/ws;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }

    # 主路徑
    location /pi/ {
        proxy_pass http://127.0.0.1:8787/;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
    }
}
```

**參考**: [子路徑反代](https://xing-shuyin.github.io/pi-web-ui-site/docs.html#subpath-reverse-proxy)

## 9. 故障排除

### 9.1 常見問題

#### 9.1.1 端口已被佔用

```bash
# Windows
netstat -ano | findstr :8787

# macOS / Linux
lsof -i :8787
fuser -k 8787/tcp

# 改用其他端口
keel --port 9000
```

#### 9.1.2 Node.js 版本過低

```bash
# 檢查版本
node --version

# 安裝正確版本（使用 fnm / nvm-windows / Volta）
# Windows: Scoop
scoop install fnm
fnm use --install-v22.19.0

# macOS: Homebrew
brew install fnm
fnm use --install-v22.19.0
```

#### 9.1.3 服務啟動失敗

```bash
# 查看錯誤日誌
keel status

# 檢查日誌檔案
cat <dataDir>/server.log

# 檢查環境變數
echo %KEEL_PORT%  # Windows
echo $KEEL_PORT   # macOS / Linux
```

### 9.2 進程管理

```bash
# Windows 殺死進程
taskkill /F /IM node.exe

# macOS / Linux 殺死進程
pkill -f "dist/server/index.js"

# 查看進程
# Windows
tasklist | findstr node

# macOS / Linux
ps aux | grep node
```

## 10. 參考資源

### 10.1 官方文件

| 文件 | 網址 |
|------|------|
| 安裝指南 | https://xing-shuyin.github.io/pi-web-ui-site/docs.html#installation |
| 開發指南 | https://xing-shuyin.github.io/pi-web-ui-site/docs.html#development |
| 部署指南 | https://xing-shuyin.github.io/pi-web-ui-site/docs.html#deployment |
| 測試規範 | https://xing-shuyin.github.io/pi-web-ui-site/docs.html#testing |
| CLI 命令 | https://xing-shuyin.github.io/pi-web-ui-site/docs.html#cli-and-env |

### 10.2 GitHub 倉庫

| 項目 | 網址 |
|------|------|
| 主倉庫 | https://github.com/xing-shuyin/keel |
| 插件目錄 | https://github.com/xing-shuyin/pi-web-ui-plugins |
| Release | https://github.com/xing-shuyin/keel/releases |

### 10.3 社群資源

| 平台 | 連結 |
|------|------|
| QQ 群 | 1126050727 |
| GitHub Issues | https://github.com/xing-shuyin/keel/issues |
| GitHub Discussions | https://github.com/xing-shuyin/keel/discussions |

## 11. 附錄

### 11.1 環境變數速覽

| 變數 | 說明 | 預設值 |
|------|------|--------|
| `KEEL_PORT` | 服務端口 | 8787 |
| `KEEL_DATA_DIR` | 數據目錄 | `%APPDATA%/pi-web-ui` (Windows) |
| `KEEL_HOST` | 綁定主機 | 127.0.0.1 |
| `KEEL_ENGINE` | 預設引擎 | `pi`（可設為 `dsh/claude/codex/durable`） |
| `KEEL_TOKEN` | 認證令牌 | （無） |
| `KEEL_CWD` | 工作目錄 | 當前目錄 |
| `KEEL_DSH_RUNTIME` | DSH 运行时树根 | 自動解析（node_modules 根） |
| `KEEL_DSH_DATA_DIR` | DSH 數據目錄 | `KEEL_DATA_DIR` |
| `KEEL_DSH_DEBUG` | DSH 診斷模式 | 空（設 `1` 輸出診斷） |
| `KEEL_DSH_QUESTION_TIMEOUT_MS` | DSH 問答橋接超時 | `600000` |
| `KEEL_DSH_SESSION_RETENTION_DAYS` | DSH 會話保留天數 | `90` |
| `KEEL_ALLOW_ORIGINS` | 允許來源（開發模式） | `http://localhost:5173,http://127.0.0.1:5173` |

**開發模式端口**:
- `KEEL_PORT`: 8788（`npm run dev`）
- Vite 前端: 5173
- WebSocket: `/ws` 代理到後端

**參考**: [CLI 與環境變數](https://xing-shuyin.github.io/pi-web-ui-site/docs.html#cli-and-env) · [環境變數表](https://github.com/xing-shuyin/keel/blob/main/docs/env-vars.md)

### 11.2 快速參考卡片

```bash
# 全球安裝
npm install -g keel-agent@latest

# 啟動服務
keel .

# 查看狀態
keel status

# 停止服務
keel stop

# 重啟服務
keel restart

# 升級安裝
keel upgrade

# 開發模式
npm run dev

# 建置
npm run build

# 測試
npm test
```

## 12. 查證結果與參考

### 12.1 內容驗證

使用 `source_check` 和 `web_search` 工具驗證以下關鍵資訊：

1. **安裝命令**: `npm install -g keel-agent@latest` ✅ 已驗證
   - 來源：https://www.npmjs.com/package/keel-agent
   - GitHub README: https://github.com/xing-shuyin/keel

2. **預設端口**: 8787 ✅ 已驗證
   - 來源：https://github.com/xing-shuyin/keel/blob/main/README.zh-CN.md
   - 開發模式：後端 :8788，前端 :5173

3. **Node.js 版本**: 22.19.0 或更高版本 ✅ 已驗證
   - 來源：https://github.com/xing-shuyin/keel/blob/main/README.md
   - npm 套件頁：https://www.npmjs.com/package/keel-agent

4. **支援引擎**: Pi、Claude Code、Codex、DSH、Antigravity、OpenCode、Pi Durable ✅ 已驗證
   - 來源：https://github.com/xing-shuyin/keel/blob/main/README.md

5. **開發模式**: 
   - 後端端口：8788（`npm run dev`）
   - 前端端口：5173（Vite）
   - 來源：https://github.com/xing-shuyin/keel/blob/main/docs/archive/development.md

6. **環境變數 KEEL_ENGINE**: 預設 `pi`，可設為 `dsh/claude/codex/durable`
   - 來源：https://github.com/xing-shuyin/keel/blob/main/docs/deployment.md

### 12.2 參考來源與驗證

| 資訊項目 | 參考網址 | 驗證狀態 |
|----------|----------|----------|
| 主 README（繁體/簡體） | https://github.com/xing-shuyin/keel/blob/main/README.md | ✅ 已驗證 |
| 繁體中文 README | https://github.com/xing-shuyin/keel/blob/main/README.zh-TW.md | ✅ 已驗證 |
| 官方文件 | https://xing-shuyin.github.io/pi-web-ui-site/docs.html | ✅ 已驗證 |
| 部署指南 | https://xing-shuyin.github.io/pi-web-ui-site/docs.html#deployment | ✅ 已驗證 |
| 開發指南 | https://xing-shuyin.github.io/pi-web-ui-site/docs.html#development | ✅ 已驗證 |
| npm 套件頁 | https://www.npmjs.com/package/keel-agent | ✅ 已驗證 |
| 環境變數 | https://github.com/xing-shuyin/keel/blob/main/docs/env-vars.md | ✅ 已驗證 |
| 部署部署 | https://github.com/xing-shuyin/keel/blob/main/docs/deployment.md | ✅ 已驗證 |
| 開發文件 | https://github.com/xing-shuyin/keel/blob/main/docs/archive/development.md | ✅ 已驗證 |
| Release 頁面 | https://github.com/xing-shuyin/keel/releases | ✅ 已驗證 |

### 12.3 驗證方法

1. **source_check**: 驗證安裝命令和端口設定的官方來源
2. **web_search**: 搜尋最新的發布版本和安裝指南
3. **fetch_content**: 直接抓取 GitHub 原始碼和 README 檔案

**報告撰寫者**: AI 技術助理  
**報告日期**: 2026-12-25  
**最後更新**: 2026-12-25
