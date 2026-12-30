# TSMC

## 2024-12-13

- 被問到台積工程師跟技術員的比例是幾比幾？
- 查了一下，可以看台積的 ESG 年度報告
  - https://investor.tsmc.com/static/annualReports/2023/chinese/ebook/index.html - 2023 年報告

## 2026-06-04

- 緣起：好奇 TSMC 有沒有在 AWS Partner Network
- 研究：Google Search "aws partner network tsmc"
- 結論：
  - 看起來主要是中華電信在台灣提供 TSMC AWS 的服務
  - AWS 本身的文章
    - 2024-11-20
      - TSMC certifies Siemens EDA tools on AWS for N2/N3 process node technology
      - https://aws.amazon.com/blogs/industries/tsmc-certifies-siemens-eda-tools-on-aws-for-n2-n3-process-node-technology/
    - 2025-06-05
      - Amazon Launches Infrastructure Region in Taiwan
      - https://press.aboutamazon.com/2025/6/amazon-launches-infrastructure-region-in-taiwan
  - TSMC 主要是 OIP (Open Innovation Platform®) 有用到 AWS
    - 2019-09
      - https://pr.tsmc.com/static/campaign/2019september/tsmc_eu/platform.html
    - 更多關於 OIP 的資訊
      - https://www.tsmc.com/english/dedicatedFoundry/oip
      - https://www.tsmc.com/english/dedicatedFoundry/oip/cloud_alliance 
      - https://www.tsmc.com/english/dedicatedFoundry/oip/cloud_alliance#tbc_2 
        - EDA on Cloud Certification
        - 剛好呼應 AWS 2024-11-20 的 EDA Certification
        - 另外從這裡也看到 GCP 字眼

## 2026-12-29

> [!TIP]
> 製造業中 ENG (Engineering) 與 MFG (Manufacturing) 是怎麼分工呢?

- https://share.google/aimode/KgIWiGKhctm9YdFvv

在製造業中，**ENG（Engineering，工程部）負責定義「產品要做成什麼樣子」與「如何解決技術問題」，而 MFG（Manufacturing，製造部）則負責在產線上「高效、穩定地把產品大量做出來」**。 [[1](https://zhuanlan.zhihu.com/p/2091598858149159215), [2](https://translate.google.com/translate?u=https://en.wikipedia.org/wiki/Manufacturing_engineering&hl=zh&sl=en&tl=zh&client=sge), [3](https://uptogo.com.tw/%E7%A7%91%E5%AD%B8/me%E6%98%AF%E4%BB%80%E9%BA%BC%E5%96%AE%E4%BD%8D%EF%BC%9F/)]
這兩個部門相輔相成，共同確保產品從設計圖順利轉化為可出貨的商品。 [[1](https://www.researchmfg.com/2013/07/designer-manufacturer/), [2](https://uptogo.com.tw/%E7%A7%91%E5%AD%B8/me%E6%98%AF%E4%BB%80%E9%BA%BC%E5%96%AE%E4%BD%8D%EF%BC%9F/)]

### 核心分工比較

| 比較維度 | ENG（Engineering，工程部） | MFG（Manufacturing，製造部） |
| --- |  --- |  --- |
| **核心目標** | **技術可行性與良率**（做得出、做對、做穩） | **產出效率與交期**（做得快、做得多、準時交貨） |
| **主要職責** | 產品設計、製程開發、引數設定、治夾具設計、解決技術瓶頸 | 產線日常運作、人力與排班排程、作業員管理、達成日產量目標 |
| **常見職稱** | RD（研發）、PE（製程／產品工程師）、ME（機構／製造工程師）、EE（裝置／電子工程師） | 生產線課長、製造工程師（帶線）、領班（Leader）、作業員（OP） |
| **關注指標 (KPI)** | 良率（Yield）、製程能力（Cpk）、新產品匯入（NPI）進度 | 產出量（Output）、達成率、稼動率、交期（Delivery） |

### 兩者的協作流程

-   **新產品匯入階段（NPI）**。ENG 主導試產，驗證設計是否符合規格、建立標準作業程式（SOP）與機臺引數；MFG 則派員參與學習操作流程，並評估量產時的人力與動線需求。
-   **量產階段（MP）**。MFG 接手主導日常生產，依照 ENG 制定的 SOP 控管產線進度與人員排程；當產線發生機臺異常或良率驟降等技術問題時，則交由 ENG 介入除錯（Troubleshooting）與調整引數。
-   **持續改善階段**。MFG 會從第一線操作經驗回饋「哪裡不好組裝、哪裡容易出錯」；ENG 則據此最佳化治夾具、匯入自動化或修改製程設計，進而提升整體生產效率。 [[1](https://translate.google.com/translate?u=https://en.wikipedia.org/wiki/Manufacturing_engineering&hl=zh&sl=en&tl=zh&client=sge), [2](https://uptogo.com.tw/%E7%A7%91%E5%AD%B8/me%E6%98%AF%E4%BB%80%E9%BA%BC%E5%96%AE%E4%BD%8D%EF%BC%9F/)]

> [!TIP]
> 半導體製造的組織分工

在半導體晶圓廠（Fab）裡，由於製程動輒數百道站點且機臺高度自動化，**ENG（工程體系）會細拆成「顧單站配方、顧機臺硬體、串聯整條流程、抓良率缺陷」四種角色，而 MFG（製造部）則專注於派工、控管在製品（WIP）與拉高產出（Move）**。

### 1\. ENG 工程體系的細部分工

-   **PE（Process Engineer，製程工程師）**：按黃光、蝕刻、薄膜、擴散等站點分工，負責單一站點的配方（Recipe）設定、日常監控與異常排除，確保膜厚、線寬與蝕刻深度落在規格內。 [[1](https://semirai.com/tw/careers/process-engineer), [2](https://salary.tw/insights/article/TSMC_engineer)]
-   **EE（Equipment Engineer，裝置工程師）**：負責機臺硬體的安裝、預防保養與即時搶修，機臺一跳警報（Alarm）就得立刻介入排除。 [[1](https://zhuanlan.zhihu.com/p/1947268158172931738)]
-   **PIE（Process Integration Engineer，製程整合工程師）**：不綁單一站點，而是從頭到尾把黃光、蝕刻、薄膜、擴散、離子植入與清洗串起來，設計實驗方案（DOE）並確保最終晶片符合電性規格。 [[1](https://bbs.csdn.net/weixin_29174013/article/details/100783239)]
-   **YE（Yield Enhancement，良率工程師）**：從統計資料與缺陷分佈下手，追查良率波動或系統性缺陷的根因，再回頭找 PIE 與各站 PE 收斂問題。 [[1](https://zhuanlan.zhihu.com/p/1947268158172931738)]

### 2\. MFG 與排產支援部門

-   **MFG（Manufacturing，製造部）**：以製造課長與領班為主軸，輪班盯產線紀律、排程人力與派工，確保每一批晶圓按優先順序準時進站出站。
-   **PC（生管）與 IE（工業工程）**：負責生產排程、產能規劃與交期管理，替 MFG 算出每個站點該放多少貨、人力與機臺配置怎麼排最順。
-   **QE（品保）與 FA（失效分析）**：QE 訂定品質邊界與放行規則，FA 則透過實體拆解與量測找出失效證據，協助工程團隊結案。
-   **Facility（廠務）**：維護無塵室、水、電、氣體與化學品供應，平時低調運作，但一旦異常就可能影響整座廠停擺。 [[1](https://zhuanlan.zhihu.com/p/1947268158172931738), [2](https://www.dcard.tw/f/tech_job/p/262277580)]

### 3\. 一片晶圓出狀況時的協作順序

| **異常情境** | **第一線接手** | **後續協作** |
| --- |  --- |  --- |
| **機臺當機或跳警報** | EE 先行搶修硬體 | 復機後交由 PE 跑測試片確認規格，再還給 MFG 繼續派工 |
| **單站量測值飄移** | PE 檢查配方與耗材 | 若影響前後站銜接，通知 PIE 評估是否扣留（Hold）批次 |
| **整批電性不良或良率驟降** | YE 與 PIE 統計定位 | 會同 FA 抓出失效點，再回溯到特定站點的 PE 與 EE 改善 |

> [!TIP]
> QR (Quality and Reliability) 扮演的角色

在半導體製造廠裡，**QR（Quality and Reliability，品質與可靠度）是獨立於 ENG 與 MFG 之外的「守門員與壽命裁判」：Q 確保晶片出廠當下符合規格且製程受控，R 則透過高溫、高壓與電性加速老化測試，驗證晶片在未來數年使用壽命中不會提早失效**。 [[1](https://careers.tsmc.com/en_US/careers/JobDetail/Quality-and-Reliability-Engineer/352), [2](https://www.sony-semicon.com/files/62/Handbook_e_202004.pdf)]
相比上一輪提到的 PE、PIE、YE 專注於「當下做得出、良率高」，QR 盯的是更長的時間軸------就算一片晶圓剛出廠時電性全過（良率漂亮），只要介電層或金屬導線存在潛在老化風險，QR 依然會擋下變更或出貨。 [[1](https://www.sony-semicon.com/files/62/Handbook_e_202004.pdf), [2](https://careers.tsmc.com/en_US/careers/JobDetail/Quality-and-Reliability-Engineer/352)]

1\. Quality（品質）與 Reliability（可靠度）的分工

| **維度** | **Quality（品質管理）** | **Reliability（可靠度驗證）** |
| --- |  --- |  --- |
| **核心問題** | 出廠當下是不是好的？製程有沒有跑偏？ | 裝進手機、伺服器或汽車跑幾年會不會壞？ |
| **日常工作** | 製程變更風險評估、統計製程管制（SPC）、異常批處置與客訴根因追蹤（如 8D、5-Why、魚骨圖） | 加速老化測試、建立壽命模型、失效物理分析與 TEM 微結構檢測 |
| **常見標準／專案** | 車用與品質體系規範（如 IATF 16949、ISO 26262） | 晶圓級（TDDB、HCI、NBTI／PBTI、EM、SM）與晶片級（HTOL、ELFR、ESD、Latch-up、AEC-Q100） |

1\. Quality（品質）與 Reliability（可靠度）的分工

2\. QR 在晶圓廠裡的四項核心任務

-   **新製程與新產品驗證（Qualification）**：在新世代製程或新產品進入量產前，QR 會依據 JEDEC 或車用 AEC-Q 系列規範執行驗證與失效風險評估；未透過驗證前不能正式放行出貨。 [[1](https://www.istgroup.com/en/service/aec-q/), [2](https://www.sony-semicon.com/files/62/Handbook_e_202004.pdf), [3](https://www.semitracks.com/courses/reliability/semiconductor-reliability-and-product-qualification.php)]
-   **製程變更把關（Change Management）**：當 PE 或 EE 想換化學品供應商、改機臺零件或調整配方時，即使當下良率沒變，也必須送 QR 評估是否會縮短元件壽命（例如讓閘極氧化層更容易擊穿，或讓金屬線提早產生電遷移 EM）。 [[1](https://www.jobleads.com/us/job/senior-semiconductor-quality-reliability-engineer--austin--e520ba7b15c51a54445320193e409ef02), [2](https://careers.tsmc.com/en_US/careers/JobDetail/Quality-and-Reliability-Engineer/352)]
-   **異常批風險評估與處置**：當產線發生偏離規格的異常事件時，MFG 與 ENG 關心何時能復機與放行，QR 則從品質與可靠度模型判斷這批貨能不能放行、需不需要加測或報廢，並督導改善對策結案。 [[1](https://careers.tsmc.com/en_US/careers/JobDetail/2026-TSMC-US-Fall-Campus-Recruitment-Quality-Reliability-Engineer-Q-R/22697), [2](https://careers.tsmc.com/en_US/careers/JobDetail/Quality-Reliability-Engineer-Semiconductor-Manufacturing-m-w-d-MQR/22746), [3](https://careers.tsmc.com/en_US/careers/JobDetail/Quality-and-Reliability-Engineer/352)]
-   **對客戶的品質與可靠度視窗**：當客戶端發生失效或稽核要求時，QR 會串聯失效分析（FA）與廠內工程團隊找出根本原因，對外提出技術說明與預防措施。 [[1](https://careers.tsmc.com/en_US/careers/JobDetail/2026-TSMC-US-Fall-Campus-Recruitment-Quality-Reliability-Engineer-Q-R/22697), [2](https://careers.tsmc.com/en_US/careers/JobDetail/Quality-and-Reliability-Engineer/352)]

在大型晶圓代工廠（例如臺積電）的實務分工裡，QR 還會進一步拆成貼近研發端、負責新技術與新分析方法驗證的團隊（常簡稱 **TQR**），以及駐守廠內、緊盯量產變更管理與日常製造品質的團隊（常簡稱 **MQR**）。 [[1](https://careers.tsmc.com/en_US/careers/JobDetail/Quality-Reliability-Engineer-Semiconductor-Manufacturing-m-w-d-MQR/22746), [2](https://careers.tsmc.com/en_US/careers/JobDetail/2026-TSMC-US-Fall-Campus-Recruitment-Quality-Reliability-Engineer-Q-R/22697), [3](https://www.dcard.tw/f/tech_job/p/237379297)]

> [!TIP]
> 跨部門互動場景

### 1\. 製程變更審核（PCN／ECN）

當 PE 想調整蝕刻氣體比例，或 EE 想更換不同供應商的耗材零件時，即使測試片當下量測值完全在規格內，也不能直接套用到量產線上：

1.  **PE／EE 提出變更申請**：附上單站量測資料、製程能力（Cpk）與初步測試片結果。
2.  **PIE 評估前後站連動**：確認這個改動會不會影響後續站點的膜厚、輪廓或元件電性。
3.  **QR 判斷可靠度風險等級**：評估改動是否觸及閘極氧化層、金屬導線或介面缺陷。低風險變更可憑製程與電性資料放行；高風險變更則會要求加跑晶圓級或封裝級加速老化測試（如 TDDB、EM、HTOL）。
4.  **分階段匯入量產**：QR 核准後，MFG 才會依系統設定先放少數驗證批（Pilot Lot）試跑，資料穩定後再全面切換。

### 2\. 產線異常批扣留與處置（Hold Lot／MRB）

假設某臺機臺突然跳警報，導致當下正在加工的一批晶圓偏離規格，現場的權責交接如下：

1.  **MFG 凍結批次**：系統或製造領班立即把受影響批次扣留（Hold），避免晶圓繼續往下站流，放大損失。
2.  **EE 與 PE 界定影響範圍**：EE 查明硬體故障原因與發生時間點，PE 調出機臺感測器紀錄（FDC）與量測資料，圈出「哪些晶圓真的受到波及」。
3.  **PIE 與 YE 評估電性與良率影響**：推估這批貨到了最終測試（CP／WAT）可能掉多少良率，或出現哪類電性偏移。
4.  **QR 拍板放行邊界**：就算這批貨當下看起來還能動，只要異常可能留下潛在微缺陷（日後在客戶端提早失效），QR 就會要求降級、加嚴篩選（Screen）或直接報廢（Scrap），不會單純為了趕交期而放行。

### 3\. QR、YE 與 FA 的權責邊界

這三個部門每天都在看資料、抓異常，但各自負責的問題層次不同：

| **部門** | **核心提問** | **主要工具與產出** | **結案標準** |
| --- |  --- |  --- |  --- |
| **YE（良率）** | 為什麼這批貨**現在**測不過？ | 缺陷掃描圖（Defect Map）、機臺共通性分析 | 鎖定可疑機臺或站點，交回 PE／EE 調回良率 |
| **FA（失效分析）** | 壞掉的那顆元件**實體長什麼樣**？ | 切片定位與顯微檢測（如 FIB、SEM、TEM） | 拿出影像與成分證據，證明斷線、短路或孔洞位置 |
| **QR（品質與可靠度）** | 根因有沒有**徹底防堵**？沒壞的會不會**以後壞**？ | 壽命模型、風險評估、8D 矯正與預防措施追蹤 | 確認對策已寫進管制機制，且同類風險不會再發生 |

實務上三方常圍著同一顆失效樣品開會：**YE** 先從大資料把範圍縮到某幾臺機臺與某幾道站點，**FA** 把晶圓切開找出實體缺陷證據，**PE／EE** 根據證據改機臺或配方，最後由 **QR** 驗證這個改動不會引發新的老化問題，並確認預防措施真的落地。

- https://share.google/aimode/AZTztiWdATmjwfOTw
