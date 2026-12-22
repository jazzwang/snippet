# WildFly 安裝、測試與驗證技術報告

**撰寫日期**: 2026-12-19

**版本**: 42.0.0.Final (以最新版參考)

## 1. 概述

WildFly 是由 Red Hat 維護的開源應用程式伺服器，基於 Java EE 規範，提供 Jakarta EE 規範的支持。此技術報告提供完整的安裝、測試與驗證步驟。

## 2. 系統需求

根據 [WildFly Getting Started Guide](https://docs.wildfly.org/41/Getting_Started_Guide.html)：

- **最低 Java 版本要求**: Java SE 11 或更高版本
- **建議版本**: 使用當前長期支援（Long-Term Support）版本的最新更新
- **WildFly 35 之後**: 最低要求為 Java SE 17（WildFly 35 移除了 SE 11 支援）[https://www.wildfly.org/news/2024/10/28/WildFly-35-moves-to-SE-17-drops-SE-11/]
- **helloworld Quickstart 需求**: Java SE 17.0 或更高版本 [https://docs.wildfly.org/quickstart/helloworld/README.html]

**注意**: WildFly 42 及以後版本需要 Java SE 17 或更高版本。

## 3. 安裝步驟

### 3.1 下載 WildFly

#### 方法一：ZIP 分發包（傳統安裝）

1. 前往 [WildFly 官方下載頁面](https://www.wildfly.org/downloads/)
2. 下載 `wildfly-XX.X.X.Final.zip`（例如：`wildfly-42.0.0.Final.zip`）
3. 執行解壓縮命令：

```bash
# Windows
unzip wildfly-42.0.0.Final.zip

# Linux/Mac
tar -xf wildfly-42.0.0.Final.tar.gz
```

#### 方法二：Galleon 分發（自訂配置）

Galleon 允許您選擇安裝特定的功能模組，而非安裝所有預設配置和 JBoss 模組。

```bash
# 使用 Maven 安裝
wildfly-maven-plugin package -Dgalleon.provisioner

# 或直接使用 Galleon CLI
galleon install --feature-pack jboss/wildfly-galleon-feature-pack
```

詳細資訊請參考 [Galleon Provisioning Guide](https://docs.wildfly.org/38/Galleon_Guide.html)

### 3.2 設定環境變數

```bash
# Windows
setx WILDFLY_HOME "C:\path\to\wildfly"
set PATH=%WILDFLY_HOME%\bin;%PATH%

# Linux/Mac
export WILDFLY_HOME="/path/to/wildfly"
export PATH="$WILDFLY_HOME/bin:$PATH"
```

### 3.3 啟動伺服器

```bash
# 使用預設配置啟動
./bin/standalone.sh

# 或使用域配置啟動
./bin/standalone.sh -Djboss.server.config.file=standalone-domain.xml

# 啟動後預設在 http://localhost:9990
```

## 4. 測試與驗證步驟

### 4.1 基本伺服器驗證

#### 步驟 1：確認伺服器正在運行

```bash
# 檢查伺服器狀態
./bin/jboss-cli.sh --connect
# 或查看日誌
tail -f logs/server.log
```

#### 步驟 2：使用瀏覽器訪問管理介面

- 開啟瀏覽器訪問 `http://localhost:9990`
- 應該能看到 WildFly 管理介面主頁
- 確認伺服器狀態為 "Running"

### 4.2 使用 helloworld Quickstart 驗證

根據官方文件 [helloworld Quickstart](https://docs.wildfly.org/quickstart/helloworld/README.html)：

> The `helloworld` quickstart demonstrates the use of Servlet 6 and is a good starting point to verify WildFly is configured correctly.

#### 步驟 1：克隆 Quickstart 專案

```bash
git clone https://github.com/wildfly/quickstart.git
cd quickstart/helloworld
```

#### 步驟 2：編譯專案

```bash
mvn clean package
```

#### 步驟 3：部署應用程式

```bash
# 進入 WildFly 目錄
cd ../..
# 部署 WAR 檔案
./bin/undeploy helloworld.war
./bin/standalone.sh -Djboss.server.deploy.path=./helloworld/target
```

或直接在命令行：

```bash
./bin/undeploy helloworld.war
./bin/deploymodule.sh helloworld.war
```

#### 步驟 4：驗證應用程式

開啟瀏覽器訪問：

```
http://localhost:8080/helloworld/
```

應該看到 "Hello World" 訊息，表示：
- WildFly 伺服器運行正常
- Servlet 6 配置正確
- Web 部署功能運作正常

#### 步驟 5：移除應用程式

```bash
./bin/undeploy helloworld.war
```

### 4.3 使用 Arquillian 測試

如果 Quickstart 提供 Arquillian 測試，請遵循 [Arquillian 測試指南](https://github.com/wildfly/quickstart/blob/a6628e3e0c99f9272a9bf6ea54110cc9c704d8cf/shared-doc/run-arquillian-tests.adoc)：

```bash
# 注意：Arquillian 測試會部署應用程式，測試前請先 undeploy
mvn clean install -DskipTests

# 執行 Arquillian 測試
mvn clean verify
```

## 5. 快速測試清單

| 測試項目 | 預期結果 | 參考 |
|---------|---------|------|
| 伺服器啟動 | 無錯誤訊息，日誌顯示正常啟動 | [Installation Guide](https://docs.wildfly.org/42/Installation_Guide.html) |
| 管理介面 | 可訪問 http://localhost:9990 | 官方文件 |
| helloworld 驗證 | 顯示 "Hello World" | [helloworld Quickstart](https://docs.wildfly.org/quickstart/helloworld/) |
| 基本 Servlet | 能處理 HTTP 請求並回應 | [Quickstarts](https://docs.wildfly.org/quickstart/) |

## 6. 常見問題

### 6.1 Java 版本錯誤

錯誤訊息：`Unable to load the main class: ...`

解決方案：確認已安裝正確版本的 Java

```bash
java -version
# 應該顯示 Java 17 或更高版本
```

### 6.2 端口衝突

錯誤訊息：`Port 9990 is already in use`

解決方案：停止其他使用 9990 端口的程式，或修改 WildFly 配置：

```bash
# 修改 standalone.xml
./bin/standalone.sh -Djboss.web.port=9991
```

## 7. 參考資源

### 官方文件

- [WildFly 官方下載頁面](https://www.wildfly.org/downloads/)
- [WildFly Getting Started Guide](https://docs.wildfly.org/41/Getting_Started_Guide.html)
- [Installation Guide](https://docs.wildfly.org/42/Installation_Guide.html)
- [Galleon Provisioning Guide](https://docs.wildfly.org/38/Galleon_Guide.html)
- [WildFly Maven Plugin Guide](https://docs.wildfly.org/42/WildFly_Maven_Plugin_Guide.html)
- [WildFly Documentation](https://docs.wildfly.org/)

### Quickstart 資源

- [WildFly Quickstarts](https://docs.wildfly.org/quickstart/)
- [helloworld Quickstart](https://docs.wildfly.org/quickstart/helloworld/)
- [Arquillian 測試指南](https://github.com/wildfly/quickstart/blob/a6628e3e0c99f9272a9bf6ea54110cc9c704d8cf/shared-doc/run-arquillian-tests.adoc)

### 新聞與更新

- [WildFly 35 移轉至 SE 17](https://www.wildfly.org/news/2024/10/28/WildFly-35-moves-to-SE-17-drops-SE-11/)
- [WildFly Testing with WildFly Glow](https://www.wildfly.org/news/2024/02/05/WildFly-testing-with-WildFly-Glow/)

### GitHub 資源

- [WildFly 官方仓库](https://github.com/wildfly/wildfly)
- [Quickstart 仓库](https://github.com/wildfly/quickstart)

## 8. 安裝策略選擇

根據 [Installation Guide](https://docs.wildfly.org/42/Installation_Guide.html)，有數種安裝方式：

| 安裝方式 | 適用場景 | 優點 |
|---------|---------|------|
| ZIP 分發 | 快速測試、完整功能需求 | 簡單直接，包含所有功能 |
| Galleon | 自訂部署、生產環境 | 可選擇性安裝，體積較小 |
| WildFly Maven Plugin | Maven 專案整合 | 自動化部署，功能齊全 |
| Bootable JAR | 容器化部署 | 單一執行檔，易於分發 |

**建議**：新手建議從 ZIP 分發開始，熟悉基本運作後再探索其他安裝方式。

*本文內容基於 WildFly 官方文件驗證，最後更新：2026-12-19*
