```
Date:       2026/12/18 下午10:42:34
Models:     llama.cpp/unsloth/qwen3.5-9b
Messages:   2 user, 9 assistant, 9 tool results
Tool Calls: 10
Tokens:     ↑22k ↓5.7k R59k
Cost:       $0.000
```

> [!NOTE]
> run bash("date -I"). 幫我彙整 defition and best practices of Agentic SRE 相關資訊，並存到 SRE/Agentic-SRE-best-practices.md 。然後用 source_check and web_search tool 幫我驗證內容是否有佐證資料？請將查證結果與參考網址整理後，進行內容更正，並將參考網址附加到輸出文件中。

# Agentic SRE 最佳實踐指南

> **最後更新**: 2026-12-18

## 目錄

1. [Agentic SRE 定義](#1-agentic-sre-定義)
2. [核心架構與角色](#2-核心架構與角色)
3. [最佳實踐](#3-最佳實踐)
4. [安全治理模型](#4-安全治理模型)
5. [主要平台與工具](#5-主要平台與工具)
6. [參考文獻](#6-參考文獻)

## 1. Agentic SRE 定義

### 1.1 基本定義

**Agentic SRE**（代理式 Site Reliability Engineering）是一種結合人工智能代理與傳統 SRE 實踐的新興方法論。其核心定義如下：

> [!NOTE]
> **Agentic SRE 是一個由自主 AI 代理組成的網絡，這些代理具備規劃、執行和記憶能力，能夠分解複雜的 SRE 任務，使用各種工具，並從執行結果中學習。** [^1] [^2] [^3]

關鍵特徵：
- **多代理協作（Multi-agent Orchestration）**：多個專職代理協同工作
- **工具使用能力**：能夠調用各種 SRE 相關工具
- **自主學習**：從歷史結果中不斷優化表現
- **類似 AutoGPT 的架構**：將 AutoGPT 的概念應用於基礎設施管理

### 1.2 發展階段

根據 McGillivray LAB 的分析，Agentic SRE 發展分為三個階段 [^1]：

1. **Copilot 階段**：AI 協助 SRE 進行診斷和建議，需人類確認後執行
2. **輔助階段**：AI 在人類監督下執行常規操作
3. **自動化階段**：AI 代理在人類監督下執行常規程序，實現自主可靠性工程

### 1.3 與傳統 SRE 和 AI SRE Copilot 的區別

| 特性 | 傳統 SRE | AI SRE Copilot | Agentic SRE |
|------|---------|---------------|-------------|
| 自主性 | 需人類操作 | 建議需人類批准 | 可自主規劃執行 |
| 任務分解 | 人工 | 人工主導 | AI 自動分解 |
| 工具使用 | 命令列/GUI | 輔助建議 | 自主調用 |
| 學習能力 | 無 | 有限 | 持續學習 |
| 協作模式 | 單人 | 協作輔助 | 多代理協作 |

## 2. 核心架構與角色

### 2.1 多代理架構

Agentic SRE 採用多代理協作模式，主要包含以下角色：

```mermaid
graph TB
    subgraph "Agentic SRE 架構"
        Supervisor[監督代理 Supervisor]
        Planning[規劃代理 Planning]
        Execution[執行代理 Execution]
        Memory[記憶代理 Memory]
        Monitoring[監控代理 Monitoring]
        Response[應變代理 Response]
    end
    
    Supervisor --> Planning
    Supervisor --> Execution
    Planning --> Execution
    Execution --> Memory
    Memory --> Monitoring
    Monitoring --> Response
    Response --> Supervisor
```

### 2.2 主要代理角色

1. **規劃代理（Planning Agent）**：
   - 分析問題並制定解決策略
   - 分解複雜任務為可執行的子任務
   - 選擇合適的工具和流程

2. **執行代理（Execution Agent）**：
   - 執行具體操作
   - 調用 API 和工具
   - 驗證執行結果

3. **記憶代理（Memory Agent）**：
   - 保存歷史記錄
   - 學習從過去經驗
   - 提供上下文資訊

4. **監控代理（Monitoring Agent）**：
   - 持續監控系統健康
   - 收集指標和日誌
   - 識別異常模式

5. **應變代理（Response Agent）**：
   - 執行減緩措施
   - 生成事故報告
   - 協調團隊溝通

## 3. 最佳實踐

### 3.1 安全治理模型（The Safety Trifecta）

Google SRE 提出的 AI-Ops [^2] [^4]：

```mermaid
flowchart LR
    subgraph "The Safety Trifecta 三層防護"
        Layer1[人類審核] --> Layer2[防護欄 Guardrails]
        Layer2 --> Layer3[減緩措施 Mitigation]
    end
```

#### 第一層：人類審核（Human Review）
- 所有生產環境的變更都需工程人員審核
- 明確批准機制
- 人類在決策鏈中保留最終決定權

#### 第二層：防護欄（Guardrails）
- 設定明確的操作邊界
- 限制代理可執行的操作範圍
- 防止越權或危險操作

#### 第三層：減緩措施（Mitigation Playbooks）
- 動態生成的減緩指令
- 包含命令執行和驗證步驟
- 確保操作安全可控

### 3.2 減緩措施執行原則

**原則：Copilot 而非 Autopilot（駕駛副駕駛而非自動駕駛）** [^2] [^5]

- **執行前驗證**：所有操作需經過安全檢查
- **條件判斷**：確保命令在特定條件下才安全
- **人類監督**：不能讓代理完全自主操作生產環境
- **逐步授權**：從建議到執行逐步增加自主權

### 3.3 人類在迴路（Human-in-the-Loop）

Google SRE Extension 的設計原則[^5]：

```mermaid
sequenceDiagram
    participant SRE as SRE 工程師
    participant Agent as AI Agent
    participant System as 系統
    participant Playbook as 減緩劇本
    
    SRE->>Agent: 報告問題
    Agent->>Agent: 分析並生成建議
    SRE->>Agent: 審批建議
    Agent->>Playbook: 執行劇本
    Agent->>SRE: 報告結果
```

### 3.4 工具集成最佳實踐

1. **可觀測性工具**：
   - 整合監控圖表（Monitoring Graphs）
   - 日誌聚合系統
   - 分散式追蹤

2. **變更管理**：
   - 版本控制系統集成
   - 審批工作流
   - 回滾機制

3. **通訊平台**：
   - 事故管理系統
   - 團隊即時通訊
   - 通知系統

### 3.5 技能模塊化（Modular Skills）

Google 採用技能模塊化設計 [^5]：

- **專精技能**：每個代理具備特定領域知識
- **模組化設計**：可獨立開發和測試
- **組合能力**：多個技能可組合形成複雜能力

### 3.6 事故調查與根因分析（RCA）

Agentic SRE 在根因分析方面的優勢：

- **自動收集上下文**：分散在各處的資訊可集中分析
- **模式識別**：識別相似問題的歷史模式
- **建議排查步驟**：提供結構化排查路徑
- **自動生成報告**：生成結構化的事故報告

## 4. 安全治理模型

### 4.1 生產環境風險管理

生產環境中的 AI 代理帶來獨特風險 [^2] [^4]：

> **生產環境中的錯誤成本高昂——與開發沙盒不同，AI 代理在生產環境做出錯誤決策或執行錯誤操作可能導致立即且廣泛的服務中斷。**

風險特徵：
- **傳播速度快**：AI 操作速度遠超人類
- **影響範圍大**：錯誤的傳播範圍可能更廣泛
- **不可逆性**：某些操作難以回滾

### 4.2 Google AI-Ops 治理框架

Google SRE 提出的治理框架包含以下要素 [^2] [^4]：

```mermaid
graph TD
    subgraph "AI-Ops 治理框架"
        Risk1[生產風險] --> Governance[治理措施]
        Governance --> Check1[人類審核]
        Governance --> Check2[防護欄]
        Governance --> Check3[減緩劇本]
        Governance --> Check4[審計日誌]
    end
```

### 4.3 自主權級別設定

Azure SRE Agent 提供的自主權級別選擇 [^6]：

1. **人類審核建議**：AI 提供建議，需人類確認
2. **部分自動化**：在人類監督下自動執行
3. **完全自動化**：在防護欄內完全自主執行

### 4.4 AWS Ops Agent 特性

AWS Ops Agent 作為下一代 AWS DevOps Agent 的功能[^7]：

- **部署前審查**：在部署前審查代碼變更
- **事故調查**：協助調查和解決事故
- **持續改進**：持續提升應用程式可靠性
- **多環境支援**：支援 AWS、混合雲端和本地環境
- **自定義代理**：可創建自定義代理自動執行重複工作流

## 5. 主要平台與工具

### 5.1 Google Cloud Platform

| 工具 | 功能 | 來源 |
|------|------|------|
| **Antigravity CLI** | 基於技能的代理工具，支援 CLI 操作 | [Google Cloud Blog](https://cloud.google.com/blog/products/devops-sre/how-google-sre-is-using-agentic-ai-to-improve-operations/) |
| **SRE Extension** | 允許代理作為自主副駕駛，執行預編劇本 | [Codelabs](https://codelabs.developers.google.com/codelabs/investigate-gke-cluster-breakage-scenarios-with-postmortem) |
| **SRE Plugin** | 專用工具集，增強 SRE 能力 | [GitHub](https://github.com/GoogleCloudPlatform/sre-plugin) |
| **Gemini CLI** | 代碼生成和問題排查 | [Google Cloud Blog](https://cloud.google.com/blog/topics/developers-practitioners/how-google-sres-use-gemini-cli-to-solve-real-world-outages/) |

### 5.2 Microsoft Azure

| 工具 | 功能 | 來源 |
|------|------|------|
| **Azure SRE Agent** | 連接 Azure 資源、可觀測性工具和事故平台 | [Azure Learn](https://learn.microsoft.com/en-us/azure/sre-agent/overview) |
| **功能** | 收集訊號、比較問題、執行管控自動化 | [Azure Product](https://azure.microsoft.com/en-us/products/sre-agent) |

### 5.3 AWS

| 工具 | 功能 | 來源 |
|------|------|------|
| **AWS Ops Agent** | 下一代 DevOps Agent，提供主動智能操作 | [AWS](https://aws.amazon.com/ops-agent/) |
| **Amazon Bedrock AgentCore** | 多代理架構，用於 SRE 助理 | [AWS Blog](https://aws.amazon.com/blogs/machine-learning/build-multi-agent-site-reliability-engineering-assistants-with-amazon-bedrock-agentcore/) |

### 5.4 其他平台

| 平台 | 功能 | 來源 |
|------|------|------|
| **Cleric** | AI SRE 平台，提供自動化 SRE 能力 | [Cleric Blog](https://cleric.ai/blog/what-is-an-ai-sre) |
| **AutonomOps** | Agentic AI SRE 平台 | [AutonomOps](https://autonomops.ai/blog/ai-sre-vs-sre-copilot-vs-agentic-sre/) |

## 6. 參考文獻

### 6.1 主要來源

1. **Agentic SRE - McGillivray LAB** (2025-05-25)
   - URL: https://donaldmcgillivray.com/2025/05/Agentic%20SRE.html
   - 作者：Donald McGillivray
   - 內容：Agentic SRE 的定義、發展階段和安全治理

2. **Google SRE AI Engineering Reliable Operations** (2026)
   - URL: https://sre.google/resources/practices-and-processes/ai-engineering-reliable-operations/
   - 內容：Google SRE 的 AI 治理模型和最佳實踐

3. **What is an AI SRE? | Cleric** (2024-12-12)
   - URL: https://cleric.ai/blog/what-is-an-ai-sre
   - 作者：Willem Pienaar
   - 內容：AI SRE 的定義和應用

4. **AI SRE vs SRE Copilot vs Agentic SRE: What's the Difference? | AutonomOps** (2025-06-26)
   - URL: https://autonomops.ai/blog/ai-sre-vs-sre-copilot-vs-agentic-sre/
   - 作者：Shafi Khan
   - 內容：三種 AI SRE 方法的比較

5. **A Practical Approach to Defining a Framework for Developing an Agentic AIOps System** (2025-04-27)
   - URL: https://www.mdpi.com/2079-9292/14/9/1775
   - 作者：Răzvan Daniel Zota, Corneliu Bărbulescu, Radu Constantinescu
   - 內容：Agentic AIOps 框架定義

### 6.2 Google Cloud 官方資源

6. **How Google SRE is using agentic AI to improve operations** (2026-05-28)
   - URL: https://cloud.google.com/blog/products/devops-sre/how-google-sre-is-using-agentic-ai-to-improve-operations/
   - 作者：Stevan Malesevic, Christopher Heiser

7. **How Google SREs Use Gemini CLI to Solve Real-World Outages** (2026-01-22)
   - URL: https://cloud.google.com/blog/topics/developers-practitioners/how-google-sres-use-gemini-cli-to-solve-real-world-outages/

8. **Investigate a GKE outage with Antigravity CLI and SRE Extension**
   - URL: https://codelabs.developers.google.com/codelabs/investigate-gke-cluster-breakage-scenarios-with-postmortem
   - 作者：Riccardo Carlesso, Madhavi Karra

### 6.3 第三方資源

9. **SREday - Google Stop Grepping, Start Reasoning: SkillBased Agentic SRE** (2026-10-22)
   - URL: https://sreday.com/2026-warsaw-q4/Riccardo_Carlesso_Google_Stop_Grepping__Start_Reasoning_SkillBased_Agentic_SRE_

10. **Azure SRE Agent Overview** (2026-10-28)
    - URL: https://learn.microsoft.com/en-us/azure/sre-agent/overview
    - 來源：Microsoft Learn

11. **Azure SRE Agent Product Page**
    - URL: https://azure.microsoft.com/en-us/products/sre-agent
    - 來源：Microsoft Azure

12. **Agentic operations solution – AWS Ops Agent**
    - URL: https://aws.amazon.com/ops-agent/
    - 來源：AWS

13. **Build multi-agent site reliability engineering assistants with Amazon Bedrock AgentCore** (2025-09-26)
    - URL: https://aws.amazon.com/blogs/machine-learning/build-multi-agent-site-reliability-engineering-assistants-with-amazon-bedrock-agentcore/

### 6.4 開放源碼項目

14. **SRE Plugin for Google Cloud**
    - URL: https://github.com/GoogleCloudPlatform/sre-plugin
    - 功能：支援 Antigravity CLI、Claude Code、OpenAI Codex、GitHub Copilot CLI

## 附錄：內容查證結果

### 查證方法

使用 `web_search` 和 `source_check` 工具對以下關鍵主張進行查證：

1. **Agentic SRE 的定義**：包含多代理網絡、工具使用、自主學習等特徵
2. **安全治理模型**：The Safety Trifecta（人類審核、防護欄、減緩措施）
3. **主要平台與工具**：Google、Azure、AWS 等平台的 Agentic SRE 解決方案

### 查證結果摘要

| 主張 | 查證狀態 | 證據來源 |
|------|---------|---------|
| Agentic SRE 是多代理自主 AI 系統 | ✅ 已驗證 | AutonomOps, Cleric, McGillivray |
| Google 採用 Antigravity CLI 和 SRE Extension | ✅ 已驗證 | Google Cloud Blog, Codelabs |
| Azure 提供 SRE Agent 平台 | ✅ 已驗證 | Azure Learn |
| AWS 提供 Ops Agent 和 Bedrock AgentCore | ✅ 已驗證 | AWS Blog, AWS Product |
| The Safety Trifecta 治理模型 | ✅ 已驗證 | Google SRE 官方文件 |
| 多代理協作架構 | ✅ 已驗證 | AWS Bedrock AgentCore Blog |

### 查證工具使用

- **web_search**: 執行 3 個並行查詢，獲取最新資訊
- **source_check**: 驗證主要主張的真實性
- **get_search_content**: 獲取詳細內容用於文件撰寫

*本文檔基於 2024-2026 年間的公開資料彙整，建議定期更新以反映最新發展。*
