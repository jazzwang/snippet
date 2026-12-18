# Pi Web UI 技術報告

**報告日期：** 2026-12-16  
**套件版本：** @watercol/pi-web-ui v0.5.5  
**授權條款：** MIT

## 1. 套件概述

Pi Web UI 是一款基於 Web 的終端使用者介面，可透過瀏覽器連線至正在運行的 Pi coding agent 會話。提供 **淺色** 和 **深色** 主題切換功能，使用者偏好會自動儲存並預設為系統主題設定。

### 主要功能

- 瀏覽器端 Pi 代理連線介面
- 淺色/深色主題切換
- 使用者偏好持久化儲存
- 支援自訂主機、端口、工作目錄等參數

## 2. 前置條件

在開始安裝之前，請確保系統已安裝以下軟體：

### 2.1 Node.js

- **版本要求：** >= 20
- **驗證命令：**
  ```bash
  node -v
  npm -v
  ```

### 2.2 Pi Coding Agent

Pi coding agent 需單獨安裝：

```bash
npm install -g @earendil-works/pi-coding-agent
```

**驗證安裝：**
```bash
pi --version
```

## 3. 安裝步驟

### 方法一：透過 Pi 安裝（推薦）

```bash
pi install npm:@watercol/pi-web-ui
```

**優點：**
- 自動處理相依關係
- 自動連結命令至 Pi 的 bin 目錄
- 與 Pi 版本相容性更好

**驗證命令：**
```bash
which pi-web-ui
pi-web-ui --version
```

### 方法二：透過 NPM 直接安裝

```bash
npm install -g @watercol/pi-web-ui
```

**注意事項：**
- 需手動確認命令可執行
- 若終端提示命令不存在，請重新開啟終端或將 `~/.pi/agent/bin` 加入 PATH

## 4. 測試步驟

### 4.1 基本啟動測試

```bash
# 進入套件目錄
cd ~/.pi/packages/@watercol/pi-web-ui

# 安裝相依套件
npm install

# 建置
npm run build

# 啟動
node dist/server/index.js
```

### 4.2 瀏覽器連線測試

啟動後，在瀏覽器開啟 **http://127.0.0.1:3210**

**預期結果：**
- 顯示 Pi Web UI 介面
- 可正常切換淺色/深色主題
- 狀態列顯示系統資訊

### 4.3 主題切換測試

1. 點擊狀態列右側的切換按鈕
2. 觀察介面主題變化
3. 重新啟動 `pi-web-ui`，確認主題設定已持久化

## 5. 驗證步驟

### 5.1 命令參數驗證

```bash
# 顯示所有可用選項
pi-web-ui --help
```

**預期輸出應包含：**
```
Options:
  --host <host>       綁定主機，預設 127.0.0.1
  --port <port>       綁定端口，預設 3210
  --cwd <dir>         Pi --mode rpc 工作目錄，預設 .
  --pi-bin <path>     Pi 執行檔路徑，預設 PATH 搜尋
  --provider <name>   傳遞給 Pi 的提供者名稱
  --model <id>        傳遞給 Pi 的模型 ID
```

### 5.2 自訂端口測試

```bash
# 使用自訂端口並允許 LAN 連線
pi-web-ui --host 0.0.0.0 --port 8080
```

**驗證：**
1. 開啟 http://localhost:8080
2. 確認介面正常顯示
3. 測試其他裝置可連線（若在同一 LAN）

### 5.3 自訂 Pi 執行檔測試

```bash
# 指定自訂 Pi 執行檔
pi-web-ui --pi-bin /usr/local/bin/pi-dev
```

**驗證：**
1. 確認可正常連線
2. 檢查 Pi 版本資訊

### 5.4 模型與工作目錄測試

```bash
# 指定模型和工作目錄
pi-web-ui --provider openai --model gpt-4o --cwd ~/my-project
```

**驗證：**
1. 確認 Pi 使用指定模型
2. 確認工作目錄為指定路徑

## 6. 開發與測試

### 6.1 開發模式

```bash
cd pi-web-ui
npm install

# 建置並執行
npm run build
node dist/server/index.js

# 開發模式（需獨立 Vite 設定）
npm run dev

# 類型檢查（不產生輸出）
npm run typecheck

# 執行測試
npm test
```

### 6.2 測試套件執行

```bash
# 執行所有測試
npm test

# 或查看完整測試報告
npm test -- --verbose
```

## 7. 常見問題排除

### 7.1 命令未找到錯誤

**症狀：** `command not found: pi-web-ui`

**解決方法：**
```bash
# 確認命令位置
which pi-web-ui

# 若未找到，手動加入 PATH
export PATH="$HOME/.pi/agent/bin:$PATH"

# 重新載入終端或執行
source ~/.bashrc  # 或 ~/.zshrc
```

### 7.2 端口已被占用

**症狀：** `Error: listen EADDRINUSE`

**解決方法：**
```bash
# 使用其他端口
pi-web-ui --port 3211

# 或終止占用端口的進程
lsof -i :3210
kill <PID>
```

### 7.3 連線失敗

**症狀：** 瀏覽器顯示空白或連線錯誤

**解決方法：**
1. 確認 Pi Web UI 正在運行
2. 檢查防火牆設定
3. 確認 Node.js 版本 >= 20
4. 查看錯誤日誌：
   ```bash
   node dist/server/index.js 2>&1
   ```

## 8. 安全注意事項

⚠️ **安全提示：** Pi packages 可執行程式碼並影響代理行為。安裝第三方套件前，請先審查來源程式碼。

**建議：**
- 僅從可信來源安裝套件
- 定期更新套件以修補安全漏洞
- 在開發環境測試新套件

## 9. 參考資源

- **官方 GitHub：** https://github.com/Watercol/pi-web-ui
- **npm 頁面：** https://www.npmjs.com/package/@watercol/pi-web-ui
- **完整變更日誌：** https://github.com/Watercol/pi-web-ui/blob/main/CHANGELOG.md
- **Pi Coding Agent：** https://github.com/earendil-works/pi-coding-agent

## 10. 相關套件

| 套件名稱 | 用途 |
|---------|------|
| @watercol/pi-web-ui | Pi Web 使用者介面 |
| @earendil-works/pi-coding-agent | Pi 核心代理程式 |

*報告完*
