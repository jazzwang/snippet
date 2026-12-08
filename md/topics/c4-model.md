# C4 架構圖 (C4 Model) 完整指南

**撰寫日期**: 2026-12-09  
**版本**: 1.0  
**作者**: 基於多源研究整合  
**最後更新**: 2026-12-09

## 目錄

1. [概述](#概述)
2. [C4 模型定義與起源](#c4-模型定義與起源)
3. [四個核心層級](#四個核心層級)
4. [支援圖表類型](#支援圖表類型)
5. [設計原則與最佳實踐](#設計原則與最佳實踐)
6. [常見工具比較](#常見工具比較)
7. [工具選擇指南](#工具選擇指南)
8. [參考資源](#參考資源)

---

## 概述

C4 模型（Context, Containers, Components, Code）是由 Simon Brown 創建的一種易於學習、開發者友好的軟體架構視覺化方法。它通過四個層級的抽象（Context、Containers、Components、Code）和對應的圖表，使團隊能夠在不同詳細程度上溝通軟體架構，從高層系統上下文到代碼層級實現。

C4 模型的核心價值在於：
- **減少溝通障礙**：提供一致的視覺語言，減少對架構圖解讀的誤解
- **分層抽象**：像 Google Maps 一樣，從遠處開始縮放，逐步聚焦到感興趣的區域
- **不依賴工具**：不強制特定標記法或工具，可與各種繪圖工具配合使用
- **目的導向**：只使用添加價值的層級，避免過度複雜化

根據官方資料，C4 模型已被超過 10,000 名開發者在全球 40 多個國家學習，被包括 Spotify、Decathlon 在內的多個大型組織採用。

---

## C4 模型定義與起源

### 起源歷史

- **創建時間**: 約 2006-2009 年由 Simon Brown 創建
- **命名時間**: "C4" 名稱於 2011 年初首次使用
- **靈感來源**: UML 和 4+1 模型，設計為簡化版本
- **設計目標**: 使開發者更容易理解軟體系統的工作原理，同時最小化架構模型與源碼之間的差距

### 核心理念

C4 模型解決了傳統軟體架構圖的幾個核心問題：

```mermaid
graph LR
    A[傳統架構圖問題] --> B[過度複雜]
    A --> C[缺乏一致性]
    A --> D[不適合不同受眾]
    
    E[C4 模型解決] --> F[分層抽象]
    E --> G[一致標記法]
    E --> H[受眾適配]
```

### 主要特性

| 特性 | 說明 |
|------|------|
| **分層抽象** | 軟體系統、容器、元件、代碼的四層結構 |
| **分層圖表** | 系統上下文、容器、元件和代碼圖表 |
| **支援圖表** | 系統景觀、動態行為和部署圖 |
| **標記法獨立** | 可使用方塊線框、UML 或其他標記法 |
| **工具獨立** | 支援白板、紙張或各種繪圖工具 |

---

## 四個核心層級

C4 模型的名稱來自其四個抽象層級，每個層級對應不同的受眾和詳細程度。

### 1. Context (上下文)

**系統上下文圖 (System Context Diagram)**

- **描述**: 展示軟體系統的作用範圍，以及它如何與使用者和其他外部系統互動
- **包含元素**: 演員 (People/Actors) 和外部系統
- **目標受眾**: 非技術利害關係人、業務用戶
- **適用場景**: 專案啟動、向管理層展示系統概覽

**範例元素**:
- 人員 (Actor): 客戶、管理員、系統管理員
- 軟體系統: Web 應用程式、移動應用程式
- 外部系統: 支付門戶、社交媒體 API

### 2. Containers (容器)

**容器圖 (Container Diagram)**

- **描述**: 縮放到軟體系統內部，展示其組成應用程式和數據存儲
- **揭示內容**: 技術決策（如 Web 應用程式、數據庫、微服務）
- **目標受眾**: 技術利害關係人、開發者
- **適用場景**: 架構審查、技術決策記錄

**範例容器**:
- 前端: React 應用程式、Vue SPA
- 後端: REST API、GraphQL 服務
- 數據存儲: PostgreSQL、MongoDB、Redis
- 消息队列: Kafka、RabbitMQ

### 3. Components (元件)

**元件圖 (Component Diagram)**

- **描述**: 縮放到單獨的容器，展示其內部的元件
- **元件定義**: 容器內相關功能分組，不可獨立部署
- **目標受眾**: 實現特定容器的開發者
- **適用場景**: 模組設計、代碼組織

**範例元件**:
- 用戶管理：用戶 CRUD 操作、用戶驗證
- 訂單處理：訂單邏輯、訂單狀態機
- 支付服務：支付加解密、支付整合

### 4. Code (代碼)

**代碼圖 (Code Diagram)**

- **描述**: 縮放到單獨的元件，展示代碼層級的實現細節
- **包含元素**: 類、接口、對象、函數等程式語言元素
- **目標受眾**: 實際編寫的開發者
- **適用場景**: 代碼審查、技術債分析

**範例**: UML 類別圖、序列圖、代碼結構圖

### 層級關係示意

```mermaid
graph TB
    subgraph ["L4: Code Level"]
        C4[代碼圖<br/>Class Diagram]
    end
    
    subgraph ["L3: Component Level"]
        C3[元件圖<br/>Component Diagram]
    end
    
    subgraph ["L2: Container Level"]
        C2[容器圖<br/>Container Diagram]
    end
    
    subgraph ["L1: Context Level"]
        C1[系統上下文圖<br/>System Context Diagram]
    end
    
    C1 -->|包含 | C2
    C2 -->|包含 | C3
    C3 -->|包含 | C4
```

---

## 支援圖表類型

除了四個核心層級的靜態結構圖，C4 模型還提供以下支援圖表：

### 系統景觀圖 (System Landscape Diagram)

- **描述**: 展示軟體系統如何在企業/組織內組合
- **本質**: 企業範圍的系統上下文圖
- **適用**: 大型組織的多系統架構

### 動態圖 (Dynamic Diagram)

- **描述**: 展示靜態模型中的元素如何在運時協作來實現用戶故事或使用案例
- **基礎**: 基於 UML 通信/序列圖
- **建議**: 僅在有趣或重複的模式下使用

### 部署圖 (Deployment Diagram)

- **描述**: 展示軟體系統/容器的實例如何部署到基礎設施
- **基礎**: 基於 UML 部署圖
- **建議**: 技術團隊推薦

---

## 設計原則與最佳實踐

### 核心設計原則

#### 1. 抽象優先 (Abstraction-First)

```
┌─────────────────────────────────────────┐
│   抽象層級反映架構師和開發者的思考方式   │
│   - Context: 系統與世界的關係           │
│   - Container: 技術實現選擇             │
│   - Component: 功能分組                 │
│   - Code: 代碼元素                     │
└─────────────────────────────────────────┘
```

#### 2. 標記法獨立

- 不強制特定標記法
- 團隊可使用方塊線框、UML 或其他標記法
- 關鍵是元素類型和技術規範的一致性

#### 3. 工具獨立

- 支援白板、紙張或各種繪圖工具
- 圖表本質是概念，工具只是實現

#### 4. 目的導向

- 只使用添加價值的層級
- 系統上下文和容器圖對大多數團隊已足夠
- 避免過度複雜化

### 最佳實踐

#### 元素規範

```mermaid
graph LR
    A[每個元素應包含] --> B[名稱 Name]
    A --> C[元素類型 Type]
    A --> D[技術選擇 Technology]
    A --> E[描述性文字 Description]
```

- **名稱**: 清晰、唯一
- **類型**: 如 Person、Software System、Container
- **技術**: 如 React、Spring Boot、PostgreSQL
- **描述**: 簡要說明功能或目的

#### 關係標記

- 關係應標註一致的術語
- 使用具體協議名稱而非通用詞（如 "REST API" 而非 "Uses"）
- 保持關係方向的一致性

#### 自描述圖表

```
每個圖表應能獨立存在，無需額外敘述解釋
- 圖表標題：描述類型和範圍
- 圖例/鍵：即使使用熟悉標記法也要包含
- 技術規範：保持一致
```

#### 避免擁擠

- 將大圖表拆分為多個聚焦的圖表
- 按業務領域、有界上下文或使用案例拆分
- 保持每個圖表關注單一主題

### 常見誤解

#### ❌ 設計過程暗示

> **誤解**: C4 模型暗示特定的設計流程或團隊結構

> **事實**: 不同層級不應由不同角色擁有（如 "業務分析師創建上下文，架構師創建容器"）

#### ❌ 普適性

> **誤解**: C4 模型適用於所有軟體系統

> **事實**: 不適合嵌入式系統/固件或基於重度自定義的平台解決方案（如 SAP、Salesforce）

#### ❌ 範圍

> **誤解**: C4 模型適用於所有類型的軟體

> **事實**: 設計用於自建的、客製化的軟體系統，而非庫/框架

### 適用性評估

| 系統類型 | 建議 | 理由 |
|----------|------|------|
| 自建的 Web 應用 | ✅ 推薦 | 典型的多層架構 |
| 微服務系統 | ✅ 推薦 | 清晰的容器和元件邊界 |
| 嵌入式系統 | ❌ 不推薦 | 代碼主導，缺少高層抽象 |
| 框架/庫 | ⚠️ 部分推薦 | 僅 Context 和 Container 層有用 |
| 重度自定義平台 | ❌ 不推薦 | 缺乏獨立元件概念 |

---

## 常見工具比較

根據多源研究，以下是常見的 C4 架構圖繪製工具，按類型分類：

### 類型分類

```mermaid
mindmap
  root[(C4 工具生態)]
    Code-First
      Structurizr
      PlantUML
      Mermaid.js
      LikeC4
    Visual-Modeling
      IcePanel
      Draw.io
      Archi
    Enterprise
      Enterprise Architect
      Visual Paradigm
```

### 詳細工具比較

#### 1. Structurizr ⭐ 推薦首選

| 屬性 | 說明 |
|------|------|
| **類型** | Models as Code |
| **創建者** | Simon Brown（C4 作者） |
| **主要特性** | DSL 單源真理、多層級視圖、瀏覽器編輯器、支援 AWS/Azure/GCP 主題 |
| **支援層級** | Context(C1)、Container(C2)、Component(C3)、Code(C4) 全部支援 |
| **學習曲線** | 中高（需要 DSL 知識，無拖放 UI） |
| **授權** | 開源核心（Apache 2.0），企業功能需授權 |
| **版本控制** | Git 友好（DSL 文件）、原生 CI/CD 整合 |
| **社群** | 最成熟的 C4 生態系統、官方文檔、活躍 GitHub |
| **官方網站** | https://structurizr.com/ |
| **文檔** | https://docs.structurizr.com/ |

**優勢**:
- 由 C4 模型作者開發，是官方參考實作
- 從單一模型自動生成所有層級圖表
- 提供互動式編輯器和雲端服務整合
- 開源核心完全免費

**限制**:
- 需要學習 DSL 語法
- 企業功能需要授權

**最佳適用**: 需要版本控制、CI/CD 整合的團隊

---

#### 2. PlantUML with C4-PlantUML

| 屬性 | 說明 |
|------|------|
| **類型** | 基於文本的 DSL |
| **主要特性** | 文本 DSL、PlantUML 宏、標準庫整合、CI 渲染 |
| **支援層級** | C1-C4 全部支援 |
| **學習曲線** | 低中（熟悉 UML/PlantUML 使用者） |
| **授權** | 開源 (MIT) |
| **版本控制** | 原生 Git 支援、Pull Request Diff、GitHub Actions/GitLab CI |
| **社群** | 大開源社群、許多教程、Kroki 整合 |
| **官方網站** | https://plantuml.com/ |

**優勢**:
- 完全開源
- 極佳版本控制支援
- 可整合到開發流程
- 語法簡單易學

**限制**:
- 需要配置環境
- 渲染依賴外部服務或本地安裝

**最佳適用**: 喜歡文本導向、需要版本控制的團隊

---

#### 3. Mermaid.js with C4 Support

| 屬性 | 說明 |
|------|------|
| **類型** | Markdown 內建圖形語言 |
| **主要特性** | Markdown 原生語法、GitHub/GitLab 自動渲染、IDE 外掛 |
| **支援層級** | C1-C4 全部支援 |
| **學習曲線** | 低（熟悉 Markdown 使用者） |
| **授權** | 開源 (MIT) |
| **版本控制** | 原生 Git 支援、Pull Request 渲染、GitHub/GitLab 內建 |
| **社群** | 快速成長、平台原生支援、許多博文 |
| **官方網站** | https://mermaid.js.org/ |

**優勢**:
- 最簡單的學習曲線
- GitHub/GitLab 原生支援
- Markdown 文件內建圖形
- 完全開源

**限制**:
- 複雜圖表支援有限
- 進階佈局控制較少

**最佳適用**: 喜歡 Markdown 工作流、需要快速分享的團隊

---

#### 4. LikeC4

| 屬性 | 說明 |
|------|------|
| **類型** | 靈活的 C4 啟發式建模語言 |
| **主要特性** | 靈活的 DSL（自定義標記法/層級）、VS Code 外掛、即時預覽、CLI 工具 |
| **支援層級** | C1-C4 全部支援，可自定義超出 C4 的層級 |
| **學習曲線** | 低中（啟發於 C4 但更靈活） |
| **授權** | 開源 (Apache 2.0) |
| **版本控制** | Git 原生、GitHub Actions 模板、CI 驗證工具 |
| **社群** | 新興、活躍的 GitHub 開發 |
| **官方網站** | https://likec4.dev/ |

**優勢**:
- 比標準 C4 更靈活
- VS Code 整合良好
- 現代化工具鏈
- 完全開源

**限制**:
- 新興工具，生產驗證有限
- 社群較小

**最佳適用**: 喜歡 C4 但需要更多靈活性的團隊

---

#### 5. IcePanel

| 屬性 | 說明 |
|------|------|
| **類型** | 瀏覽器互動協作 |
| **主要特性** | 即時協作、互動縮放、流程覆疊、標籤、雲端整合、可重用模型 |
| **支援層級** | C1、C2、C3（無 C4 代碼層） |
| **學習曲線** | 低（視覺拖放 UI） |
| **授權** | 商業（Freemium: 1-5 編輯器免費，Growth $40/編輯器/月，Scale $80/編輯器/月） |
| **版本控制** | 雲端基於（無直接 Git 整合）、導出圖片 |
| **社群** | 商業供應商、增長用戶群 |
| **官方網站** | https://icepanel.io/ |

**優勢**:
- 互動協作體驗
- 視覺拖放，易上手
- 即時預覽

**限制**:
- 需要訂閱費用
- 無版本控制
- 無 C4 代碼層級

**最佳適用**: 團隊協作、不需要版本控制的團隊

---

#### 6. Draw.io (diagrams.net)

| 屬性 | 說明 |
|------|------|
| **類型** | 視覺拖放工具 |
| **主要特性** | 視覺拖放、C4 形狀庫（需插件）、離線能力、廣泛導出選項 |
| **支援層級** | C1-C4 通過 C4 插件/形狀 |
| **學習曲線** | 低（熟悉 Visio 使用者） |
| **授權** | 開源 (AGPL for download, 線上免費) |
| **版本控制** | `.drawio` XML 格式（Git 友好）、可版本控制 |
| **社群** | 大通用圖形社群、多個 C4 庫貢獻 |
| **官方網站** | https://app.diagrams.net/ |

**優勢**:
- 完全開源
- 離線可用
- 可版本控制
- 功能全面

**限制**:
- C4 需要插件或手動形狀
- 無自動佈局

**最佳適用**: 喜歡視覺工具、需要離線工作的團隊

---

#### 7. Archi

| 屬性 | 說明 |
|------|------|
| **類型** | 企業架構建模 |
| **主要特性** | ArchiMate 建模、C4 視圖點、企業倉庫、影響分析、多用戶 |
| **支援層級** | C1-C3（C4 作為 ArchiMate 視圖點） |
| **學習曲線** | 中高（需要 ArchiMate 知識） |
| **授權** | 開源 (GPL) |
| **版本控制** | Git 通過 coArchi 插件、倉庫基於 |
| **社群** | 強企業架構社群、Open Group 標準 |
| **官方網站** | https://www.archimatetool.com/ |

**優勢**:
- 企業級功能
- 影響分析
- 倉庫管理

**限制**:
- 學習曲線陡峭
- 需要 ArchiMate 知識

**最佳適用**: 企業架構師、需要影響分析的團隊

---

### 工具比較總結表

| 工具 | 開源 | 學習曲線 | 版本控制 | 協作 | 推薦度 |
|------|------|----------|----------|------|--------|
| Structurizr | 部分 | 中 | ✅ | ❌ | ⭐⭐⭐⭐⭐ |
| PlantUML | ✅ | 低 | ✅ | ❌ | ⭐⭐⭐⭐ |
| Mermaid.js | ✅ | 低 | ✅ | ❌ | ⭐⭐⭐⭐ |
| LikeC4 | ✅ | 中 | ✅ | ❌ | ⭐⭐⭐ |
| IcePanel | ❌ | 低 | ❌ | ✅ | ⭐⭐⭐ |
| Draw.io | ✅ | 低 | ✅ | ❌ | ⭐⭐⭐ |
| Archi | ✅ | 高 | ⚠️ | ❌ | ⭐⭐ |

---

## 工具選擇指南

### 選擇決策樹

```mermaid
flowchart TD
    A[開始選擇工具] --> B{需要版本控制？}
    B -->|是 | C{需要拖放 UI？}
    B -->|否 | D{需要協作？}
    
    C -->|是 | E{需要雲端服務？}
    C -->|否 | F{喜歡文本？}
    
    E -->|是 | G[Structurizr Cloud]
    E -->|否 | H[Structurizr Self-Hosted]
    
    F -->|是 | I{需要簡單？}
    F -->|否 | J{需要靈活性？}
    
    I -->|是 | K[Mermaid.js]
    I -->|否 | L[PlantUML]
    
    J -->|是 | M[LikeC4]
    J -->|否 | N[Draw.io]
    
    D -->|是 | O[IcePanel]
    D -->|否 | P[回到 C]
```

### 場景推薦

| 使用場景 | 推薦工具 | 理由 |
|----------|----------|------|
| **個人專案** | Mermaid.js | 簡單、Markdown 內建 |
| **開源專案** | PlantUML / Mermaid.js | 開源、版本控制友好 |
| **企業團隊** | Structurizr | 專業、企業支援 |
| **快速原型** | Draw.io / IcePanel | 拖放、快速 |
| **CI/CD 整合** | PlantUML / Structurizr | 自動化生成 |
| **團隊協作** | IcePanel / Structurizr | 協作功能 |
| **離線工作** | Draw.io | 離線可用 |
| **學習 C4** | Structurizr / Draw.io | 官方推薦、視覺化好 |

### 學習資源

| 工具 | 官方文檔 | 視頻教程 | 書籍 |
|------|----------|----------|------|
| Structurizr | https://docs.structurizr.com/ | 官方 YouTube | C4 Model 官方書 |
| PlantUML | https://plantuml.com/ | 官方 YouTube | PlantUML 官方書 |
| Mermaid.js | https://mermaid.js.org/ | 官方 YouTube | - |
| IcePanel | https://docs.icepanel.io/ | 官方 YouTube | - |
| Draw.io | https://www.diagrams.net/help/ | 官方 YouTube | - |

---

## 參考資源

### 官方來源

- [C4 模型官方網站](https://c4model.com/) - Simon Brown 創建的主頁
- [C4 模型介紹](https://c4model.com/introduction) - 詳細介紹 C4 解決的問題和Approach
- [C4 模型抽象層](https://c4model.com/abstractions) - 核心抽象定義
- [C4 模型圖表](https://c4model.com/diagrams) - 完整圖表類型和範例
- [C4 模型 FAQ](https://c4model.com/faq) - 綜合 FAQ，涵蓋誤解和最佳實踐
- [C4 模型標記法](https://c4model.com/diagrams/notation) - 詳細標記法指南和最佳實踐

### 工具官方資源

- [Structurizr](https://structurizr.com/) - C4 官方參考實作
- [Structurizr 文檔](https://docs.structurizr.com/) - 完整使用指南
- [PlantUML](https://plantuml.com/) - 基於文本的圖形描述
- [Mermaid.js](https://mermaid.js.org/) - Markdown 內建圖形語言
- [LikeC4](https://likec4.dev/) - 靈活的 C4 啟發式工具
- [IcePanel](https://icepanel.io/) - 互動協作工具
- [Draw.io](https://app.diagrams.net/) - 視覺建模工具
- [Archi](https://www.archimatetool.com/) - 企業架構建模

### 第三方資源

- [InfoQ - C4 模型文章](https://www.infoq.com/articles/c4-architecture-model/) - 原始 InfoQ 文章
- [C4 模型工具比較](https://c4model.tools/) - 工具綜合比較
- [FreeCodeCamp - C4 模型教程](https://www.freecodecamp.org/news/how-to-create-software-architecture-diagrams-using-the-c4-model/)
- [C4-PlantUML](https://github.com/zhamour/c4-plantuml) - PlantUML C4 庫
- [C4 Draw.io](https://github.com/tobiashochguertel/c4-draw.io) - Draw.io C4 形狀

### 社群資源

- [r/c4model](https://www.reddit.com/r/c4model/) - Reddit 社群
- [C4 Model GitHub](https://github.com/topics/c4-model) - GitHub 主題
- [C4 Model Slack](https://c4model.com/slack) - 官方 Slack 群組
- [C4 Model Twitter](https://twitter.com/c4model) - 官方 Twitter

---

## 總結與建議

### 核心觀點

1. **C4 模型是溝通工具，不是設計流程** - 它幫助團隊更好地溝通架構，但不強制特定的設計方法

2. **選擇合適的工具取決於團隊需求** - 版本控制、協作、易用性等因素應權衡考慮

3. **從 Context 和 Container 層開始** - 這兩個層級對大多數團隊已足夠，避免過度複雜化

4. **保持一致性** - 無論使用什麼工具，保持標記法和術語的一致性最重要

### 推薦實踐

- **小型專案/個人**: Mermaid.js 或 Draw.io
- **開源專案**: PlantUML 或 Mermaid.js
- **企業團隊**: Structurizr
- **需要協作**: IcePanel 或 Structurizr Cloud
- **需要版本控制**: 任何 Code-First 工具（Structurizr、PlantUML、Mermaid）

### 下一步

1. 根據團隊需求選擇合適的工具
2. 學習 C4 模型的基礎概念
3. 創建簡單的 Context 和 Container 圖
4. 逐步擴展到 Component 層（如需要）
5. 建立團隊的標記法約定和最佳實踐

---

*最後更新：2026-12-09*  
*數據來源：基於多源研究整合，包括 c4model.com 官方文檔、InfoQ 文章、工具官方文檔*
