# Google Agent Compute Engine 深度解析

## 基本介紹與核心功能

Google 最近推出了 Agent Compute Engine，這是一項託管服務，可在隔離的微虛擬機中執行 AI Agent，並具備檢查點能力，可暫停並恢復執行環境。該架構將憑證、API 金鑰和 OAuth 重新整理權令牌置於 Agent 沙箱之外，透過外部 Agent Gateway 對請求進行驗證，並按需注入金鑰。

## 推出目的（三大需求）

Google 推出 Agent Compute Engine 是為了滿足全球規模的三大需求：即使 Agent 發生異常，沙箱內也不會留存可被利用的憑證；盡量降低恢復閒置 Agent 的成本與延遲；在會話與作業系統更新之間保留持久化工作空間。Google 基礎設施團隊表示：

> Agent Compute Engine 透過寫時複製（copy-on-write）記憶體共享技術，在單一作業系統模板上運行多個 Agent，並透過快速檢查點與恢復機制暫停閒置微虛擬機，從而實現上述目標。

## 深度文章介紹的架構設計

在深度文章《[Inside Agent Compute Engine](https://cloud.google.com/blog/topics/ai-infrastructure/agent-compute-engine-deep-dive)》中，Google 傑出工程師 [Ramanathan Venkatapathy](https://www.linkedin.com/in/ramanathan-venkatapathy-67170875/) 和 [Rohit Jnagal](https://www.linkedin.com/in/rohit-jnagal-7936b8/) 介紹了該服務的架構，涵蓋微虛擬機隔離、憑證管理、Agent 身份、儲存和大規模排程等內容。他們解釋了 Agent harness 與沙箱之間嚴格的隔離設計：

> 編排 harness（大腦）完全運行在執行沙箱（雙手）之外，這有助於確保不受信任的訪客環境只執行由 harness 分派的明確指令，並把輸出串流傳回。此邊界會生成確定性的審計軌跡，將每一次由 harness 發起的工具調用與沙箱內預期的計算活動關聯起來。

![架構圖](https://static001.geekbang.org/infoq/bc/bce15d6f890bad05fffe840c818ffa13.png)

## 支援的工作負載類型

該架構支援四類主要工作負載：執行程式碼、瀏覽網頁並執行操作的互動式消費級和企業級 Agent；用於自主軟體工程的持久化 Linux 工作空間；用於模型評估和強化學習的大規模並行環境；以及用於 Google 服務中動態邏輯的輕量級沙箱執行環境。

Venkatapathy 和 Jnagal 還介紹了 Google 在內部正在將該平台用於 Gemini、Gemini 企業版、Agent 開發平台 [Antigravity](https://antigravity.google/) 以及模型評估工作負載。

## 開源的 Agent Substrate

另外，Google 還開源了 [Agent Substrate](https://github.com/agent-substrate/substrate)，這是一個 Kubernetes 原生運行時，用於在隔離環境中執行 AI Agent。Agent Substrate 獨立於底層計算基礎設施管理沙箱生命週期，閒置 Agent 可以被暫停並保留狀態，需要在可用的 Worker 上恢復執行。

## Harel Asaf 的評論與限制說明

在文章《[Google's Agent Compute Engine: A MicroVM Sandbox With No Credentials Inside, and What Google Has Not Shipped Yet](https://www.harelasaf.com/articles/google-agent-compute-engine-microvm-sandbox-no-credentials-agent-substrate)》中，Elementor 的 AI 專家 [Harel Asaf](https://www.linkedin.com/in/harel-asaf/) 分析了其安全架構、憑證與 Agent 執行環境的隔離設計，以及 Google 本次發布與當前可用能力之間的差距。Asaf 警告說：

> 這篇深度文章沒有給出 Agent Compute Engine 本身的啟動時間、價格或密度數據。它說開發者將控制每個環境的映像、身份、網路存取和生命週期，群組由 Google 負責維運；該服務計劃在未來幾個月內推出預覽版。公告中的數字都是關於 Agent Substrate 的。

## 與競爭對手的比較

Google 並不是唯一一家為 AI Agent 提供託管隔離執行環境的廠商，Amazon Web Services 和 Azure 分別透過 [Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/) 和 [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) 提供類似的機能。不過，Google 的做法是把憑證留在 Agent 沙箱之外，並透過外部網關注入。

## Agent 治理能力擴展

Google 還擴展了其 Agent 治理能力，提供集中式身份和策略執行：包括用於流量控制和策略執行的 [Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview)、用於追蹤已批准 Agent 和工具的 [Agent Registry](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-registry)、用於驗證和審計的基於 SPIFFE 的 Agent Identity，以及用於監控模型調用和工具調用的 [OpenTelemetry 兼容可觀測性](https://docs.cloud.google.com/stackdriver/docs/observability/agent-observability)。

## 總結與注意事項

Agent Compute Engine 尚未上線，價格也尚未公布。Google 計劃在未來幾個月內推出預覽版。Agent Substrate 可跨 Kubernetes 環境移植，但 Agent Compute Engine 本身僅限於 Google Cloud 使用。

查看英文原文：[https://www.infoq.com/news/2026/11/google-agent-compute-engine/](https://www.infoq.com/news/2026/11/google-agent-compute-engine/)
