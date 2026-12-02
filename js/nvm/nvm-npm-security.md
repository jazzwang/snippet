# Node.js LTS 版本與 Ubuntu 24.04 安裝指南

**日期：** 2026-12-02  
**主題：** Node.js 資安事件、LTS 版本要求、Ubuntu 安裝方法

---

## 📌 執行摘要

最近 Node.js 持續發布資安更新，**Node.js 20.x 已於 2026 年 4 月 30 日 EOL**，且仍有高嚴重性漏洞。**強烈建議升級至 Node.js 22.x LTS 或 24.x LTS**。

---

## 🚨 最新資安事件（2026 年）

### 2026 年 11 月安全發布

| 版本 | 最新版本 | 安全更新 |
|------|---------|---------|
| **26.x LTS** | 26.14.0 (Lithium) | 26.13.1 |
| **24.x LTS** | 24.23.0 (Krypton) | 24.22.3 |
| **22.x LTS** | 22.23.5 (Jod) | 22.23.5 |

**主要漏洞：**
- ⚠️ **CVE-2026-123863** - http2: 移除串流時未釋放 headers (高)
- ⚠️ **CVE-2026-123864** - tls/http: 空寫入導致嵌套解析器執行 (高)
- ⚠️ **CVE-2026-123865** - http2: 遺棄的串流問題 (高)
- ⚠️ **CVE-2026-123866** - http2: 緩衝區處理問題 (高)

---

## 🚨 EOL 警告

### Node.js 20.x 已於 2026-04-30 EOL

- **完全不受支持**，不再接收任何安全修補
- **仍有高嚴重性漏洞**
- **立即升級**至 22.x 或更新版本

---

## 📋 工具版本要求

### Pi Agent (Pi Coding Agent)

| 安裝方式 | Node.js 版本要求 |
|---------|-----------------|
| **npm 安裝** | **22.19 或更新** |
| **Gondolin (容器化)** | **23.6 或更新** + QEMU |

**來源：**
- `docs/quickstart.md`: "This requires Node.js 22.19 or newer"
- `docs/containerization.md`: "Gondolin requires Node.js 23.6 or newer"

---

### OpenCode

OpenCode 是 Pi Agent 支援的 AI 供應商之一，**沒有獨立的 Node.js 版本要求**，只需滿足 Pi Agent 本身的要求。

#### 官方建議版本

| 功能 | Node.js 版本 | 備註 |
|------|-------------|------|
| **CLI/TUI 使用** | **18+** | 基本安裝與執行 |
| **npm 基於安裝** | **18+** | 推薦 **22+** |
| **Console CLI** | **22+** | 用於連結工作空間 |

**推薦版本：**
- Node.js 22+（推薦）
- Node.js 24+（測試環境：Node 24.15.0）

---

## 📌 LTS 最新版本（截至 2026 年 12 月）

| LTS 版本 | 代號 | 最新版本 | 發布日期 | 支援狀態 |
|---------|------|---------|---------|---------|
| **Node.js 22.x** | Jod | **22.23.5** | 2026-11-11 | ✅ Maintenance LTS |
| **Node.js 24.x** | Krypton | **24.23.0** | 2026-11-30 | ✅ Maintenance LTS |

### 版本詳情

#### Node.js 22.23.5 LTS (Jod)
- **初始發布：** 2024-04-24
- **結束安全修補：** 2027-04-30（剩餘 4 個月）
- **狀態：** Maintenance LTS（僅接收安全修補）

#### Node.js 24.23.0 LTS (Krypton)
- **初始發布：** 2025-10-28
- **支援至：** 2028-04-28
- **狀態：** Maintenance LTS
- **新增功能：** HTTP header 驗證輔助函數、安全性強化

---

## 🛠️ Ubuntu 24.04 安裝方法

### ⚠️ 重要：Ubuntu 官方倉庫版本過舊

**Ubuntu 24.04 APT 套件庫的 Node.js 版本：**
- **nodejs：** 18.19.1+dfsg-6ubuntu5
- **npm：** 9.2.0
- **狀態：** ❌ **已 EOL（2025-05-30）**，不受安全修補

### ❌ 不推薦（Ubuntu 官方倉庫）

```bash
# 安裝版本：Node.js 18.19.1（已 EOL，不安全）
sudo apt install nodejs
```

### ✅ 推薦方法一：NodeSource PPA（伺服器環境）

```bash
# 1. 更新系統
sudo apt update

# 2. 安裝 Node.js 24.x LTS（最新）
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs

# 或安裝 Node.js 22.x LTS
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# 3. 驗證安裝
node --version
npm --version
```

### ✅ 推薦方法二：nvm（開發環境）

```bash
# 1. 安裝 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash

# 2. 重新載入 shell
source ~/.bashrc

# 3. 安裝 Node.js 24.x LTS
nvm install 24
nvm use 24

# 4. 驗證
node --version
```

### ✅ 推薦方法三：官方安裝程式（不推薦用於伺服器）

```bash
# 下載官方安裝程式
curl -fsSL https://nodejs.org/dist/v24.23.0/node-v24.23.0-linux-x64.tar.xz | sudo tar -xJf - -C /usr/local

# 驗證
node --version
```

---

## 🎯 版本選擇建議

| 使用情境 | 推薦版本 | 理由 |
|---------|---------|------|
| **Pi Agent + OpenCode** | **Node.js 24.x LTS** | 最新 LTS，支援至 2028 年 |
| **伺服器生產環境** | **Node.js 22.x LTS** | 穩定性高，剩餘 4 個月支援 |
| **開發測試環境** | **Node.js 24.x LTS** | 功能完整，可測試新版本 |
| **需要最長支援期** | **Node.js 26.x LTS** | Active LTS，支援至 2029 年 |
| **Ubuntu 24.04 預設版本** | **❌ 18.19.1** | 已 EOL，不建議使用 |

---

## 🔒 資安建議

考慮到 **Node.js 20.x 已於 2026-04-30 EOL**，且仍有高嚴重性漏洞：

| 版本 | 建議 |
|------|------|
| **Node.js 24.x LTS** | ✅ **強烈推薦**（支援至 2028） |
| **Node.js 22.x LTS** | ✅ **推薦**（支援至 2027） |
| **Node.js 20.x** | ❌ **不建議**（已 EOL） |
| **Node.js 18.x 及以下** | ❌ **危險**（完全不受支援） |

---

## 📋 快速安裝命令（一鍵複製）

### Node.js 24.x LTS（最新 LTS）
```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash - && sudo apt install -y nodejs
```

### Node.js 22.x LTS（穩定版）
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt install -y nodejs
```

### 使用 nvm（開發者首選）
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
nvm install 24
nvm use 24
```

---

## 📊 總結

| 項目 | 資訊 |
|------|------|
| **Pi Agent 最低要求** | Node.js 22.19+ |
| **OpenCode 建議版本** | Node.js 22+ |
| **Ubuntu 24.04 內建版本** | Node.js 18.19.1（❌ 已 EOL） |
| **推薦版本** | Node.js 24.23.0 LTS |
| **安裝方法** | NodeSource 或 nvm |

---

**相關資源：**
- [Node.js 官方安全公告](https://nodejs.org/en/blog/vulnerability/)
- [Node.js 版本支援生命週期](https://nodejs.org/en/about/which-version-of-node/)
- [Pi Agent 文件](https://github.com/earendil-works/pi)
- [OpenCode 官方文件](https://opencode.ai/)
