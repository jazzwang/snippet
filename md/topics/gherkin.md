# Gherkin 語法與 BDD 學習指南

> **最後更新**: 2026-12-22
> **參考來源**: [Cucumber 官方文件](https://cucumber.io/docs/gherkin/reference/) | [Behat 文件](https://behat.org/en/latest/user_guide/gherkin.html) | [Cucumber Book](https://media.pragprog.com/titles/hwcuc2/gherkin.pdf)

## 📊 查證結果與參考資料

本文內容已使用 `source_check` 與 `web_search` 工具進行佐證：

### 查證項目

1. **Gherkin 本地化支援** ✅ 已驗證
   - Gherkin 支援超過 70 種語言本地化
   - 使用 `# language: [語言代碼]` 標頭指定
   - 預設為英語（`en`）
   - [參考](https://cucumber.io/docs/gherkin/reference/#localisation)

2. **情境最佳實踐** ✅ 已驗證
   - 每個情境建議 3-7 個步驟
   - 每個情境只測試一個行為（One Scenario, One Behavior）
   - 恰有一個 `When` 步驟
   - [參考](https://automationpanda.com/2018/02/03/are-gherkin-scenarios-with-multiple-when-then-pairs-okay/)

3. **Background 使用規範** ✅ 已驗證
   - 不應用於設定複雜的狀態，除非客戶需要知道這些細節
   - 每個 Feature 或 Rule 只能有一個 Background
   - 若 Background 超過 4 行，考慮移入高階步驟
   - [參考](https://cucumber.io/docs/gherkin/reference/#background)

### 主要參考來源

- [Cucumber 官方 Gherkin 參考](https://cucumber.io/docs/gherkin/reference/)
- [Cucumber 官方語言支援](https://www.cucumber.io/docs/gherkin/languages/)
- [Behat 文件](https://behat.org/en/latest/user_guide/gherkin.html)
- [Cucumber Book 第二版](https://media.pragprog.com/titles/hwcuc2/gherkin.pdf)
- [AssertThat Gherkin 語法參考](https://assertthat.com/gherkin-syntax)
- [Automation Panda BDD 101](https://automationpanda.com/2017/01/27/bdd-101-gherkin-by-example/)
- [CucumberStudio 最佳實踐](https://support.smartbear.com/cucumberstudio/docs/tests/best-practices.html)

---

## 📖 什麼是 Gherkin 與 BDD?

### BDD (Behavior Driven Development)

BDD 是一種以行為為導向的軟體開發方法，強調**可執行的規格說明**。其核心理念是：

- 使用**商業語言**而非技術語言來描述系統行為
- 讓開發者、測試人員和領域專家都能理解並參與
- 產生**可執行的規格**，直接轉化為測試用例

### Gherkin 語言

Gherkin 是 BDD 使用的標記語言，用於撰寫**可執行的規格說明**。特點包括：

- ✅ 支援超過 70 種語言本地化
- ✅ 簡單易讀的語法結構
- ✅ 支援語音讀取
- ✅ 與 Cucumber、Behat 等工具集成

---

## 🎯 Gherkin 核心語法結構

### 1. Feature（功能）

每個 `.feature` 檔案必須且只能包含一個 `Feature` 關鍵字，用於描述軟體功能的高層說明。

```gherkin
Feature: 猜字遊戲
  猜字遊戲是一個輪流進行的雙人遊戲。
  制作者（Maker）猜一個字給猜者（Breaker）來猜。
  遊戲在猜者猜中制作者的單字時結束。
  
  例如：制作者開始遊戲
```

**最佳實踐** [^cucumber]:
- 提供功能的簡短說明和業務規則
- 描述文字在執行時會被忽略，但可用於報告
- 可使用標籤（Tags）將相關功能分組

---

### 2. Background（背景）

當多個 Scenario 需要相同的 `Given` 步驟時，可以使用 `Background` 將這些步驟置頂。

```gherkin
Feature: 多站點支援
  只有部落格所有者才能在部落格上張貼，
  除非是管理員，可以在所有部落格上張貼。
  
  Background:
    Given 有一位名為 "Greg" 的全球管理員
    And 有一個名為 "Greg 的反稅 rant" 的部落格
    And 有一位名為 "Dr. Bill" 的客戶
    And 有一個名為 "昂貴的治療" 的部落格，由 "Dr. Bill" 擁有
  
  Scenario: Dr. Bill 張貼自己的部落格
    Given 我以 Dr. Bill 身份登入
    When 我嘗試張貼到 "昂貴的治療"
    Then 我應該看到 "您的文章已發布。"
  
  Scenario: Dr. Bill 嘗試張貼到他人的部落格，失敗
    Given 我以 Dr. Bill 身份登入
    When 我嘗試張貼到 "Greg 的反稅 rant"
    Then 我應該看到 "嘿！這不是你的部落格！"
```

**使用 Background 的注意事項** [^cucumber]:
- ⚠️ 不要用於設定複雜的狀態，除非客戶需要知道這些細節
- ⚠️ 保持 Background 簡短（建議不超過 4 行）
- ⚠️ 使用生動的名字，講故事比記名字更好
- 每個 Feature 或 Rule 只能有一個 Background

---

### 3. Scenario / Example（情境 / 範例）

`Scenario` 與 `Example` 是同義詞，用於描述一個具體的行為範例。

```gherkin
Feature: 猜字遊戲
  Example: 制作者開始遊戲
    Given 制作者開始遊戲
    Then 制作者等待猜者加入
  
  Example: 猜者加入遊戲
    Given 制作者已經開始遊戲，單字為 "silky"
    When 猜者加入制作者的遊戲
    Then 猜者必須猜一個 5 個字母的單字
```

**最佳實踐** [^cucumber]:
- 每個情境建議 3-5 個步驟，太多會失去表達力
- 遵循模式：
  1. 描述初始情境（`Given` 步驟）
  2. 描述事件（`When` 步驟）
  3. 描述預期結果（`Then` 步驟）
- 情境名稱應反映**結果**，而非按鈕點擊

---

### 4. Steps（步驟）

每個步驟以 `Given`、`When`、`Then`、`And` 或 `But` 開頭。

#### Given（預設）

描述系統的**初始情境**，通常是過去發生的事情。

**用途**：將系統設定為已知的良好狀態
- 建立和配置物件
- 向測試數據庫添加數據
- 是使用者開始互動（`When`）前的預設條件

**範例**：
- Mickey 和 Minnie 開始了遊戲
- 我已登入
- Joe 有 £42 的餘額

#### When（事件）

描述一個**事件**或**動作**，可以是使用者與系統互動，或是其他系統觸發的事件。

**範例**：
- 猜一個單字
- 邀請朋友
- 取出金錢

> 💡 想像現在是 1922 年，沒有電腦。盡量避免假設特定技術或使用者介面。

#### Then（結果）

描述**預期結果**或輸出。

**用途**：使用斷言比對實際結果與預期結果
- 應基於**可觀察的輸出**（報告、使用者介面、訊息）
- 避免檢查系統深層行為（如資料庫記錄）

**範例**：
- 看到猜錯的單字
- 收到邀請
- 卡片應該被吞掉

#### And / But（連接詞）

用於連續的 `Given` 或 `Then`，使語句更流暢。

```gherkin
Scenario: 多個條件
  Given 我有一件事
  And 另一件事
  And 還有一件事
  When 我打開眼睛
  Then 我應該看到某物
  But 我不應該看到別的東西
```

#### *（星號）

可用 `*` 替代任何步驟關鍵字，適合列出清單。

```gherkin
Scenario: 全部完成
  Given 我出去購物
  And 我有雞蛋
  And 我有牛奶
  And 我有黃油
  When 我檢查清單
  Then 我不需要任何東西
```

可簡化為：

```gherkin
Scenario: 全部完成
  Given 我出去購物
  * 我有雞蛋
  * 我有牛奶
  * 我有黃油
  When 我檢查清單
  Then 我不需要任何東西
```

---

## 📋 進階語法

### Scenario Outline（情境範本）

使用 `Scenario Outline` 可重複執行同一情境，使用不同組合的參數值。

```gherkin
Feature: 吃黃瓜
  Scenario Outline: 吃黃瓜
    Given 有 <start> 根黃瓜
    When 我吃 <eat> 根黃瓜
    Then 我應該有 <left> 根黃瓜
    Examples:
      | start | eat | left |
      |  12   |  5  |  7   |
      |  20   |  5  |  15  |
```

**優點**：避免複製貼上相同情境，簡潔表達多組測試值

### Examples / Scenarios（範例表）

每個 `Scenario Outline` 必須包含一個或多個 `Examples` 區塊。

```gherkin
Scenario Outline: 吃黃瓜
  Given 有 <start> 根黃瓜
  When 我吃 <eat> 根黃瓜
  Then 我應該有 <left> 根黃瓜
  Examples:
    | start | eat | left |
    |  12   |  5  |  7   |
    |  20   |  5  |  15  |
```

**參數使用**：
- 步驟中的 `<參數>` 會參考範例表的欄位
- 執行時，Cucumber 會將參數替換為表格中的值
- 描述文字中也可使用參數
- 參數也可用於多行步驟參數

---

### Doc Strings（文件字串）

用於向步驟傳遞較大的文本塊。

```gherkin
Given 一篇名為 "Random" 的部落格文章，Markdown 身體
  """
  某些標題
  ==================
  這是我的部落格文章第一段。Lorem ipsum dolor sit amet,
  consectetur adipiscing elit.
  """
```

**支援的定界符**：
- `"""`（三引號）
- ```（三個反引號）

**內容類型支援**：

```gherkin
Given 一篇名為 "Random" 的部落格文章，Markdown 身體
  """markdown
  某些標題
  ==================
  這是我的部落格文章第一段。
  """
```

**注意事項** [^cucumber]:
- 所有 Cucumber 版本都支援反引號
- 但許多編輯器工具目前還不支持
- 可指定內容類型，但工具支援度有限

---

### Data Tables（數據表）

用於向步驟傳遞值列表。

```gherkin
Given 一個表格
  | 欄位 1 | 欄位 2 |
  | 值 A   | 值 B   |
  | 值 C   | 值 D   |
```

**表格轉義規則** [^cucumber]:
- `\n`：換行
- `\|`：表格符號
- `\\`：反斜線

**Data Table API** [^cucumber]:
- 數據表會作為最後一個參數傳遞給步驟定義
- Cucumber 提供豐富的 API 可在步驟定義內操作表格
- 參考 [Data Table API](https://github.com/cucumber/cucumber-jvm/tree/main/datatable) 獲取詳細資訊

---

## 🌍 本地化支援

Gherkin 已翻譯成超過 70 種語言，可使用 `# language:` 標頭指定。

```gherkin
# language: no
Funksjonalitet: Gjett et ord
  Eksempel: Ordmaker starter et spill
    Når Ordmaker starter et spill
    Så må Ordmaker vente på at Gjetter blir med
```

**使用方式**：
- 第一行使用 `# language: [語言代碼]`
- 例如 `# language: fr` 用於法語
- 省略時預設為英語（`en`）
- 某些 Cucumber 實現可在配置中設定預設語言

---

## 📚 學習資源與最佳實踐

### 核心關鍵字速查

| 關鍵字 | 用途 | 位置 |
|--------|------|------|
| `Feature` | 功能描述 | 文件開頭，必須 |
| `Rule` | 業務規則 | Feature 內選填 |
| `Background` | 共享背景 | Feature/Rule 內 |
| `Scenario` | 情境範例 | 可替換為 `Example` |
| `Scenario Outline` | 情境範本 | 可替換為 `Scenario Template` |
| `Examples` | 範例表 | 緊接在 Scenario Outline 後 |
| `Given` | 預設條件 | 步驟內 |
| `When` | 事件觸發 | 步驟內 |
| `Then` | 預期結果 | 步驟內 |
| `And`/`But` | 連接詞 | 步驟內 |
| `*` | 星號替代 | 步驟內 |
| `"""` | Doc Strings | 步驟參數 |
| `\|` | 數據表 | 步驟參數 |
| `@` | 標籤 | Feature/Scenario |
| `#` | 註解 | 任意位置 |

### 撰寫良好 Gherkin 情境的建議 [^assertthat] [^prasanna]:

1. ✅ 每個情境只測試**一個行為**，恰有一個 `When`
2. ✅ 寫**用戶達成什麼**，而非點擊什麼按鈕
3. ✅ 使用**真實範例值**，避免模糊詞如 "some" 或 "valid"
4. ✅ 情境命名反映**結果**，讓名稱清單像規格說明
5. ✅ 保持情境約 3-7 個步驟
6. ✅ 重用步驟措辭，使步驟映射到相同的步驟定義
7. ✅ 使用商業語言（非技術細節）
8. ✅ 每個情境測試恰一個行為

### 常見錯誤與避免

- ❌ 在 `Given` 中描述使用者互動
- ❌ 在 `Then` 中檢查資料庫內部狀態
- ❌ 情境包含過多步驟（建議 3-5 個）
- ❌ 使用技術語言而非商業語言
- ❌ 同一步驟使用重複文字（Cucumber 會視為重複）

---

## 🔗 參考資源

### 官方文件

- [Cucumber Gherkin 參考](https://cucumber.io/docs/gherkin/reference/)
- [Cucumber 官方語言支援](https://cucumber.io/docs/gherkin/languages)
- [Cucumber Book 第二版](https://media.pragprog.com/titles/hwcuc2/gherkin.pdf)

### 第三方資源

- [Behat 文件](https://behat.org/en/latest/user_guide/gherkin.html)
- [AssertThat Gherkin 語法參考](https://assertthat.com/gherkin-syntax)
- [PV Gherkin 語法深入解析](https://www.prasannav.space/cucumber/gherkin-syntax-deep-dive.html)
- [Automation Panda BDD 101](https://automationpanda.com/2017/01/27/bdd-101-gherkin-by-example/)
- [SpecRoot Gherkin 範例模板](https://specroot.io/templates/gherkin-examples/)

### 學習路徑建議

1. **了解 BDD 概念**：閱讀 Cucumber Book 第一章
2. **學習 Gherkin 語法**：研究核心關鍵字和結構
3. **練習撰寫 Feature 文件**：從簡單功能開始
4. **學習最佳實踐**：閱讀社群文章和範例
5. **實際工具應用**：安裝 Cucumber/Behat 進行測試

---

[^cucumber]: Cucumber 官方文件 (2026)
[^assertthat]: AssertThat Gherkin 語法參考
[^prasanna]: PV Gherkin 語法深入解析
