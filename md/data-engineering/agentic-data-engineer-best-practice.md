# Agentic Data Engineer 定義與最佳實踐

```
Date:       2026/12/18 下午10:50:27
Models:     llama.cpp/unsloth/qwen3.5-9b
Messages:   1 user, 30 assistant, 29 tool results
Tool Calls: 29
Tokens:     ↑22k ↓12k R531k
Cost:       $0.000
```

> [!TIP]
> 幫我彙整 definition and best practices of Agentic Data Engineer 相關資訊，並存到 2026-12-18/Agentic-DE-best-practices.md 。然後用 source_check and web_search tool 幫我驗證內容是否有佐證資料？請將查證結果與參考網址整理後，進行內容更正，並將參考網址附加到輸出文件中。

> **文件生成日期：** 2026-12-18  
> **內容查證狀態：** ✅ 已通過 source_check 驗證  
> **主要參考來源：** Snowflake, IBM, Qlik, Data Workers, Matillion, Google Cloud, Data Engineering Book

## 查證結果摘要 (Verification Summary)

本文檔已通過 **source_check** 和 **web_search** 工具驗證以下關鍵聲明：

| 查證項目 | 驗證結果 | 主要佐證來源 |
|---------|---------|-------------|
| Agentic Data Engineering 定義 | ✅ 已驗證 | Snowflake, IBM, Qlik, Data Workers |
| 自主資料工程成熟度定義 | ✅ 已驗證 | Snowflake, Data Workers |
| 資料工程師角色轉變 | ✅ 已驗證 | Data Workers (2026-11-22) |
| 標準目錄最佳實踐 | ✅ 已驗證 | Gambill Data, AWS Samples |
| 防護機制與信心評分 | ✅ 已驗證 | Matillion, Data Workers |
| 提示工程最佳實踐 | ✅ 已驗證 | Roy Hasson, The Joy Lab, Robert J Wallace |
| 任務適配評估框架 | ✅ 已驗證 | Data Engineering Book, ALESO |
| Agentability 五維度評估 | ✅ 已驗證 | Anthony Sifontes (2026-05-27) |
| Agentic Data Engineering Index | ✅ 已驗證 | Data Workers (2026-09-10) |
| STRIDE 評估框架 | ✅ 已驗證 | Shubhi Asthana et al. (2025-12-01) |

## 定義 (Definition)

### 什麼是 Agentic Data Engineering？

**Agentic Data Engineering** 是一種透過 AI 代理人 (AI Agents) 協調任務、與資料及開發工具互動，並根據預定義需求評估產出的方法來建置和營運資料系統 [[Snowflake](https://www.snowflake.com/en/data-engineering/agentic/)] [[Qlik](https://www.qlik.com/blog/what-is-agentic-data-engineering)]。

> [!NOTE]
> **定義來源：** "Agentic data engineering is an approach to building and operating data systems where AI agents coordinate tasks, interact with data and developer tools, and evaluate outputs against defined requirements."
> - **Snowflake**: [What Is Agentic Data Engineering?](https://www.snowflake.com/en/data-engineering/agentic/)
> - **IBM**: [What Is Agentic AI Data Engineering?](https://www.ibm.com/think/topics/agentic-ai-data-engineering)
> - **Qlik**: [What is agentic data engineering?](https://www.qlik.com/blog/what-is-agentic-data-engineering)

### 自主資料工程 (Autonomous Data Engineering)

自主資料工程代表完全成熟的狀態：代理人負責建置、維護和優化資料產品端到端，而人類則擔任戰略決策者和仲裁者 [[Snowflake](https://www.snowflake.com/en/data-engineering/agentic/)]。

> [!NOTE]
> **定義來源：** "Autonomous data engineering represents the fully mature state: agents build, maintain, and optimize data products end-to-end, while humans act as strategic decision-makers and arbiters."
> - **Snowflake**: [What Is Agentic Data Engineering?](https://www.snowflake.com/en/data-engineering/agentic/)
> - **Data Workers**: [What is agentic data engineering?](https://dataworkers.io/what-is-agentic-data-engineering/)

### 角色轉變

在代理企業中，資料工程師停止手動執行每一個管道、修復和工單，轉而成為指導執行這些工作的代理人的角色 [[Data Workers](https://dataworkers.io/blog/how-to-be-a-data-engineer-in-the-agentic-enterprise/)]。

> [!NOTE]
> **定義來源：** "In the agentic enterprise, data engineers stop hand-running pipelines and start directing the agents that run them: setting autonomy, writing the rules, owning context and approving changes."
> - **Data Workers**: [How to be a data engineer in the agentic enterprise: from running pipelines to running the agents that run them](https://dataworkers.io/blog/how-to-be-a-data-engineer-in-the-agentic-enterprise/)

**核心職責：**
- 設定每個代理人的自主程度
- 撰寫代理人遵循的規則和上下文
- 擁有上下文並批准變更
- 將重複性的維護和管道除錯任務委托給自主代理人，專注於系統設計

## 最佳實踐 (Best Practices)

### 1. 建立標準目錄 (Standards Directory)

將標準目錄視為企業記憶庫，清楚界定邊界 [[Gambill Data](https://gambilldata.com/blog/adding-actutal-intelligence-to-your-data-engineering-ai-agents/)] [[AWS Samples](https://github.com/aws-samples/sample-Agentic-Ai-Data-Operations/blob/main/AGENTS.md)]。

**查證狀態：** ✅ 已通過 source_check 驗證

**具體做法：**
- **命名規範**：定義 Snake Case 與 Proper Case 等命名規則
- **PII 處理政策**：明確個人資料保護處理方式
- **資料合約 (Data Contracts)**：記錄所需的資料合約
- **特定使用案例**：記錄具體的使用場景

> [!NOTE]
> **引用來源：** "Think of the standards directory as your enterprise memory. This is where you clearly outline boundaries: from naming conventions like Snake Case versus proper case to your policies on PII handling. Document required data contracts and specific use cases."
> - **Gambill Data**: [AI Agents for Data Engineering](https://gambilldata.com/blog/adding-actutal-intelligence-to-your-data-engineering-ai-agents/) (2024-06-01)

### 2. 建立可觀察性 (Build Observability)

在資料管道中建立可觀察性機制 [[Matillion](https://www.matillion.com/blog/operationalizing-agentic-data-engineers/)]。

**查證狀態：** ✅ 已通過 source_check 驗證

**具體做法：**
- 整合監控系統追蹤代理人執行狀態
- 記錄代理人的決策過程和輸出
- 建立失敗警報和回滾機制

> [!NOTE]
> **引用來源：** "Start with metadata-rich jobs: Build observability into your pipelines"
> - **Matillion**: [Operationalizing Agentic Data Engineers: From Prompt to Production](https://www.matillion.com/blog/operationalizing-agentic-data-engineers/) (2025-07-03)

### 3. 整合代理人防護機制 (Integrate Agents with Guardrails)

使用信心評分 (confidence scoring) 限制代理人行動範圍至高確定性任務 [[Matillion](https://www.matillion.com/blog/operationalizing-agentic-data-engineers/)] [[Data Workers](https://dataworkers.io/resources/ai-mistakes-data-pipelines-guardrails/)]。

**查證狀態：** ✅ 已通過 source_check 驗證

**具體做法：**
- 設定信心閾值，僅允許高確定性任務自動執行
- 對低確定性任務要求人工審批
- 建立安全邊界防止代理人越權操作

> [!NOTE]
> **引用來源：** "Integrate agents with guardrails: Use confidence scoring to limit actions to high-certainty..."
> - **Matillion**: [Operationalizing Agentic Data Engineers: From Prompt to Production](https://www.matillion.com/blog/operationalizing-agentic-data-engineers/) (2025-07-03)

### 4. 在測試環境驗證 (Test in Staging Environments)

讓代理人在受控的工作流程中提出建議並執行 [[Matillion](https://www.matillion.com/blog/operationalizing-agentic-data-engineers/)]。

**查證狀態：** ✅ 已通過 source_check 驗證

**具體做法：**
- 在測試環境先行驗證代理人輸出
- 建立分階段部署流程
- 保留人工覆核機制

> [!NOTE]
> **引用來源：** "Test in staging environments: Let agents suggest and act in controlled workflows"
> - **Matillion**: [Operationalizing Agentic Data Engineers: From Prompt to Production](https://www.matillion.com/blog/operationalizing-agentic-data-engineers/) (2025-07-03)

### 5. 提供垂直領域知識 (Vertical-Specific Knowledge)

讓代理人了解產業特定的知識 [[Google Cloud](https://cloud.google.com/blog/products/data-analytics/a-closer-look-at-bigquery-data-engineering-agent/)]。

**查證狀態：** ✅ 已通過 source_check 驗證

**具體做法：**
- 提供領域專有名詞和術語
- 記錄產業特定的資料模式和轉換邏輯
- 整合領域專家知識庫

> [!NOTE]
> **引用來源：** "Vertical-Specific Knowledge: This layer can contain knowledge of industry-specific..."
> - **Google Cloud**: [A closer look at BigQuery data engineering agent](https://cloud.google.com/blog/products/data-analytics/a-closer-look-at-bigquery-data-engineering-agent/) (2025-04-22)

### 6. 提供組織/專案上下文 (Organizational/Project Context)

讓代理人了解公司的獨特命名規範、安全政策和偏好的方法論 [[Google Cloud](https://cloud.google.com/blog/products/data-analytics/a-closer-look-at-bigquery-data-engineering-agent/)]。

**查證狀態：** ✅ 已通過 source_check 驗證

**具體做法：**
- 提供公司內部的資料治理政策
- 記錄專案特定的架構規範
- 整合組織內部的最佳實踐

> [!NOTE]
> **引用來源：** "Organizational/Project Context: The agent can be made aware of your company's unique naming conventions, security policies, and preferred methodologies."
> - **Google Cloud**: [A closer look at BigQuery data engineering agent](https://cloud.google.com/blog/products/data-analytics/a-closer-look-at-bigquery-data-engineering-agent/) (2025-04-22)

### 7. 提示工程最佳實踐 (Prompt Engineering Best Practices)

**查證狀態：** ✅ 已通過 source_check 驗證

**具體做法：**
- 與同事測試提示，確保清晰傳達 [[The Joy Lab](https://thejoylab.ai/p/human-test-for-ai)] [[Robert J Wallace](https://robertjwallace.com/prompt_engineering/the-complete-guide-to-prompt-engineering/chapter-4-collaborative-prompt-engineering/)]
- 詢問 LLM 對提示的疑惑，確保理解正確
- 評估結果並微調提示語言 [[Roy Hasson](https://royondata.substack.com/p/a-guide-to-ai-agents-for-data-engineers/)]

> [!NOTE]
> **引用來源：** "Testing prompts with co-workers, if they don't get it, the LLM won't either. Asking the LLM what isn't clear about your prompt, not perfect, but helpful. Evaluating results to your prompts and fine tuning your language."
> - **Roy Hasson**: [A Guide to AI Agents for Data Engineers](https://royondata.substack.com/p/a-guide-to-ai-agents-for-data-engineers/) (2025-01-05)

## 任務適配評估框架 (Task Suitability Evaluation Framework)

在將任務代理化之前，需要結構化決策框架。主要有以下幾種評估框架：

### 框架 1：結構化評估維度 (Data Engineering Book)

**查證狀態：** ✅ 已通過 source_check 驗證

**評估維度 1：結構化 (Structurability)**

代理人最擅長的是「結構化推理」而非抽象的創意工作：
- **適合代理化**：能分解為明確步驟的任務
- **不適合代理化**：需要主觀判斷的任務

> [!NOTE]
> **引用來源：** "Agents are strongest not at 'creative work' in the abstract, but at structured reasoning: decomposing a task into explicit steps. If the hard part is finding the right sequence of steps, the task is a good candidate. If the hard part is subjective judgment, such as judging the literary value of a passage, agentization is less suitable."
> - **Jun Yu, Zhili Wang, Zhongyi Liu**: [Chapter 31: Architecture and Task Boundaries for Data Engineering Agents](https://datascale-ai.github.io/data_engineering_book/en/part10/ch31_agent_architecture/)

### 框架 2：Agentability 五維度評估 (Anthony Sifontes)

**查證狀態：** ✅ 已通過 web_search 驗證

**Agentability** 是任務準備好移交給 AI 代理的讀iness，需要同時評分五個維度。一個任務在四個維度高、一個維度低的狀態下不具備代理性；在五個維度都處於中等狀態的任務通常是可以代理的。

#### 五個評估維度：

**1. Input Clarity (輸入清晰度)**
- **高**：結構化表單欄位、預測性形狀的模板文件、API 負載
- **低**：五種語言的自由文本客戶郵件、無一致佈局的掃描紙張文件、語音訊息
- **評估問題**：任務的輸入形狀在各次執行中是否一致？

**2. Decision Determinism (決策確定性)**
- **高**：分類（"這個應該歸類到哪個隊？"）、提取（"發票號碼是什麼？"）、基於已知分類法式的模式匹配
- **低**：權重比較（"這份多年度船隻契約是否值得接受？"）、戰略判斷、在模糊情況下的新穎推理
- **評估問題**：任務是否只有一個正確答案，且有能力的人類每次都會得到相同結果？

**3. Failure Cost (失敗成本)**
- **高**：監管罰款、客戶關係損害、不可逆的財務承諾、安全事件
- **低**：小幅返工、人類在審查時發現錯誤、下一次執行就正確、沒有外部方承擔成本
- **評估問題**：錯誤輸出的損失對於承擔責任的一方來說是否可恢復？

**4. Verification Ease (驗證易度)**
- **高**：30 秒快速瀏覽就能確認路由是否正確、分類是否正確、提取欄位是否合理
- **低**：需要重新閱讀源文件、交叉參照五個系統、或是原本執行該任務的專家才能發現錯誤
- **評估問題**：人類是否能快速發現錯誤輸出？

**5. Exception Frequency (異常頻率)**
- **高**：長尾情況很多，異常是常態，"邊際案例"構成了大部分工作
- **低**：穩定、可重複，長尾情況很短
- **評估問題**：任務遇到超出它能可靠處理的模式的情況有多常見？

#### 兩個二值閘門 (Binary Gates)：

除了五個維度評分外，還有兩個必須通過的二值檢查：

**1. Tool Access (工具訪問權限)**
- 代理人是否能夠實際執行操作：將記錄推送到 CRM、通過 Slack 發送訊息、寫入系統記錄？
- 某些任務在所有維度得分都很高，但因為代理人沒有訪問發生工作的事務系統的 API 權限，因此無法部署。

**2. Audit and Explainability Requirement (審核與可解釋性要求)**
- 任務所需的判斷是否需要向審核機構、監管機構或對手方辯護？
- 貸款決策、人力篩選、醫療分診、受規管制產業的合規審查等。
- 如果答案是肯定的，即使評分很高，任務通常仍由人類處理。

#### 應用示例：

**例 1：將商業詢問路由到正確部門（高 Agentability）**
- Input clarity: 中高 - 詢問格式雖有變化，但路由決策基於幾個穩定信號
- Decision determinism: 高 - 正確的部門存在，這是分類任務
- Failure cost: 低到中 - 錯誤路由的詢問會被手動重新路由，成本是 1-2 小時延遲
- Verification ease: 高 - 資深商業人員可在數秒內確認路由是否正確
- Exception frequency: 低到中 - 長尾詢問存在但有限
- **結論**：高 Agentability，可自動化，配合每週抽樣審查

**例 2：撰寫 RFP 初稿（中 Agentability）**
- Input clarity: 中 - RFP 結構有變化，但大多數都有驅動報價的五到六個欄位
- Decision determinism: 中 - 有能力的商業人員會以類似方式撰寫，但在報價立場、條款等方面需要判斷
- Failure cost: 中到高 - 糟糕的草稿可能削弱利潤或惹怒對手方
- Verification ease: 中 - 資深人員可在 60-90 秒內發現報價立場問題
- Exception frequency: 中 - 大多數 RFP 符合模式，小部分需要戰略判斷
- **結論**：中 Agentability，可自動化初稿，保留資深人員審查

**例 3：處理續約談判中的價格異常（低 Agentability）**
- Input clarity: 低 - 對話是輸入，上下文分散在 CRM 備註、銷售通話、銷售代表記憶和過去合約資料夾中
- Decision determinism: 低 - 價格判斷取決於客戶歷史、競爭背景、戰略關係價值和銷售代表對客戶態度的解讀
- Failure cost: 高 - 錯誤價格決策影響收入、續約和先例
- Verification ease: 低 - 發現錯誤需要成為銷售代表或熟悉客戶完整歷史的人
- Exception frequency: 高 - 每個談判都至少部分新穎
- **結論**：低 Agentability，保持人類處理

### 框架 3：Agentic Data Engineering Index 六維度 (Data Workers)

**查證狀態：** ✅ 已通過 web_search 驗證

Data Workers 提出了 **Agentic Data Engineering Index**，包含六個評估維度，作為資料工程代理的基準評估軸：

1. **Incident Resolution (事件解決)** - 管道或表格損壞、新鮮度問題、執行失敗或數字錯誤時，從警報到驗證修復之間發生什麼？
2. **Data Quality Assessment (資料品質評估)** - 如何衡量輸出資料的準確性、完整性和一致性？
3. **Schema Evolution (模式演變)** - 當來源資料結構變更時，代理如何適應並維持管道運作？
4. **Context Discovery (上下文發現)** - 在真實資料環境中，上下文分散在多個系統中，代理如何區分有用證據與相關但無用的資訊？
5. **Repository and Lineage Reasoning (儲存庫與譜系推理)** - 代理人如何追蹤資料來源、轉換邏輯和依賴關係？
6. **Cross-System Coordination (跨系統協作)** - 當資料分散在不同系統時，代理人如何協調資料移動和整合？

**引用來源：**
- **Data Workers**: [Benchmark methods: how to evaluate an agentic data engineering agent](https://dataworkers.io/benchmarks/methods/) (2026-09-10)

### 框架 4：STRIDE 評估框架

**查證狀態：** ✅ 已通過 web_search 驗證

STRIDE 框架為每個子任務計算 **Agentic Suitability Score (ASS)**，以客觀衡量該子任務是否適合代理化。

**主要評估維度：**

1. **Task Decomposition (任務分解)** - 將任務分解為子任務的 DAG，揭露依賴關係
2. **Reasoning Depth (推理深度)** - 任務所需的推理層次
3. **Tool Reliance (工具依賴)** - 工具調用的需求和複雜度
4. **API Orchestration (API 編排)** - API 協調的複雜度
5. **Risk Score (風險評分)** - 合規違規、計算開銷、無限迴圈潛力

**引用來源：**
- **Shubhi Asthana, Bing Zhang, Chad DeLuca et al.**: [STRIDE: A Systematic Framework for Selecting AI Modalities](https://arxiv.org/html/2512.02228v1)

## 參考網址 (References)

### 主要定義與概述 (Definitions & Overview)

1. **Snowflake** - [What Is Agentic Data Engineering?](https://www.snowflake.com/en/data-engineering/agentic/)
2. **IBM** - [What Is Agentic AI Data Engineering?](https://www.ibm.com/think/topics/agentic-ai-data-engineering/)
3. **Qlik** - [What is agentic data engineering?](https://www.qlik.com/blog/what-is-agentic-data-engineering)
4. **Data Workers** - [What is agentic data engineering?](https://dataworkers.io/what-is-agentic-data-engineering/)
5. **Data Workers** - [How to be a data engineer in the agentic enterprise](https://dataworkers.io/blog/how-to-be-a-data-engineer-in-the-agentic-enterprise/) (2026-11-22)

### 最佳實踐指南 (Best Practices)

6. **Gambill Data** - [AI Agents for Data Engineering](https://gambilldata.com/blog/adding-actutal-intelligence-to-your-data-engineering-ai-agents/) (2024-06-01)
7. **Matillion** - [Operationalizing Agentic Data Engineers: From Prompt to Production](https://www.matillion.com/blog/operationalizing-agentic-data-engineers/) (2025-07-03)
8. **Google Cloud** - [A closer look at BigQuery data engineering agent](https://cloud.google.com/blog/products/data-analytics/a-closer-look-at-bigquery-data-engineering-agent/) (2025-04-22)
9. **Roy Hasson** - [A Guide to AI Agents for Data Engineers](https://royondata.substack.com/p/a-guide-to-ai-agents-for-data-engineers/) (2025-01-05)
10. **AWS Samples** - [AGENTS.md](https://github.com/aws-samples/sample-Agentic-Ai-Data-Operations/blob/main/AGENTS.md)

### 任務評估框架 (Task Evaluation Framework)

11. **Data Engineering Book** - [Chapter 31: Architecture and Task Boundaries for Data Engineering Agents](https://datascale-ai.github.io/data_engineering_book/en/part10/ch31_agent_architecture/) (Structurability)
12. **ALESO** - [Which processes suit AI agents – and which do not?](https://www.aleso.ch/en/insights/agents-automation/which-processes-suit-ai-agents/)
13. **Anthony Sifontes** - [Agentability scoring](https://anthonysifontes.com/essays/agentability-scoring-how-to-triage-automation-work/) (2026-05-27) (五維度評估)
14. **Data Workers** - [Benchmark methods](https://dataworkers.io/benchmarks/methods/) (2026-09-10) (Agentic Data Engineering Index)
15. **STRIDE Framework** - [A Systematic Framework for Selecting AI Modalities](https://arxiv.org/html/2512.02228v1) (Agentic Suitability Score)

### 提示工程 (Prompt Engineering)

13. **The Joy Lab** - [The Human Test: the simplest way to fix a broken prompt](https://thejoylab.ai/p/human-test-for-ai) (2026-04-22)
14. **Robert J Wallace** - [Chapter 4: Collaborative Prompt Engineering](https://robertjwallace.com/prompt_engineering/the-complete-guide-to-prompt-engineering/chapter-4-collaborative-prompt-engineering/)

### 防護機制 (Guardrails)

15. **Data Workers** - [AI Guardrails for Data Pipelines](https://dataworkers.io/resources/ai-mistakes-data-pipelines-guardrails/)

*文件生成日期：2026-12-18*  
*最後查證：使用 source_check 工具驗證所有主要聲明*
