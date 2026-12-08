# Structurizr 技術報告

**撰寫日期**: 2026-12-09  
**工具**: Structurizr (Models as Code for C4 模型)

## 目錄

1. [概述](#概述)
2. [安裝步驟](#安裝步驟)
3. [測試與驗證](#測試與驗證)
4. [實作範例](#實作範例)
5. [常見問題](#常見問題)

## 概述

Structurizr 是一個「Models as Code」工具，專為 C4 模型設計。它讓您使用 Structurizr DSL（Domain Specific Language）從單一模型產生多個軟體架構圖。Structurizr 由 C4 模型的作者所開發，是實現 C4 模型的參考實作。

### 主要特性

- 使用 DSL 描述系統架構
- 從單一模型產生不同層級的 C4 圖表
- 支援版本控制
- 可整合到 CI/CD 流程中
- 提供 Docker 和 Java CLI 兩種使用方式

### 系統需求

- Java 17+（本地安裝）
- Docker（使用 Docker 映像）
- 至少 2GB RAM

## 安裝步驟

### 方法一：使用 Docker（推薦）

#### 步驟 1：檢查 Docker

確保您的系統已安裝 Docker：

```bash
docker --version
```

#### 步驟 2：下載 Structurizr Docker 映像

```bash
docker pull structurizr/structurizr
```

#### 步驟 3：建立工作區目錄

Structurizr 需要一個資料目錄來儲存工作空間：

```bash
mkdir -p structurizr/workspace
cd structurizr/workspace
```

#### 步驟 4：啟動 Structurizr

**啟動 Playground（圖形介面）：**

```bash
docker run -it --rm -p 8080:8080 -v "$(pwd)":/workspace structurizr/structurizr playground
```

**啟動 CLI（命令列模式）：**

```bash
docker run -it --rm -v "$(pwd)":/workspace structurizr/structurizr cli
```

**啟動 Server（需要授權）：**

```bash
docker run -it --rm -p 8080:8080 -v "$(pwd)":/workspace structurizr/structurizr server
```

#### 步驟 5：訪問應用程式

- Playground: http://localhost:8080
- CLI: 在終端機使用命令
- Server: http://localhost:8080

### 方法二：本地安裝（Java CLI）

#### 步驟 1：安裝 Java

確保已安裝 Java 17 或更高版本：

```bash
java --version
```

#### 步驟 2：下載 Structurizr CLI

從官方 Release 頁面下載：
https://github.com/structurizr/cli/releases

**Windows 使用者：**

```powershell
# 下載並解壓縮
Invoke-WebRequest -Uri "https://github.com/structurizr/cli/releases/latest/download/structurizr-win.zip" -OutFile "structurizr.zip"
Expand-Archive -Path "structurizr.zip" -DestinationPath ".\structurizr"
```

**Linux/Mac 使用者：**

```bash
wget https://github.com/structurizr/cli/releases/latest/download/structurizr-linux.zip
unzip structurizr-linux.zip -d structurizr
```

#### 步驟 3：設定環境變數

將 Structurizr 加入 PATH：

**Windows：**

```powershell
$env:PATH += ";C:\path\to\structurizr"
```

**Linux/Mac：**

```bash
export PATH="$PATH:/path/to/structurizr"
```

#### 步驟 4：驗證安裝

```bash
structurizr --version
```

### 方法三：從原始碼編譯

#### 步驟 1：Clone 原始碼庫

```bash
git clone https://github.com/structurizr/structurizr.git
cd structurizr
```

#### 步驟 2：編譯專案

```bash
./gradlew clean build -x test
```

#### 步驟 3：建立 JAR 檔案

```bash
./gradlew jar
```

#### 步驟 4：使用 JAR 檔案

```bash
java -jar build/libs/structurizr-*.jar cli
```

## 測試與驗證

### 基本驗證流程

#### 1. 驗證 Docker 環境

```bash
# 檢查 Docker 是否可運行
docker run --rm hello-world

# 檢查 Structurizr 映像
docker images | grep structurizr
```

#### 2. 驗證 CLI 安裝

```bash
# 檢查版本
structurizr --version

# 列出所有可用命令
structurizr --help
```

#### 3. 驗證 Docker 容器

**Playground 模式：**

```bash
# 檢查容器是否運行
docker ps | grep structurizr

# 檢查容器日誌
docker logs <container_id>

# 測試容器回應
curl http://localhost:8080
```

**CLI 模式：**

```bash
# 執行基本命令
docker run --rm structurizr/structurizr cli --help

# 建立工作空間
docker run -it --rm -v "$(pwd)":/workspace structurizr/structurizr cli init
```

### DSL 驗證測試

#### 測試 1：基本工作空間驗證

```bash
# 建立測試目錄
mkdir -p test_workspace
cd test_workspace

# 建立基本 DSL 檔案
cat > workspace.dsl << 'EOF'
workspace "Test System" "測試系統工作空間" {
    model {
        person("使用者")
        softwareSystem("Web 應用程式")
        person("使用者") -> softwareSystem("Web 應用程式", "使用")
    }
    
    views {
        systemContext("Web 應用程式") {
            include *
        }
    }
}
EOF
```

#### 測試 2：啟動 Playground 並驗證

```bash
docker run -it --rm \
  -p 8080:8080 \
  -v "$(pwd)":/workspace \
  structurizr/structurizr playground
```

訪問 http://localhost:8080 應該能看到：
- 工作區列表
- "Test System" 工作空間
- 系統上下文圖

#### 測試 3：驗證 DSL 語法

**正確的 DSL 範例：**

```dsl
workspace "E-Commerce Platform" "電子商務平台架構" {
    model {
        // 定義人員
        person("使用者", "使用者互動系統")
        person("管理員", "管理系統")
        
        // 定義軟體系統
        softwareSystem("前端應用程式", "React 前端")
        softwareSystem("後端 API", "Spring Boot 服務")
        softwareSystem("資料庫", "PostgreSQL")
        
        // 定義容器
        container("React 應用程式", "前端", "React", "Node.js")
        container("API 服務", "後端", "Java", "Spring Boot")
        
        // 定義應用程式
        application("E-Commerce App", "主要應用程式")
        
        // 定義元件
        component("購物車", "購物車管理")
        component("訂單處理", "訂單處理邏輯")
        component("支付服務", "支付處理")
        
        // 定義關係
        person("使用者") -> softwareSystem("前端應用程式", "使用")
        person("管理員") -> softwareSystem("前端應用程式", "使用")
        softwareSystem("前端應用程式") -> softwareSystem("後端 API", "呼叫")
        softwareSystem("後端 API") -> container("API 服務", "使用", "REST API")
        container("API 服務") -> container("資料庫", "使用", "JDBC")
        container("資料庫") -> application("E-Commerce App", "使用")
        
        // 定義部署環境
        deploymentEnvironment("開發環境") {
            softwareSystem("前端應用程式", "部署", "Docker Compose")
            softwareSystem("後端 API", "部署", "Kubernetes")
            softwareSystem("資料庫", "部署", "AWS RDS")
        }
    }
    
    views {
        // 系統上下文圖
        systemContext("前端應用程式") {
            include *
        }
        
        // 容器圖
        containerView("後端 API", "Deployment") {
            include *
        }
        
        // 部署圖
        deploymentView("開發環境", "Deployment") {
            include *
        }
    }
}
```

**驗證 DSL 語法正確：**

```bash
docker run --rm -v "$(pwd)":/workspace structurizr/structurizr cli validate workspace.dsl
```

**預期輸出：**
- 無錯誤訊息表示 DSL 正確
- 如有語法錯誤，會顯示詳細錯誤訊息

### 完整測試流程

#### 步驟 1：建立測試環境

```bash
# 建立測試工作區
mkdir -p structurizr/test
cd structurizr/test

# 初始化工作空間
docker run -it --rm -v "$(pwd)":/workspace structurizr/structurizr cli init
```

#### 步驟 2：驗證工作空間

```bash
# 檢查是否產生 workspace.dsl
ls -la

# 查看工作空間檔案
cat workspace.dsl
```

#### 步驟 3：執行範例

```bash
# 執行官方範例
docker run -it --rm -v "$(pwd)":/workspace structurizr/structurizr cli example
```

#### 步驟 4：產生圖表

```bash
# 產生系統上下文圖
docker run -it --rm -v "$(pwd)":/workspace structurizr/structurizr cli render systemContext

# 產生容器圖
docker run -it --rm -v "$(pwd)":/workspace structurizr/structurizr cli render container

# 產生部署圖
docker run -it --rm -v "$(pwd)":/workspace structurizr/structurizr cli render deployment
```

#### 步驟 5：驗證產生的圖表

```bash
# 列出產生的圖表
ls -la *.png *.svg
```

### 驗證檢查清單

| 檢查項目 | 預期結果 | 狀態 |
|---------|---------|------|
| Docker 可執行 | `docker --version` 成功 | ☐ |
| Structurizr 映像可下載 | `docker pull` 成功 | ☐ |
| Playground 可啟動 | 容器運行且可訪問 | ☐ |
| DSL 語法正確 | `validate` 無錯誤 | ☐ |
| 圖表可產生 | 產生 PNG/SVG 檔案 | ☐ |
| 版本資訊正確 | `--version` 顯示版本 | ☐ |

## 實作範例

### 範例 1：基本 E-Commerce 系統

```bash
# 建立工作區
mkdir -p ecommerce
cd ecommerce

# 建立 DSL 檔案
cat > workspace.dsl << 'EOF'
workspace "E-Commerce Platform" "電子商務平台" {
    model {
        person("使用者", "使用系統購物")
        person("管理員", "管理系統")
        
        softwareSystem("前端應用程式", "React 前端介面")
        softwareSystem("後端 API", "Spring Boot REST API")
        softwareSystem("資料庫", "PostgreSQL 資料庫")
        
        person("使用者") -> softwareSystem("前端應用程式", "使用")
        softwareSystem("前端應用程式") -> softwareSystem("後端 API", "呼叫")
        softwareSystem("後端 API") -> softwareSystem("資料庫", "使用")
    }
    
    views {
        systemContext("前端應用程式") {
            include *
        }
        
        containerView("後端 API", "Deployment") {
            include *
        }
    }
}
EOF
```

### 範例 2：微服務架構

```bash
# 建立工作區
mkdir -p microservices
cd microservices

# 建立複雜的 DSL 檔案
cat > workspace.dsl << 'EOF'
workspace "Microservices Architecture" "微服務架構" {
    model {
        // 人員
        person("使用者", "外部使用者")
        person("API Gateway Admin", "管理 API Gateway")
        
        // 軟體系統
        softwareSystem("API Gateway", "API 閘道器")
        softwareSystem("身份驗證服務", "OAuth2 身份驗證")
        softwareSystem("訂單服務", "訂單處理")
        softwareSystem("庫存服務", "庫存管理")
        softwareSystem("通知服務", "郵件/短信通知")
        softwareSystem("資料庫集群", "分片資料庫")
        
        // 容器
        container("API Gateway 容器", "Node.js", "Express", "API Gateway")
        container("Auth 服務容器", "Java", "Spring Security", "Auth Service")
        container("訂單服務容器", "Java", "Spring Boot", "Order Service")
        container("庫存服務容器", "Java", "Spring Boot", "Inventory Service")
        container("通知服務容器", "Node.js", "Nodemailer", "Notification Service")
        container("資料庫容器", "PostgreSQL", "數據庫引擎", "Database")
        
        // 應用程式
        application("主要應用程式", "主要業務邏輯")
        
        // 元件
        component("用戶管理", "用戶 CRUD 操作")
        component("訂單處理", "訂單邏輯")
        component("支付處理", "支付整合")
        component="庫存管理", "庫存同步")
        
        // 關係
        person("使用者") -> softwareSystem("API Gateway", "使用")
        softwareSystem("API Gateway") -> container("API Gateway 容器", "使用", "REST")
        container("API Gateway 容器") -> softwareSystem("身份驗證服務", "呼叫", "REST")
        softwareSystem("身份驗證服務") -> container("Auth 服務容器", "使用")
        container("API Gateway 容器") -> softwareSystem("訂單服務", "呼叫", "REST")
        softwareSystem("訂單服務") -> container("訂單服務容器", "使用")
        container("訂單服務容器") -> softwareSystem("庫存服務", "呼叫", "REST")
        softwareSystem("庫存服務") -> container("庫存服務容器", "使用")
        container("訂單服務容器") -> softwareSystem("通知服務", "呼叫", "REST")
        softwareSystem("通知服務") -> container("通知服務容器", "使用")
        container("訂單服務容器") -> softwareSystem("資料庫集群", "使用", "JDBC")
        softwareSystem("資料庫集群") -> container("資料庫容器", "使用")
    }
    
    views {
        systemContext("API Gateway") {
            include *
        }
        
        containerView("API Gateway", "Logical") {
            include *
        }
        
        deploymentView("Production Environment", "Deployment") {
            include *
        }
    }
}
EOF
```

### 範例 3：Monorepo 結構

```bash
# 建立工作區
mkdir -p monorepo
cd monorepo

# 建立 Monorepo 工作空間
cat > workspace.dsl << 'EOF'
workspace "Monorepo Architecture" "單一儲存庫架構" {
    model {
        person("開發者", "開發人員")
        person("CI/CD Pipeline", "自動化流程")
        
        softwareSystem("Frontend Repo", "前端程式碼")
        softwareSystem("Backend Repo", "後端程式碼")
        softwareSystem("Shared Libs", "共用程式庫")
        softwareSystem("CI/CD 系統", "持續整合系統")
        
        // 前端
        container("React App", "前端", "React", "Node.js")
        container("TypeScript Utils", "工具函式庫", "TypeScript", "CLI")
        
        // 後端
        container("REST API", "API", "Java", "Spring Boot")
        container("gRPC Service", "微服務", "Go", "gRPC")
        
        // 共用
        container("Shared Utils", "共用工具", "JavaScript", "ES6")
        container("Shared Types", "共用類型", "TypeScript", "Types")
        
        // 資料庫
        application("Database", "資料庫")
        
        // 關係
        person("開發者") -> softwareSystem("Frontend Repo", "使用")
        person("開發者") -> softwareSystem("Backend Repo", "使用")
        person("開發者") -> softwareSystem("Shared Libs", "使用")
        softwareSystem("CI/CD 系統") -> softwareSystem("Frontend Repo", "掃描")
        softwareSystem("CI/CD 系統") -> softwareSystem("Backend Repo", "掃描")
        softwareSystem("CI/CD 系統") -> softwareSystem("Shared Libs", "掃描")
        softwareSystem("Frontend Repo") -> container("React App", "使用")
        softwareSystem("Frontend Repo") -> container("TypeScript Utils", "使用")
        softwareSystem("Backend Repo") -> container("REST API", "使用")
        softwareSystem("Backend Repo") -> container("gRPC Service", "使用")
        container("REST API") -> softwareSystem("資料庫", "使用")
    }
    
    views {
        systemContext("Frontend Repo") {
            include *
        }
        
        containerView("Shared Libs", "Logical") {
            include *
        }
    }
}
EOF
```

## 常見問題

### Q1: Docker 容器啟動失敗

**解決方案：**

1. 檢查 Docker 服務狀態：
```bash
sudo systemctl status docker
```

2. 檢查防火牆設定：
```bash
# Linux
sudo ufw allow 8080
```

3. 確認端口未被使用：
```bash
netstat -tlnp | grep 8080
```

### Q2: 記憶體不足

**解決方案：**

增加 Docker 記憶體限制：
```bash
docker run -it --rm -m "4g" -p 8080:8080 structurizr/structurizr playground
```

### Q3: 權限錯誤

**解決方案：**

Windows 使用者：
```powershell
# 以管理員身份執行 PowerShell
sudo docker run ...
```

Linux/Mac 使用者：
```bash
# 設定 Docker 群組
sudo usermod -aG docker $USER
```

### Q4: 中文顯示問題

**解決方案：**

確保終端機支援 UTF-8：
```bash
# Linux
export LANG=zh_TW.UTF-8
export LC_ALL=zh_TW.UTF-8

# Windows PowerShell
$env:LANG = "zh-TW.UTF-8"
```

### Q5: 無法連接 localhost:8080

**解決方案：**

1. 檢查容器是否運行：
```bash
docker ps | grep structurizr
```

2. 查看容器日誌：
```bash
docker logs <container_id>
```

3. 確認端口映射：
```bash
docker port <container_id>
```

## 參考文檔

- [Structurizr 官方文檔](https://docs.structurizr.com/)
- [Structurizr GitHub](https://github.com/structurizr/structurizr)
- [CLI 安裝指南](https://docs.structurizr.com/cli/installation)
- [快速開始](https://docs.structurizr.com/local/quickstart)
- [DSL 教程](https://docs.structurizr.com/dsl/tutorial)
- [C4 模型](https://c4model.com/)

## 附註

- Structurizr 使用 Apache License 2.0
- Server 功能需要購買授權
- Playground 和 CLI 功能完全免費
- 建議定期更新 Docker 映像以獲得最新功能

---

## C4 架構圖相關資訊

### 什麼是 C4 模型？

C4 模型是一個易於學習、開發者友好的軟體架構視覺化方法，用於描述和溝通軟體架構。C4 代表四個層級：

1. **Context (上下文)** - 系統上下文圖 (System Context Diagram)
2. **Container (容器)** - 容器圖 (Container Diagram)
3. **Component (元件)** - 元件圖 (Component Diagram)
4. **Code (代碼)** - 代碼圖 (Code Diagram)

C4 模型的設計靈感來自於 Google Maps，就像我們使用 Google Maps 時會從遠處開始縮放，然後逐步放大到感興趣的區域，C4 模型也通過不同的抽象層級來描述複雜系統。

### C4 模型的主要特性

1. **分層抽象** - 軟體系統、容器、元件和代碼的層級結構
2. **分層圖表** - 系統上下文、容器、元件和代碼的圖表
3. **支援圖表** - 系統景觀、動態行為和部署圖
4. **不依賴標記法** - 可使用任何圖形標記法
5. **不依賴工具** - 可與各種工具配合使用

### C4 模型的抽象層級

在 C4 模型中，軟體系統由一個或多個容器（應用程式和數據存儲）組成，每個容器包含一個或多個元件，這些元件又由一個或多個代碼元素（類、接口、對象、函數等）實現。人員（演員、角色、人設、命名個體等）使用這些系統。

**元件（Component）**：在 C4 模型中，元件是一個封裝在明確定義接口之後的相關功能分組。如果使用 Java 或 C#，最簡單的思考方式是將元件視為接口後方的實現類集合。元件不是可獨立部署的單元，可部署的單元是容器。

### 常見 C4 繪製工具

根據 C4 模型官方網站和其他資源，以下是常見的 C4 架構圖繪製工具：

#### 視覺建模工具（Visual C4 Modelling Tools）

1. **Structurizr**
   - 一個 "models as code" 工具，專為 C4 模型設計
   - 使用 Structurizr DSL 從單一模型產生多個軟體架構圖
   - 由 C4 模型的作者所開發，是實現 C4 模型的參考實作
   - 提供交互式圖表和自定義標記法
   - 支援 AWS、Azure 和 GCP 的預建主題
   - 提供 Docker 和 Java CLI 兩種使用方式

2. **IcePanel**
   - 互動式和協作式 C4 建模工具
   - 提供即時協作功能

3. **Carbide**
   - C4 建模和繪圖工具
   - 支援可重用的對象和關係

4. **Archi**
   - 開源的建模工具包
   - 提供 C4 模型支援

5. **Enterprise Architect**
   - 企業級圖形建模工具
   - 提供 C4 模型支援

6. **Draw.io / Diagrams.net**
   - 免費的在線繪圖工具
   - 支援 C4 模型標記
   - 可導出多種格式

#### 基於代碼的生成工具

1. **PlantUML**
   - 基於文本的圖形描述語言
   - 支援 C4 模型圖表
   - 可整合到開發流程中

2. **Mermaid.js**
   - Markdown 內建的圖形描述語言
   - 簡單易用的語法
   - 支援多種圖表類型

3. **Structurizr DSL**
   - 專為 C4 模型設計的領域特定語言
   - 從單一模型生成所有層級圖表
   - 支援版本控制
   - 可整合到 CI/CD 流程

4. **C4-PlantUML**
   - 將 PlantUML 與 C4 模型結合
   - 提供 C4 圖形模板

5. **Structurizr Web**
   - 基於 Web 的 C4 建模工具
   - 提供交互式編輯功能

#### 其他工具

1. **Miro**
   - 在線白板工具
   - 提供 C4 模型模板
   - 支援協作

2. **Lucidchart**
   - 在線圖形建模工具
   - 提供 C4 模型支援

3. **Visual Paradigm**
   - 企業級建模工具
   - 支援 C4 模型

### 工具選擇考量因素

根據 C4 模型官方網站，選擇工具時應考慮：

1. **圖表作者**：圖表作者是誰？技術程度如何？
2. **圖表受眾**：受眾是誰？如何訪問圖表？
3. **源碼差異**：是否容易進行源碼差異比較，以便在 Pull Request 中使用？
4. **圖表生命週期**：圖表是長期維護還是臨時使用？
5. **協作需求**：是否需要團隊協作？
6. **版本控制**：是否需要版本控制和合併衝突管理？

### 參考資源

- [C4 模型官方網站](https://c4model.com/)
- [C4 模型介紹](https://c4model.com/introduction)
- [C4 模型圖表](https://c4model.com/diagrams)
- [C4 模型工具](https://c4model.com/tooling)
- [InfoQ - C4 模型文章](https://www.infoq.com/articles/c4-architecture-model/)
- [FreeCodeCamp - 如何使用 C4 模型創建圖表](https://www.freecodecamp.org/news/how-to-create-software-architecture-diagrams-using-the-c4-model/)

### 總結

C4 模型通過四個層級（上下文、容器、元件、代碼）提供了一種結構化的方法來描述和溝通軟體架構。它不依賴特定的標記法或工具，可以與各種繪圖工具配合使用。Structurizr 是由 C4 模型作者開發的 "models as code" 工具，提供了從單一模型生成多個層級圖表的能力，是目前最推薦的工具之一。對於需要版本控制和 CI/CD 整合的團隊，基於代碼的工具（如 Structurizr DSL、PlantUML、Mermaid.js）通常是更好的選擇。
