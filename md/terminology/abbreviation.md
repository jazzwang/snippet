# Abbreviation

- 論文寫作：同樣是縮寫，abbreviation、acronym和initialism有何不同？
  - https://www.editage.com.tw/blog/research/difference-between-abbreviation.html

> [!NOTE]
> abbreviation、acronym和initialism有何不同

這三個術語都與縮短詞語有關，但在用法和發音上有細微的區別：

## 1. Abbreviation (縮寫)

**Abbreviation** 是最廣泛的通用術語，泛指任何將一個詞或短語縮短的表示方式。

* **特點：** 可以是任何形式的縮短。
* **發音：** 通常會讀出縮寫字母所代表的完整單詞。
* **例子：**
    * **Dr.** (Doctor, 醫生)
    * **etc.** (et cetera, 等等)
    * **Jan.** (January, 一月)
    * **Mr.** (Mister, 先生)

## 2. Acronym (首字母縮略詞 - 可拼讀)

**Acronym** 是由一個短語中每個單詞的**首字母**組成的，但它的關鍵特點是它可以**像一個新單詞一樣被拼讀出來**。

* **特點：** 必須由首字母組成，且能連起來發音。
* **發音：** 像一個單詞。
* **例子：**
    * **NASA** (National Aeronautics and Space Administration) - 讀作 /'næsə/
    * **NATO** (North Atlantic Treaty Organization) - 讀作 /'neɪtoʊ/
    * **RADAR** (Radio Detection and Ranging) - 讀作 /'reɪdɑːr/
    * **UAT** (User Acceptance Testing) - 許多人會將其讀作 /juːæt/

## 3. Initialism (首字母縮略詞 - 逐字母發音)

**Initialism** 也是由一個短語中每個單詞的**首字母**組成，但與 Acronym 不同，它的發音是**逐一讀出每個字母**。

* **特點：** 必須由首字母組成，且只能逐字母發音。
* **發音：** 逐一讀出每個字母。
* **例子：**
    * **DIT** (Development Independent Testing) - 讀作 /diː aɪ tiː/
    * **QAT** (Quality Assurance Testing) - 讀作 /kjuː eɪ tiː/
    * **FBI** (Federal Bureau of Investigation) - 讀作 /ɛf biː aɪ/
    * **USB** (Universal Serial Bus) - 讀作 /juː ɛs biː/

***

### 總結表格

| 術語 | 構成方式 | 發音方式 | 包含關係 | 範例 |
| :--- | :--- | :--- | :--- | :--- |
| **Abbreviation** (縮寫) | 任何縮短形式 | 讀完整單詞 | 最廣泛的總稱 | Dr., Jan., etc. |
| **Acronym** (可拼讀) | 首字母 | **像單詞一樣連讀** | 屬於 Abbreviation | NASA, NATO, UAT (常連讀) |
| **Initialism** (逐字母) | 首字母 | **逐一讀出字母** | 屬於 Abbreviation | DIT, QAT, FBI |

### 概念上的簡單理解

您可以這樣記：

* **Abbreviation** 是「大類」，所有的縮短詞都是它。
* **Acronym** 是「可拼讀」的首字母縮寫。
* **Initialism** 是「不可拼讀」的首字母縮寫。

因為 Initialism 和 Acronym **都**是用首字母構成的，所以在口語中，人們經常會將它們統稱為 **Acronym**（首字母縮略詞），但嚴格來說，發音方式是區分它們的關鍵。
---

> [!NOTE]
> could you visualize the relationship between Terminology, Glossary, Abbreviation, Acronym, Initialism using plantuml syntax?

You absolutely can visualize those relationships using **PlantUML** syntax. The diagram below uses the PlantUML standard for a simple tree or hierarchy, highlighting the containment and classification structure.

Here is the PlantUML code, followed by an explanation of the relationships:

```plantuml
@startuml

package "Language Elements" {
    [Terminology] as Term
    [Glossary] as Gloss
    [Abbreviation] as Abbr
    [Acronym] as Acro
    [Initialism] as Init

    ' Terminology and Glossary Relationship
    Term --> Gloss : contains (Subset for a document)

    ' Abbreviation Hierarchy
    Abbr --> Acro : is one form of
    Abbr --> Init : is one form of
}

package "Concept Examples" {
    [NASA] as ExAcro
    [FBI] as ExInit
    [Dr.] as ExAbbr

    Acro --> ExAcro
    Init --> ExInit
    Abbr --> ExAbbr
}

' Conceptual Links for clarity
Term .. Acro : uses
Term .. Init : uses
Gloss .. Acro : lists
Gloss .. Init : lists

legend right
  Relationship Types:
  -> : Contains/is a type of
  .. : Uses/Lists (Conceptual Link)
end legend
@enduml
```

-----

## Relationship Breakdown

### 1\. The Domain of Words

  * **Terminology** is the highest-level concept. It represents the entire **system or collection of specialized words** within a specific field (e.g., all IT terms).
  * **Glossary** is a **subset** of Terminology. It is a specific **list** of terms and their definitions, usually found at the end of a particular document or book.

### 2\. The Abbreviation Hierarchy

  * **Abbreviation** is the general term for **any shortened form** of a word or phrase.
  * **Acronym** and **Initialism** are **two specific types** of Abbreviation, both created using the first letter of each word in a phrase.
      * **Acronym** is the type that is **pronounced as a single word** (e.g., NASA, NATO).
      * **Initialism** is the type that is **pronounced by spelling out each letter** (e.g., FBI, QAT).
---

![](https://img.plantuml.biz/plantuml/svg/RLEnJiCm5DmZvH-UkhGCRVSCg0KALAeOQ9aGmslgfbOTEx8Tr0Znx_ZPJcCG6QBuxdJlV4zP68lQjhN8ipnhi3nZnM2qGLcrzBKIh6RIcX5yvHcuvtt7TCsb4ghgFW0Dq3bIJq8PWphW_X29vNwlsIT7ovNq904zLsebkph0xZl2QyajHy5DOEX82OaRGv81K1wW7molJFWXviIR82OfJAUtGGC5b4fQvDB0PDlk3RDmL1eG3gfiwQOtmvGqDJnpfb6Nfowmn7bRYknSkG4b6NdLe8v_D1J-7ytthyhlbInPOs5rmReHB6dyPRbT-X9MbwIWnxjr14Ct7dpGirvvRJY6ePmK9ZNnmG8uc5nZzoO-vnXYm1O5RBWy6rzSAL1pwqhnFSzcVH-jOMO0Om4138iOf6x7DeMZEC9v9bZ5t8urhqu-ORfZs7KDCmN1Bd116Vrovwvh1El8k0tdMy2Rcp_Va2zC_jp6hPs6X5bvjd1lzq_y0000)

## 2025-11-16

| Abbreviation | Full Form | 中文 | Reference |
|--------------|-----------|------|-----------|
| FOMO | Fear of missing out | 錯失恐懼症 | https://en.wikipedia.org/wiki/Fear_of_missing_out |
| FOFO | Fear of finding out | 發現恐懼症 | https://www.managertoday.com.tw/articles/view/71302 |

## 2025-12-04

| Abbreviation | Full Form | 中文 | Reference |
|--------------|-----------|------|-----------|
| SAN | Subject Alternative Name | 多網域名稱 | 1. https://www.digicert.com/tw/faq/public-trust-and-certificates/what-is-a-multi-domain-san-certificate <br> 2. https://www.entrust.com/blog/2019/03/what-is-a-san-and-how-is-it-used <br> 3. https://blog.cssuen.tw/%E7%94%A8-san-certificate-%E5%81%9A-multi-domain-certificate-c7403e05c697 <br> 4. https://support.dnsimple.com/articles/what-is-ssl-san/ <br> 5. https://www.ssl.com/article/the-essential-guide-to-multi-domain-ucc-san-certificates/ |

## 2025-12-19

| Abbreviation | Full Form | 中文 | Reference |
|--------------|-----------|------|-----------|
| MSA | Master service agreement | 主服務合約 | https://en.wikipedia.org/wiki/Master_service_agreement |

## 2026-01-13

| Abbreviation | Full Form | 中文 | Reference |
|--------------|-----------|------|-----------|
| RTB | Realtime Bidding | 即時競價 (AdTech) | https://advertising.amazon.com/library/guides/real-time-bidding |
| RTB | Run The Business | 經營事業 | https://dev.to/dev3l/we-call-it-run-the-business-42bc |

## 2026-01-19

| Abbreviation | Full Form | 中文 | Reference |
|--------------|-----------|------|-----------|
| DVI | Digital Vehicle Inspection | 數位車輛檢測 | https://autoflow.com/blog/what-is-a-digital-vehicle-inspection-dvi-and-how-does-it-benefit-your-auto-repair-shop/ |

## 2026-01-23

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| CTC | Cost to Company | 公司總成本 | https://en.wikipedia.org/wiki/Cost_to_company | #HR #Finance #Operation |

## 2026-02-01

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| AO | Account Officer | 創投專案經理人 | https://www.findcpa.com.tw/blog/410 | #VC |

- https://statementdog.com/blog/archives/11811
- https://www.findcpa.com.tw/blog/410
- https://findit.org.tw/Files/ResArticleAttachedFile/8921b7ab-02cc-4117-bb10-0ab89ccb9ded.pdf

## 2026-03-28

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| UPS | Unique Selling Proposition <br> Unique Selling Point | 獨特賣點 | https://en.wikipedia.org/wiki/Unique_selling_proposition | |

## 2026-04-27

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| LGTM | Looks Good To Me | 我看沒問題 | https://www.propelcode.ai/blog/lgtm-meaning-code-review | #CodeReview |

## 2026-05-13

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| SPDD | Structured-Prompt-Driven Development | 結構化提示詞驅動開發 (?) | https://martinfowler.com/articles/structured-prompt-driven/ | #Software #Development |

## 2026-05-14

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| HITL | Human-in-the-Loop | 人機互動 | [1] https://en.wikipedia.org/wiki/Human-in-the-loop <br> [2] https://www.ibm.com/think/topics/human-in-the-loop <br> [3] https://cloud.google.com/discover/human-in-the-loop |  #AI #ML |

> In the AI/ML domain, HITL Evaluation stands for Human-in-the-Loop Evaluation. It is a paradigm where human judgment is integrated into the development and validation cycle of an AI model, rather than relying solely on automated metrics like accuracy, F1 score, or perplexity.

## 2026-05-19

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| DLT | Distributed Ledger Technology | 分散式帳本技術 | https://en.wikipedia.org/wiki/Distributed_ledger |  #Web3 #BlockChain |

> [!NOTE]
> Distributed Ledger Technology 的中文翻譯主要有兩種：在台灣普遍稱為「分散式帳本技術」，在香港或中國大陸則常譯為「分布式分類帳技術」或「分布式帳本技術」。 [1, 2, 3, 4]
>
> ### 💡 核心概念
>
> 這是一種去中心化的數位記錄系統。它允許網路中的多個參與者（節點）在沒有中央管理器（如銀行或政府）的情況下，共同維護、共享與同步一份一模一樣的資料庫。 [1, 2, 4]
>
> ### 🧱 與區塊鏈（Blockchain）的關係
>
> 許多人常將兩者混用，但其範圍不同：
>
> * DLT 是母類別：它是所有此類分散式記帳技術的統稱。
> * 區塊鏈是子類別：區塊鏈只是 DLT 的其中一種實現方式。它是將資料打包成「區塊」並串聯成「鏈」來運作的 DLT。 [5, 6]
>
> ### 🌟 DLT 的四大核心特性
>
>    1. 去中心化（Distributed）：所有成員都擁有完整帳本副本，不依賴單一中央伺服器。
>    2. 不可篡改（Immutable）：資料一旦經加密驗證寫入，就無法被刪除或更改。
>    3. 共識機制（Consensus）：各節點透過演算法（如投票）自動達成資訊正確性的共識。
>    4. 透明與安全（Secure）：資訊透明可追溯，並透過密碼學技術確保數據安全。 [2, 5, 7, 8]
>
> [1] [https://zh.wikipedia.org](https://zh.wikipedia.org/zh-tw/%E5%88%86%E6%95%A3%E5%BC%8F%E8%B3%AC%E6%9C%AC)
> [2] [https://andyhuang76.medium.com](https://andyhuang76.medium.com/%E5%88%86%E6%95%A3%E5%BC%8F%E5%B8%B3%E6%9C%AC%E6%8A%80%E8%A1%93dlt%E8%B7%9F%E5%8D%80%E5%A1%8A%E9%8F%88blockchain%E6%9C%89%E4%BB%80%E9%BA%BC%E4%B8%8D%E5%90%8C-d6c2dee7ff6d)
> [3] [https://www.hkma.gov.hk](https://www.hkma.gov.hk/chi/key-functions/international-financial-centre/fintech/research-and-applications/distributed-ledger-technology-dlt/)
> [4] [https://www.amazonaws.cn](https://www.amazonaws.cn/knowledge/what-is-distributed-ledger-technology/)
> [5] [https://www.find.org.tw](https://www.find.org.tw/indus_trend/browse/697083be761f618ac9514c553ff523a3)
> [6] [https://www.gate.com](https://www.gate.com/zh-tw/learn/articles/what-is-distributed-ledger-technology-dlt/1)
> [7] [https://aws.amazon.com](https://aws.amazon.com/tw/web3/decentralization-in-blockchain/)
> [8] [https://www.kaspersky.com.tw](https://www.kaspersky.com.tw/resource-center/definitions/what-is-blockchain-security)

## 2026-06-11

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| PLG | Product-Led Growth | 產品驅動成長 | https://share.google/aimode/4b8LjAmuYXEIkJSdn |  |

## 2026-07-10

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| BTL | Below the Line | 低於水平 | https://share.google/aimode/5jLuGMwJqHwMLk5oF |  |

## 2026-08-21

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| NTD | Need to Drop | 需要先離席 | https://share.google/aimode/CrrY8koB6qCRbxfOe |  |

如果這句話出自印度人之口，再結合前後文 **"NTD. Thanks all."（NTD，謝謝大家）**，這個 **NTD** 絕對不是台幣，也跟台灣社群無關。在印度人的商務、工作或日常英語對話中，它最可能是以下幾種縮寫：

1\. 職場/線上會議最常見：**Need to Drop**（需要先離席）
在微軟 [Microsoft Teams](https://www.microsoft.com/en-us/worklab/what-new-terms-like-goblin-mode-reveal-about-work-in-2023)、Zoom 或 Slack 的職場通訊中，這是在印度及全球外商非常普及的企業黑話。

-   **意思**：「我需要先離開會議了（因為有下一場會、或有事要忙）。」
-   **情境**：會議快結束、或會議超時，某人要在群組留言告退，就會說：**"NTD. Thanks all."**（我先下線了，謝謝大家）。

## 2026-08-26

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| PET | Privacy-Enhancing Technology | 隱私強化技術 | https://share.google/aimode/cANxtuevuedhzKwr8 |  |

在這段對話中，PETs 指的是「隱私強化技術」（Privacy-Enhancing Technologies）。 [1]
這段文字出自 2023 年 2 月時任數位發展部部長[唐鳳](https://www.google.com/search?q=%E5%94%90%E9%B3%B3&kgmid=/m/05r2c3)與國科會前副主委[李育杰](https://www.google.com/search?q=%E6%9D%8E%E8%82%B2%E6%9D%B0&kgmid=/g/11xvxd1wrj)的業務拜會逐字稿。當時雙方正在討論如何利用大型語言模型（LLM）來建立能夠輔助政府回答民眾問題的 AI 系統（例如針對台北市 1999 市民熱線的問答紀錄進行訓練與應用）。 [1, 2]

### 💡 為什麼與「台北市 1999」有關？

   1. 處理敏感個資：民眾撥打 1999 通報時，對話往往包含姓名、電話、住址等敏感個人隱私。
   2. 導入 PETs 的目的：為了在訓練 AI 模型的過程中，能夠合法、安全地使用這些 1999 的歷史問答資料（Q&A），政府必須導入隱私強化技術（PETs）。 [1]
   3. 去識別化流程：透過 PETs 技術，系統能自動將對話中的個資進行去識別化（遮蔽、加密或匿名化），讓整個流程都無涉個資，同時又能保留市民「發問的問題（Q）」，用來作為測試或訓練 AI 的基準（Benchmark）。 [1]

### 🛠️ 常見的 PETs 技術包括：

* 差分隱私 (Differential Privacy)：在數據中加入數學雜訊，讓人無法回推特定個人的真實資料。
* 聯邦學習 (Federated Learning)：資料留在本地端（例如市政府內網），不用集中上傳就能訓練 AI 模型。
* 資料去識別化與遮蔽 (Anonymization & Masking)：自動偵測並抹除對話中的個資。

[1] [https://moda.gov.tw](https://moda.gov.tw/press/background-information/3975)
[2] [https://archive.tw](https://archive.tw/speaker/%E5%94%90%E9%B3%B3-3?page=179)

## 2026-10-16

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| BOD | Board of Directors | 董事會 | 緣起 - [NAT|T](https://natt668.substack.com/about#§) | #企業治理 |
| PE | Private Equity | 私募股權 | 緣起 - [NAT|T](https://natt668.substack.com/about#§) | #投資 #Finance |
| VC | Venture Capital | 風險投資 | 緣起 - [NAT|T](https://natt668.substack.com/about#§) | #投資 #Finance |

在企業治理中，董事會成員通常會關注：
- 整體業務架構與策略
- 高層管理層的表现
- 長期成長與可持續性

在投資領域中：
- PE = Private Equity（私募股權基金）
- VC = Venture Capital（風險投資）

這兩者都是私募投資機構，會投資於未上市的公司或企業。

## 2025-12-29

| Abbreviation | Full Form | 中文 | Reference | Domain |
|--------------|-----------|------|-----------|--------|
| OOC | Out of Control | 超出管制界限 / 統計失控 | 製程預警：指量測資料超出統計管制上下限（UCL / LCL）或觸發異常規則（如連續上升）。代表機臺或製程不穩定，但產品通常仍在合格規格內。| #製造 #品管 #QC/SPC |
| OOS | Out of Specification | 超出規格界限 / 偏離規格 | 產品不合格：指單一量測值超出客戶或設計訂定的規格上下限（USL / LSL）。代表已經產出不良品，必須立即扣留（Hold）並進行重工或報廢判定。| #製造 #品管 #QC/SPC |
| OOB | Out of Box <br/> Out of Boundary | 開箱檢驗 <br/> (或 超出邊界) | 出貨前抽檢：在電子與組裝廠的出貨品管（OQC）中，指站在客戶立場將已包裝好的成品重新拆箱，依抽樣計畫（AQL）檢查外觀、功能與配件是否符合出貨標準。<br/> (註：若用於軟體或引數設定，則常指超出系統預設邊界) | #製造 #品管 #QC/SPC |

- https://share.google/aimode/xNezE41zwVJEuBUM8
