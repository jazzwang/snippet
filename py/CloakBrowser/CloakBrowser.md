# CloakBrowser 技術報告

**報告日期**: 2026-12-26  
**版本**: v0.8.1 (Chromium 159.0.8154.58.4)  
**授權條款**: MIT (Wrapper), BINARY-LICENSE (Binary)

## 執行摘要

CloakBrowser 是一個基於 Chromium 159 的 stealth 瀏覽器解決方案，採用 **108 個 C++ 源碼層級修補** 來隱藏自動化訊號。與傳統使用 JavaScript 注入或旗標修補的工具不同，CloakBrowser 直接修補 Chromium 底層 C++ 程式碼，將修補內容編譯進二進制檔案中，使得反機器人系統將其識別為正常瀏覽器。

**主要優勢**:
- **reCAPTCHA v3 得分**: 0.9 (人類級別) vs 傳統 0.1-0.3
- **Cloudflare Turnstile**: 通過非互動式和 Managed 模式
- **FingerprintJS**: 通過機器人檢測
- **BrowserScan**: 顯示為正常瀏覽器 (4/4 檢查通過)
- **跨平台支援**: Linux x64/ARM64, macOS (Intel/Apple Silicon), Windows x64

## 1. 安裝步驟

### 1.1 Python 安裝

```bash
pip install cloakbrowser
```

**可選依賴 (GeoIP 功能)**:
```bash
pip install 'cloakbrowser[geoip]'
```

### 1.2 JavaScript/Node.js 安裝

**Node.js 版本要求**: 22.12+

```bash
# 使用 Playwright (推薦)
npm install cloakbrowser playwright-core

# 使用 Puppeteer
npm install cloakbrowser puppeteer-core
```

### 1.3 .NET/C# 安裝

```bash
dotnet add package CloakBrowser
```

### 1.4 Docker 安裝

```bash
# 使用官方映像
docker pull cloakhq/cloakbrowser

# 自定義映像
docker build -t cloakbrowser ./Dockerfile
```

### 1.5 取得授權金鑰

首次運行需要授權金鑰：

**方法 1: 交互式獲取 (終端機)**
```bash
python -m cloakbrowser login
# 或
npx cloakbrowser login
```
這會打開瀏覽器並引導您註冊免費金鑰。

**方法 2: 直接取得**
```bash
# 訪問免費金鑰頁面
https://cloakbrowser.dev/free
```

**方法 3: 設定環境變數**
```bash
export CLOAKBROWSER_LICENSE_KEY=cb_xxxxxxxx
```

### 1.6 二進制自動下載

首次運行時，CloakBrowser 會自動下載對應平台的 Chromium 二進制檔案（約 200MB）：

```bash
# Python
from cloakbrowser import launch
browser = launch()  # 自動下載二進制
```

**二進制驗證**: 下載的二進制檔案會通過 Ed25519 簽名驗證，確保檔案未被篡改。

## 2. 測試步驟

### 2.1 基本功能測試

```bash
# Docker 快速測試
docker run --rm -it cloakhq/cloakbrowser cloaktest
```

### 2.2 Python 測試

```python
from cloakbrowser import launch

# 基本測試
browser = launch()
page = browser.new_page()
page.goto("https://example.com")
print(page.title())
browser.close()
```

### 2.3 JavaScript 測試

```javascript
import { launch } from 'cloakbrowser';

const browser = await launch();
const page = await browser.newPage();
await page.goto('https://example.com');
console.log(await page.title());
await browser.close();
```

### 2.4 診斷資訊

```bash
# 檢查安裝狀態
python -m cloakbrowser info

# 快速檢查（跳過啟動測試）
python -m cloakbrowser info --quick

# JSON 格式輸出
python -m cloakbrowser info --json

# 指定代理檢查時間區域
python -m cloakbrowser info --proxy http://proxy:8080
```

## 3. 驗證步驟

### 3.1 基本 Stealth 測試

```python
from cloakbrowser import launch

browser = launch()
page = browser.new_page()

# 檢查 navigator.webdriver
print(page.evaluate("navigator.webdriver"))  # 應為 false

# 檢查 Chrome 物件
print(page.evaluate("window.chrome !== undefined"))  # 應為 true

# 檢查 UA 串
print(page.evaluate("navigator.userAgent"))  # 應為 Chrome/159.x.x.x
```

### 3.2 reCAPTCHA v3 測試

```python
from cloakbrowser import launch
import time

browser = launch(humanize=True)
page = browser.new_page()

# 訪問包含 reCAPTCHA 的頁面
page.goto("https://example-site.com")

# 等待頁面載入（使用短間隔避免被檢測）
for _ in range(10):
    page.context.cookies()  # 保持 Playwright 處理
    time.sleep(0.1)

# 檢查 reCAPTCHA 分數
score = page.evaluate("grecaptcha.getResponse()?.score")
print(f"reCAPTCHA v3 score: {score}")  # 應接近 0.9
```

### 3.3 FingerprintJS 測試

```python
from cloakbrowser import launch

browser = launch()
page = browser.new_page()
page.goto("https://demo.fingerprint.com")

# 檢查 FingerprintJS 結果
result = page.evaluate("""
    const fp = window.Fingerprint2.get();
    console.log('Fingerprint:', fp);
    console.log('Is bot:', fp.includes('bot') || fp.includes('crawler'));
""")
```

### 3.4 BrowserScan 測試

訪問 https://browserscan.net 並檢查結果：
- **Stock Playwright**: DETECTED
- **CloakBrowser**: NORMAL (4/4)

### 3.5 deviceandbrowserinfo.com 測試

```python
from cloakbrowser import launch

browser = launch(humanize=True)
page = browser.new_page()
page.goto("https://deviceandbrowserinfo.com")

# 等待頁面行為檢測完成
import time
for _ in range(15):
    page.context.cookies()
    time.sleep(0.5)

# 檢查結果
is_human = page.evaluate("document.body.classList.contains('human')")
print(f"You are human: {is_human}")  # 應為 true
```

## 4. 進階配置

### 4.1 代理設定

```python
# HTTP 代理
browser = launch(
    proxy="http://user:pass@residential-proxy:8080",
    geoip=True  # 匹配代理 IP 的時間區域和語言
)

# SOCKS5 代理
browser = launch(
    proxy="socks5://user:pass@proxy-host:1080",
    geoip=True
)

# 代理字典配置
browser = launch(
    proxy={
        "server": "http://proxy-host:8080",
        "bypass": ".google.com,example.com",
        "username": "user",
        "password": "pass"
    },
    geoip=True
)
```

### 4.2 Humanize 行為模擬

```python
from cloakbrowser import launch

# 基本 humanize
browser = launch(humanize=True)
page = browser.new_page()

# 逐字符輸入
page.locator("#email").type("user@example.com")

# 貝塞爾曲線點擊
page.locator("button[type=submit]").click()

# 真實滾動
page.locator("body").scroll_into_view()

# 仔細模式 (slower, more deliberate)
browser = launch(
    humanize=True,
    human_preset="careful"
)

# 自定義 humanize 配置
browser = launch(
    humanize=True,
    human_config={
        "mistype_chance": 0.05,        # 5% 錯字率
        "typing_delay": 200,           # 鍵入延遲 (毫秒)
        "idle_between_actions": True,  # 動作間空檔
        "idle_between_duration": [0.3, 0.8],  # 空檔時間範圍 (秒)
    }
)
```

### 4.3 持續配置文件 (Persistent Context)

```python
from cloakbrowser import launch_persistent_context

# 首次運行 - 創建配置文件
ctx = launch_persistent_context("./my-profile", headless=False)
page = ctx.new_page()
page.goto("https://example.com")
# 執行登入等操作
ctx.close()  # 保存配置

# 後續運行 - 自動恢復 cookies 和 localStorage
ctx = launch_persistent_context("./my-profile", headless=False)
page = ctx.new_page()
# 現在是回訪用戶
```

### 4.4 時間區域和語言自動偵測

```python
from cloakbrowser import launch

# 自動根據代理 IP 偵測時間區域
browser = launch(
    proxy="http://proxy:8080",
    geoip=True  # 需要 pip install 'cloakbrowser[geoip]'
)
# 這會自動設定:
# --fingerprint-timezone=America/New_York (範例)
# --fingerprint-locale=en-US
```

### 4.5 WebRTC IP 偽造

```python
from cloakbrowser import launch

# 通過代理自動偵測出口 IP
browser = launch(
    proxy="http://proxy:8080",
    geoip=True  # 自動注入 --fingerprint-webrtc-ip=auto
)

# 手動指定 IP
browser = launch(
    proxy="http://proxy:8080",
    args=["--fingerprint-webrtc-ip=1.2.3.4"]
)
```

## 5. Docker 部署

### 5.1 基本運行

```bash
# 交互式測試
docker run --rm -it cloakhq/cloakbrowser cloaktest

# 使用授權金鑰
docker run --rm -e CLOAKBROWSER_LICENSE_KEY cloakhq/cloakbrowser cloaktest
```

### 5.2 執行腳本

```bash
# 內聯腳本
docker run --rm -e CLOAKBROWSER_LICENSE_KEY cloakhq/cloakbrowser python -c "
from cloakbrowser import launch
browser = launch()
page = browser.new_page()
page.goto('https://example.com')
print(page.title())
browser.close()
"

# 掛載外部腳本
docker run --rm -e CLOAKBROWSER_LICENSE_KEY -v ./my_script.py:/app/my_script.py cloakhq/cloakbrowser python my_script.py
```

### 5.3 CDP 伺服器模式

```bash
# 啟動持久化 stealth 瀏覽器
docker run -d --name cloak -e CLOAKBROWSER_LICENSE_KEY -p 127.0.0.1:9222:9222 cloakhq/cloakbrowser cloakserve
```

連接示例：
```python
from playwright.sync_api import sync_playwright

pw = sync_playwright().start()
browser = pw.chromium.connect_over_cdp("http://localhost:9222")
page = browser.new_page()
page.goto("https://example.com")
print(page.title())
# browser.close() 只斷開 CDP 連接，Chrome 繼續運行
```

### 5.4 Docker Compose

```yaml
version: '3.8'
services:
  cloakbrowser:
    image: cloakhq/cloakbrowser
    command: cloakserve
    restart: unless-stopped
    environment:
      - CLOAKBROWSER_LICENSE_KEY
    ports:
      - "127.0.0.1:9222:9222"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9222/json/version"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

### 5.5 持久化配置文件

```bash
docker run --rm -e CLOAKBROWSER_LICENSE_KEY -v ./my-profile:/profile cloakhq/cloakbrowser python -c "
from cloakbrowser import launch_persistent_context
ctx = launch_persistent_context('/profile')
page = ctx.new_page()
page.goto('https://example.com')
ctx.close()
"
```

## 6. 故障排除

### 6.1 被 Kasada/Akamai 封鎖

**原因**: Linux 環境缺少 Windows 字體

**解決方案**:
```bash
# 安裝基本字體
sudo apt install -y fonts-noto-color-emoji fonts-freefont-ttf fonts-unifont \
    fonts-ipafont-gothic fonts-wqy-zenhei fonts-tlwg-loma-otf

# 複製 Windows 字體（強烈推薦）
mkdir -p ~/.local/share/fonts/windows
cp -r /path/to/windows/Fonts/. ~/.local/share/fonts/windows/
fc-cache -f
```

### 6.2 macOS "App is damaged"

```bash
xattr -cr ~/.cloakbrowser/chromium-*/Chromium.app
```

### 6.3 License 驗證失敗 (exit code 78)

**原因**: 代理無法訪問 cloakbrowser.dev

**解決方案**:
```python
# 通過代理進行 license 檢查
ctx = launch_persistent_context(
    "./profile",
    proxy="http://proxy:8080",
    args=["--license-route=proxy"]
)
```

### 6.4 被 headless 檢測

```python
browser = launch(headless=False)  # 使用 headed 模式
```

對於 Linux 虛擬顯示：
```bash
sudo apt install xvfb
Xvfb :99 -screen 0 1920x1080x24 &
export DISPLAY=:99
```

### 6.5 reCAPTCHA v3 分數低

**建議**:
- 使用 Playwright 而非 Puppeteer
- 使用住宅代理而非數據中心 IP
- 在頁面停留 15+ 秒
- 使用 `page.type()` 而非 `page.fill()`
- 避免 `page.wait_for_timeout()`

## 7. 環境變數參考

| 變數 | 預設值 | 描述 |
|------|--------|------|
| `CLOAKBROWSER_LICENSE_KEY` | — | 授權金鑰 |
| `CLOAKBROWSER_BINARY_PATH` | — | 本地 Chromium 路徑 |
| `CLOAKBROWSER_CACHE_DIR` | `~/.cloakbrowser` | 二進制緩存目錄 |
| `CLOAKBROWSER_AUTO_UPDATE` | `true` | 自動更新 |
| `CLOAKBROWSER_GEOIP_TIMEOUT_SECONDS` | `5` | GeoIP 解析超時 |
| `CLOAKBROWSER_VERSION` | — | 固定 Chromium 版本 |
| `CLOAKBROWSER_RELEASE_CHANNEL` | `stable` | Preview 或 Stable |

## 8. 性能參考

- **記憶體使用**: 約 190MB (閒置), 280MB (3 個分頁)
- **額外分頁**: 約 30MB/分頁
- **二進制大小**: 約 200MB

## 參考文獻

1. **官方 GitHub 倉庫**: https://github.com/CloakHQ/CloakBrowser
   - 108 個 C++ 源碼修補，Chromium 159
   - 50+ 檢測站點測試通過

2. **官方網站**: https://cloakbrowser.dev
   - 免費金鑰申請
   - Pro 訂閱服務

3. **PyPI**: https://pypi.org/project/cloakbrowser/
   - Python 套件頁面

4. **npm**: https://www.npmjs.com/package/cloakbrowser
   - JavaScript/TypeScript 套件

5. **Docker Hub**: https://hub.docker.com/r/cloakhq/cloakbrowser
   - 官方 Docker 映像

6. **相關文章**:
   - "We Were Scoring 0.1 on reCAPTCHA v3. So We Rewrote Chromium" - DEV Community
   - Humanize Behavioral Layer 深度解析

## 注意事項

- **法律聲明**: CloakBrowser 基於開源 Chromium 構建，不鼓勵非法使用。未經授權自動化系統、憑證填充和帳戶濫用明確禁止。
- **免費版限制**: 1 個並發會話
- **Pro 版本**: 更多並發會話，優先獲得最新修補
- **二進制驗證**: 所有下載的二進制檔案都通過 Ed25519 簽名驗證

**報告生成時間**: 2026-12-26  
**最後更新**: 對應 GitHub 最新提交
