# BetterCap 技術報告

**版本**: 2.x (最新穩定版)  
**撰寫日期**: 2026-12-25  
**作者**: Security Research Team  
**語言**: 繁體中文 (台灣技術用詞)

## 目錄

1. [簡介](#簡介)
2. [系統需求與前置條件](#系統需求與前置條件)
3. [安裝步驟](#安裝步驟)
   - [方法一：套件管理器安裝 (推薦)](#方法一套件管理器安裝-推薦)
   - [方法二：Docker 容器運行](#方法二docker-容器運行)
   - [方法三：原始碼編譯](#方法三原始碼編譯)
4. [測試與驗證](#測試與驗證)
   - [基礎功能測試](#基礎功能測試)
   - [網路探勘測試](#網路探勘測試)
   - [ARP 欺騙測試](#arp-欺騙測試)
   - [封包嗅探測試](#封包嗅探測試)
5. [常見問題與注意事項](#常見問題與注意事項)
6. [參考資源](#參考資源)

## 簡介

BetterCap 是一個功能強大且易於擴展的網路安全框架，使用 Go 語言開發，支援跨平台運作。它提供了一體化的網路探勘、攻擊和監控解決方案，適用於資安研究人員、紅隊測試員和逆向工程人員。

### 主要功能

- **WiFi 網路**: 掃描、去認證攻擊 (deauthentication)、PMKID 無客戶端關聯攻擊、自動捕捉 WPA/WPA2/WPA3 握手
- **Bluetooth Low Energy (BLE)**: 掃描、特徵枚舉、讀取與寫入
- **2.4Ghz 無線設備**: 掃描與 MouseJack 攻擊（空中注入 HID 封包，支援 DuckyScript）
- **CAN-bus**: 解碼、注入與 Fuzzing 框架支援
- **網路主機探勘**: 被動與主動 IP 網路主機探勘
- **ARP/DNS/NDP/DHCPv6 欺騙**: 針對 IPv4 和 IPv6 網路的 MITM 攻擊
- **多層級 Proxy**: 封包層、TCP 層、HTTP/HTTPS 應用層，支援 JavaScript 外掛
- **網路封包嗅探器**: 用於憑證採集與網路協定 Fuzzing
- **REST API**: 支援 WebSocket 異步事件通知
- **Web UI**: 直觀的網頁管理介面

> **重要提示**: BetterCap 需要直接存取網路硬體（如網卡封包截取），因此執行時**必須具備管理員權限（root / sudo）**。請僅在獲得授權的網路環境或個人測試環境中使用。

## 系統需求與前置條件

### 作業系統支援

BetterCap 支援以下作業系統：
- GNU/Linux (Ubuntu, Debian, Fedora, Kali, Arch Linux 等)
- BSD (FreeBSD, OpenBSD)
- Android
- Apple macOS
- Microsoft Windows

### 必要相依套件

根據官方文件，安裝前需要以下相依套件：

| 相依套件 | 說明 | 必要性 |
|---------|------|--------|
| pkg-config | 程式套件配置工具 | 必需 |
| libpcap | 網路封包擷取庫 | 必需 |
| libusb-1.0-0 | USB 設備驅動支援 | 必需 (HID 模組與 USB WiFi 無線電) |
| libnetfilter-queue | 網封包過濾队列 (僅 Linux) | 可選 (packet.proxy 模組) |

### 編譯環境需求 (原始碼編譯)

若選擇從原始碼編譯，需要額外安裝：

**Debian/Ubuntu:**
```bash
sudo apt install golang build-essential libpcap-dev libusb-1.0-0-dev libnetfilter-queue-dev
```

**macOS (Homebrew):**
```bash
brew install go libpcap
```

## 安裝步驟

### 方法一：套件管理器安裝 (推薦)

此方法最適合快速開始，系統會自動處理相依套件。

#### 1. Kali Linux / Debian / Ubuntu

Kali Linux 預設已包含 BetterCap，若未安裝可直接使用 APT：

```bash
# 更新套件清單
sudo apt update

# 安裝 BetterCap
sudo apt install bettercap
```

#### 2. macOS (使用 Homebrew)

```bash
# 更新 Homebrew 公式庫
brew update

# 安裝 BetterCap
brew install bettercap
```

#### 3. Arch Linux

```bash
sudo pacman -S bettercap
```

#### 4. 驗證安裝

```bash
# 檢查版本
bettercap -version

# 或查看安裝路徑
which bettercap
```

### 方法二：Docker 容器運行

若不想在宿主機上安裝過多相依套件，可使用 Docker 運行。

```bash
# 拉取並執行 bettercap 容器
# 必須使用 --privileged 與 --net=host 參數才能直接存取網卡
sudo docker run -it --privileged --net=host bettercap/bettercap
```

**Docker 啟動選項說明:**
- `--privileged`: 授予容器完整的管理員權限，必要於網路介面控制
- `--net=host`: 使用宿主機網路堆疊，以便直接存取網路介面

**進入容器後使用:**
```bash
# 啟動 BetterCap 互動式介面
bettercap
```

### 方法三：原始碼編譯

若需要最新版本或特定作業系統支援，可從原始碼編譯。

#### Step 1: 複製原始碼

```bash
# 克隆 BetterCap 原始碼庫
git clone https://github.com/bettercap/bettercap.git
cd bettercap
```

#### Step 2: 安裝編譯相依套件

**Debian/Ubuntu 系統:**
```bash
sudo apt update
sudo apt install golang build-essential libpcap-dev libusb-1.0-0-dev libnetfilter-queue-dev pkgconf
```

**macOS 系統 (使用 Homebrew):**
```bash
brew install go libpcap pkg-config
```

**Windows 系統:**
- 安裝 Go 語言環境：https://go.dev/dl/
- 安裝 MinGW-w64 編譯器：https://www.mingw-w64.org/
- 設定 GOARCH 環境變數為 `amd64` 或 `386`

#### Step 3: 編譯與安裝

**方式 A：使用 `make` 編譯**
```bash
# 編譯
make build

# 安裝到系統路徑
sudo make install
```

**方式 B：使用 Go 直接安裝 (推薦)**
```bash
# 安裝最新版本
go install github.com/bettercap/bettercap@latest

# 或安裝 v2 系列
go install github.com/bettercap/bettercap/v2@latest

# 編譯後的二進位檔位於 $GOPATH/bin 或 ~/go/bin
```

**方式 C：使用 GitHub Releases 下載預編譯二進位檔**
```bash
# 訪問官方 releases 頁面下載
https://github.com/bettercap/bettercap/releases/latest

# Windows 示例:
# bettercap-windows-amd64.exe

# 下載後直接執行 (需管理員權限)
bettercap.exe
```

#### Step 4: 設定權限 (Linux/macOS)

```bash
# 授予必要的能力 (capabilities)
sudo setcap cap_net_raw+ep /usr/local/bin/bettercap

# 或設定為可執行
sudo chmod +x /usr/local/bin/bettercap
```

### 安裝 Caplets (可執行腳本與 Web UI)

BetterCap 使用 **caplets** (腳本文件) 來自動化任務，如啟動 Web UI 或特定攻擊向量。

```bash
# 下載/更新官方 caplets 庫
sudo bettercap -eval "caplets.update; q"

# 或使用互動式指令
sudo bettercap
> caplets.update
> q
```

Caplets 會下載到預設路徑：
- Linux/macOS: `/usr/local/share/bettercap/caplets/`
- Windows: `%APPDATA%\bettercap\caplets\`

## 測試與驗證

### 基礎功能測試

#### Step 1: 啟動 BetterCap

```bash
# 使用 sudo 啟動互動式介面
sudo bettercap
```

在互動式提示中輸入 `help` 可查看所有可用模組。

#### Step 2: 指定網路介面啟動

```bash
# 查看可用網路介面
ip link show        # Linux
ifconfig -a         # macOS/BSD

# 指定介面啟動 (將 eth0 替換為實際介面名稱)
sudo bettercap -iface eth0

# 或指定 IP 範圍
sudo bettercap -iface eth0 -net 192.168.1.0/24
```

#### Step 3: 確認啟動成功

```bash
# 查看當前網路狀態
help
> help net

# 查看已啟動的模組
help
> help
```

### 網路探勘測試

此測試用於發現區域網路中的活躍主機。

#### Step 1: 啟動主動探勘 (net.probe)

```bash
# 在 BetterCap 互動式介面中
> net.probe on
```

此命令會向子網中的每個可能 IP 發送虛假 UDP 封包，以喚醒並發現設備。

#### Step 2: 查看發現的主機

```bash
> net.show
```

輸出示例：
```
┌─────────────────┬───────────────┬──────────┬────────┬───────────────┐
│ IP              │ MAC           │ Vendor   │ State  │ Interface     │
├─────────────────┼───────────────┼──────────┼────────┼───────────────┤
│ 192.168.1.1     │ 00:1A:2B:3C:4D│ Unknown  │ up     │ eth0          │
│ 192.168.1.10    │ AA:BB:CC:DD:EE│ Unknown  │ up     │ eth0          │
│ 192.168.1.25    │ FF:EE:DD:CC:BB│ Unknown  │ up     │ eth0          │
└─────────────────┴───────────────┴──────────┴────────┴───────────────┘
```

#### Step 3: 使用被動探勘 (net.recon)

```bash
# 啟動被動探勘，監控 ARP 表
> net.recon on

# 查看結果
> net.show
```

#### Step 4: 關閉探勘模組

```bash
> net.probe off
> net.recon off
```

**驗證成功標準:**
- ✅ `net.show` 顯示已發現的主機列表
- ✅ 主機資訊包含 IP、MAC、供應商資訊
- ✅ 關閉模組後網路功能正常恢復

### ARP 欺騙測試 (MITM 攻擊)

此測試用於驗證 ARP 欺騙功能，**僅在授權測試環境中執行**。

#### Step 1: 設定目標主機

```bash
# 設定目標 IP (將 192.168.1.50 替換為實際目標)
> set arp.spoof.targets 192.168.1.50
```

#### Step 2: 啟用全雙工欺騙

```bash
# 對目標和網關進行雙向欺騙
> set arp.spoof.fullduplex true
```

#### Step 3: 啟動 ARP 欺騙

```bash
> arp.spoof on
```

#### Step 4: 確認 ARP 表已更新

```bash
# 查看 ARP 表
> arp.show

# 預期看到欺騙狀態
┌─────────────────┬───────────────┬──────────┬─────────────────┬─────────────────┐
│ IP              │ MAC           │ Vendor   │ State           │ Interface       │
├─────────────────┼───────────────┼──────────┼─────────────────┼─────────────────┤
│ 192.168.1.50    │ 00:1A:2B:3C:4D│ Unknown  │ spoofed         │ eth0            │
│ 192.168.1.1     │ AA:BB:CC:DD:EE│ Unknown  │ up              │ eth0            │
└─────────────────┴───────────────┴──────────┴─────────────────┴─────────────────┘
```

#### Step 5: 停止攻擊並恢復

```bash
> arp.spoof off
# 等待幾秒讓 ARP 表自動更新恢復
```

**驗證成功標準:**
- ✅ `arp.spoof on` 後顯示欺騙狀態
- ✅ `arp.show` 顯示目標 IP 的狀態為 `spoofed`
- ✅ 攻擊停止後網路功能正常恢復

### 封包嗅探測試

此測試用於驗證封包擷取與憑證採集功能。

#### Step 1: 設定嗅探選項

```bash
# 啟用本機嗅探
> set net.sniff.local true

# 設定輸出路徑
> set net.sniff.output /tmp/bettercap-test.pcap
```

#### Step 2: 啟動封包嗅探

```bash
> net.sniff on
```

#### Step 3: 生成測試流量

在另一台設備上訪問網頁或輸入資訊，BetterCap 會截取未加密的 HTTP 流量。

#### Step 4: 查看截取的憑證

```bash
# 查看憑證列表
> credentials.show

# 或查看 HTTP 記錄
> http.show
```

#### Step 5: 停止嗅探

```bash
> net.sniff off
```

**驗證成功標準:**
- ✅ 嗅探期間可看到 `net.sniff` 狀態為 active
- ✅ `/tmp/bettercap-test.pcap` 文件生成
- ✅ `credentials.show` 顯示截取的憑證資訊

### Web UI 測試

#### Step 1: 使用 Web UI Caplet 啟動

```bash
sudo bettercap -caplet http-ui
```

#### Step 2: 訪問 Web UI

```bash
# 預設網址
http://127.0.0.1/

# 或使用特定端口
http://127.0.0.1:8080/
```

#### Step 3: 登入

- **預設帳號**: `user`
- **預設密碼**: `pass`

#### Step 4: 修改預設密碼 (可選)

```bash
# 在 BetterCap 互動式介面中
> caplets.update
> ui.update

# 或直接編輯 caplet 檔案
# Linux: /usr/local/share/bettercap/caplets/http-ui.cap
# 修改 api.rest.username 與 api.rest.password
```

**驗證成功標準:**
- ✅ Web UI 正常顯示
- ✅ 可使用預設帳號密碼登入
- ✅ 可看到已啟動的模組與網路狀態

## 常見問題與注意事項

### 1. 權限錯誤

**問題**: `bettercap` 執行時出現 "permission denied"

**解決方案**:
```bash
# 必須使用 sudo 執行
sudo bettercap

# 或設定 capabilities
sudo setcap cap_net_raw+ep $(which bettercap)
```

### 2. 相依套件缺失

**問題**: 編譯時出現 "package not found" 錯誤

**解決方案**:
```bash
# Debian/Ubuntu
sudo apt install pkg-config libpcap-dev libusb-1.0-0-dev

# macOS
brew install go libpcap pkg-config
```

### 3. WiFi 模組無法啟動

**問題**: WiFi 模組顯示 "device not found" 或無法進入監聽模式

**解決方案**:
- 確認 WiFi 介面卡支援監聽模式 (monitor mode)
- 確認介面卡驅動已正確載入
- 參考 [BetterCap WiFi 相容性清單](https://www.bettercap.org/project/wifi-compatibility/)

### 4. Docker 無法存取網路

**問題**: Docker 容器內無法啟動網路模組

**解決方案**:
```bash
# 必須使用 --privileged 與 --net=host
sudo docker run -it --privileged --net=host bettercap/bettercap
```

### 5. ARP 欺騙失敗

**問題**: `arp.spoof on` 後顯示 "failed to set up spoofing"

**可能原因**:
- 防火牆阻止 ARP 封包
- 網卡驅動不支援 ARP 欺騙
- 需要特定 capabilities

**解決方案**:
```bash
# 檢查防火牆
sudo ufw status
# 必要時暫時停用

# 檢查 capabilities
getcap $(which bettercap)

# 重新設定 capabilities
sudo setcap cap_net_raw+ep cap_net_admin+ep $(which bettercap)
```

## 參考資源

### 官方文件

1. **BetterCap 官方安裝頁面**
   - URL: https://www.bettercap.org/project/installation/
   - 內容: 官方安裝指南與相依套件清單

2. **BetterCap 互動式會話說明**
   - URL: https://www.bettercap.org/usage/interactive_session/
   - 內容: 互動式指令與模組使用說明

3. **BetterCap Web UI 使用指南**
   - URL: https://www.bettercap.org/usage/web_ui/
   - 內容: Web 介面功能與設定

4. **BetterCap 模組目錄**
   - URL: https://www.bettercap.org/project/introduction/
   - 內容: 所有可用模組說明

### 教學文章

1. **BetterCap 使用教學 (lreverse)**
   - URL: https://lreverse.github.io/posts/bettercap%E7%9A%84%E4%BD%BF%E7%94%A8/
   - 內容: 中文詳細使用教學，涵蓋基礎到進階功能

2. **BetterCap Tutorial & Top Commands (2026 Update)**
   - URL: https://www.stationx.net/bettercap-tutorial/
   - 內容: 更新的安裝指南與常用指令整理

3. **資安滲透初探：中間人攻擊 (iThome)**
   - URL: https://ithelp.ithome.com.tw/articles/10345387
   - 內容: MITM 攻擊理論與 BetterCap 實戰應用

4. **BetterCap 使用與 HTTP 流量攔截 (iThome)**
   - URL: https://ithelp.ithome.com.tw/articles/10277095
   - 內容: HTTP 憑證採集實作案例

### 技術文章與案例

1. **BetterCap Workflows (Cybersecurity Atlas)**
   - URL: https://ldamoredev.github.io/cibersecurity-notes/en/cybersecurity/wireless-security/bettercap-workflows.html
   - 內容: 無線安全測試工作流程建議

2. **BetterCap 檢測與防禦 (InfoSecMonkey)**
   - URL: https://infosecmonkey.com/detecting-bettercap-on-the-wire-building-a-blue-team-lab-to-identify-and-alert-on-layer-2-mitm-activity/
   - 內容: 如何檢測 BetterCap ARP 欺騙攻擊，適合藍色隊伍參考

3. **BetterCap 在 Raspberry Pi 上的安裝**
   - URL: https://github.com/FideliusFalcon/Bettercap-Install-Raspberry-Pi-
   - 內容: 低階硬體平台的安裝案例

4. **BetterCap Homebrew 公式**
   - URL: https://formulae.brew.sh/formula/bettercap
   - 內容: macOS Homebrew 安裝配方

### 相關資源

1. **BetterCap GitHub 原始碼庫**
   - URL: https://github.com/bettercap/bettercap
   - 內容: 官方原始碼與 Issue 追蹤

2. **BetterCap GitHub Releases**
   - URL: https://github.com/bettercap/bettercap/releases/latest
   - 內容: 版本歷史與預編譯二進位檔下載

3. **BetterCap Docker Hub**
   - URL: https://hub.docker.com/r/bettercap/bettercap
   - 內容: Docker 容器映像

4. **Kali Linux BetterCap 工具頁**
   - URL: https://www.kali.org/tools/bettercap/
   - 內容: Kali Linux 中的 BetterCap 資訊

## 附錄：BetterCap 常用指令速查表

| 指令 | 說明 |
|------|------|
| `help` | 顯示可用模組列表 |
| `help <module>` | 查看特定模組說明 |
| `net.probe on/off` | 啟動/停止主動探勘 |
| `net.recon on/off` | 啟動/停止被動探勘 |
| `net.show` | 顯示已發現的主機 |
| `arp.spoof on/off` | 啟動/停止 ARP 欺騙 |
| `set arp.spoof.targets <ip>` | 設定 ARP 欺騙目標 |
| `set arp.spoof.fullduplex <true/false>` | 設定全雙工欺騙 |
| `arp.spoof on/off` | 啟動/停止 ARP 欺騙 |
| `net.sniff on/off` | 啟動/停止封包嗅探 |
| `set net.sniff.output <path>` | 設定嗅探輸出路徑 |
| `credentials.show` | 顯示截取的憑證 |
| `http.show` | 顯示 HTTP 記錄 |
| `clear` | 清屏 |
| `q` 或 `exit` | 退出 BetterCap |

**報告結束**

*本文檔基於 BetterCap 官方文件與社群教學整理而成，版本可能隨時更新。請參考官方文件獲取最新資訊。*
