# Storybook 技術報告：安裝、測試與驗證步驟

**日期**: 2026-12-22

## 摘要

本報告提供 Storybook 的完整安裝、測試與驗證步驟指南，包含 step-by-step 操作說明。Storybook 是一個前端組件工作坊，用於隔離式地開發、測試與文件化 UI 組件。

## 一、前置需求 (Prerequisites)

### 1.1 Node.js 版本要求

Storybook 需要特定版本的 Node.js，建議使用版本管理工具 `fnm`：

```bash
# 檢查當前 Node.js 版本
node --version
```

**最低版本要求**：
- Node.js 20.19+ 或 Node.js 22.12+（Storybook 10.x）[來源：https://github.com/storybookjs/storybook/blob/main/MIGRATION.md](https://github.com/storybookjs/storybook/blob/main/MIGRATION.md)
- npm 10+ [來源：https://github.com/storybookjs/storybook/blob/c51fec30cbe38472683d3766f3ceea2d49dd5007/MIGRATION.md](https://github.com/storybookjs/storybook/blob/c51fec30cbe38472683d3766f3ceea2d49dd5007/MIGRATION.md)
- pnpm 9+ [來源：https://github.com/storybookjs/storybook/blob/c51fec30cbe38472683d3766f3ceea2d49dd5007/MIGRATION.md](https://github.com/storybookjs/storybook/blob/c51fec30cbe38472683d3766f3ceea2d49dd5007/MIGRATION.md)

**框架版本要求**：
- Angular 18+ [來源：https://storybook.js.org/docs/get-started/install](https://storybook.js.org/docs/get-started/install)
- Next.js 14+ [來源：https://storybook.js.org/docs/get-started/install](https://storybook.js.org/docs/get-started/install)
- Vite 5+ [來源：https://github.com/storybookjs/storybook](https://github.com/storybookjs/storybook)

### 1.2 瀏覽器支援

Storybook 開發環境需要以下瀏覽器版本：
- Chrome 131+
- Edge 134+
- Firefox 136+
- Safari 18.3+

### 1.3 框架版本要求

| 框架 | 最低版本 |
|------|----------|
| TypeScript | 4.9+ |
| Vite | 5+ |
| Vitest | 3+ |
| Vue | 3+ |
| Svelte | 5+ |
| Next.js | 14+ |
| Angular | 18+ |

## 二、安裝步驟 (Installation)

### 2.1 使用 npm 快速安裝（推薦）

在專案根目錄執行以下命令：

```bash
npm create storybook@latest
```

或

```bash
npx storybook@latest init
```

**自動偵測機制**：
- **偵測 UI 框架**：自動辨識 React, Vue 3, Angular, Svelte, HTML, Web Components 等框架 [來源：https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function](https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function)
- **偵測打包工具**：自動辨識 Vite、Webpack 5、Next.js、Nuxt、SvelteKit 等 [來源：https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function](https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function)
- **偵測 TypeScript**：若專案包含 `tsconfig.json` 或 TypeScript 依賴，自動生成 `.ts` / `.tsx` 規格 [來源：https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function](https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function)
- **自動更新 package.json**：自動安裝對應的 Storybook 套件與插件，並寫入啟動與打包命令 [來源：https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function](https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function)

**產生的檔案**：
- `.storybook/main.ts`（或 `main.js`）：核心配置 [來源：https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function](https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function)
- `.storybook/preview.ts`（或 `preview.js`）：渲染設定 [來源：https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function](https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function)
- `src/stories/`：包含預設的組件範例 [來源：https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function](https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function)

### 2.2 使用其他包管理工具

```bash
# pnpm
pnpm --allow-build=esbuild create storybook@latest

# yarn
yarn create storybook@latest
```

### 2.3 安裝特定版本

```bash
# 安裝特定版本
npm create storybook@8.3

# 安裝特定標籤（latest、next）
npm create storybook@latest

# 安裝舊版本（8.3 之前使用 init 命令）
npx storybook@8.2 init
```

### 2.4 使用 AI Agent 自動設置

```text
Set up Storybook for me with npm create storybook@latest and follow its instructions precisely
```

## 三、驗證安裝 (Verification)

### 3.1 啟動 Storybook

```bash
npm run storybook
```

或

```bash
npx storybook
```

### 3.2 開啟瀏覽器

訪問 `http://localhost:6006` 確認 Storybook 成功啟動

### 3.3 創建第一個 Story

在專案根目錄執行：

```bash
npx storybook test
```

此命令會生成測試用的 sandbox 環境，包含 React + TypeScript 的測試範例。

## 四、測試步驟 (Testing)

### 4.1 Vitest Addon（組件測試）

Storybook 的 Vitest addon 允許在 Storybook 中直接測試組件：

```bash
# 安裝 Vitest addon
npx storybook add @storybook/addon-vitest
```

**功能**：
- 將 stories 轉換為組件測試，在真實瀏覽器環境中測試渲染與行為 [來源：https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/index](https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/index)
- 計算項目覆蓋率 [來源：https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/index](https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/index)
- 支援可訪問性測試（a11y）[來源：https://storybook.js.org/docs/writing-tests/accessibility-testing](https://storybook.js.org/docs/writing-tests/accessibility-testing)
- 支援視覺測試 [來源：https://storybook.js.org/docs/writing-tests/visual-testing](https://storybook.js.org/docs/writing-tests/visual-testing)

**測試類型比較**：

| 測試類型 | test-runner | Vitest addon |
|----------|-------------|---------------|
| 交互測試 | ✅ | ✅ |
| 可訪問性測試 | ✅ | ✅ |
| 視覺測試 | ❌ | ✅ |
| 快照測試 | ✅ | ❌ |

來源：[https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/migration-guide](https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/migration-guide)

### 4.2 執行 Vitest 測試

```bash
# 執行所有測試
npm run test

# 監聽模式（watch mode）
npm run test:watch

# 執行 Storybook UI 的 stories 作為測試
npm run storybook:vitest
```

### 4.3 Vitest Browser Mode

使用 Vitest Browser Mode 模擬使用者互動：

```javascript
// 範例：組件測試
import { render } from '@testing-library/react'
import MyButton from './MyButton'

test('MyButton renders correctly', () => {
  const { getByRole } = render(<MyButton />)
  const button = getByRole('button')
  expect(button).toBeInTheDocument()
})
```

## 五、驗證測試 (Validation)

### 5.1 視覺測試（Visual Tests）

使用 Chromatic 進行視覺回歸測試：

```bash
# 安裝 Chromatic addon
npx storybook add @chromatic-com/storybook
```

**功能**：
- 自動擷取每個 story 的快照 [來源：https://storybook.js.org/docs/writing-tests/visual-testing](https://storybook.js.org/docs/writing-tests/visual-testing)
- 與基準線（baseline）比較 [來源：https://storybook.js.org/docs/writing-tests/visual-testing](https://storybook.js.org/docs/writing-tests/visual-testing)
- 檢查組件外觀變化 [來源：https://storybook.js.org/docs/writing-tests/visual-testing](https://storybook.js.org/docs/writing-tests/visual-testing)
- 大規模功能測試無需撰寫測試程式碼 [來源：https://storybook.js.org/docs/writing-tests/visual-testing](https://storybook.js.org/docs/writing-tests/visual-testing)

### 5.2 Chromatic 視覺測試配置

```bash
# 安裝 Chromatic 套件
npm install -D @chromatic-com/storybook
```

**前置要求**：
- Chromatic 帳號已配置
- 訪問 Chromatic 專案權限
- Storybook 7.6 或更新版本 [來源：https://storybook.js.org/addons/@chromatic-com/storybook](https://storybook.js.org/addons/@chromatic-com/storybook)

### 5.3 可訪問性測試（Accessibility）

使用 a11y addon 測試組件可訪問性：

```bash
# 安裝 a11y addon
npx storybook add @storybook/addon-a11y
```

**功能**：
- 測試組件是否符合無障礙標準 [來源：https://storybook.js.org/docs/writing-tests/accessibility-testing](https://storybook.js.org/docs/writing-tests/accessibility-testing)
- 自動檢測常見問題 [來源：https://storybook.js.org/docs/writing-tests/accessibility-testing](https://storybook.js.org/docs/writing-tests/accessibility-testing)
- 基於 Deque 的 axe-core 庫，可自動檢測高達 57% 的 WCAG 問題 [來源：https://storybook.js.org/docs/writing-tests/accessibility-testing](https://storybook.js.org/docs/writing-tests/accessibility-testing)
- 與 Vitest addon 整合運行 [來源：https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/migration-guide](https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/migration-guide)

### 5.4 完整的測試流程

```bash
# 1. 執行組件測試
npm run test

# 2. 執行視覺測試（Chromatic）
npx chromatic

# 3. 執行可訪問性測試
npx storybook build --test

# 4. 整合測試（所有測試一起執行）
npx storybook test run
```

## 六、CLI 工具與命令

### 6.1 主要 CLI 命令

| 命令 | 說明 |
|------|------|
| `storybook tools docs list` | 列出所有組件與文件條目 |
| `storybook tools docs show` | 顯示組件屬性與使用範例 |
| `storybook tools stories changed` | 列出新增、修改或受未提交變更影響的 stories |
| `storybook tools test run` | 執行 stories 測試，包含可訪問性檢查 |
| `storybook tools review create` | 發布受變更影響的 stories 審閱 |

### 6.2 技能安裝（AI Agent）

```bash
# 安裝 Storybook 技能（供 AI Agent 使用）
npx storybook automigrate skills
```

**技能功能**：
- 提供 AI Agent 如何與 Storybook 互動的指示
- 支援大多數 AI Agent
- 透過閱讀技能檔案學習 Storybook 操作方式

## 七、Addons（外掛套件）

### 7.1 核心 Addons

| Addon | 功能 |
|-------|------|
| `@storybook/addon-docs` | 為組件添加高品質文件 |
| `@storybook/addon-a11y` | 測試組件可訪問性 |
| `@storybook/addon-links` | 建立 story 之間連結 |
| `@storybook/addon-vitest` | 在 Vitest 瀏覽器模式中執行 stories |
| `@chromatic-com/storybook` | 視覺測試（配合 Chromatic） |
| `@storybook/addon-themes` | 從工具列切換組件主題 |
| `@storybook/addon-mcp` | 在本地 Storybook 運行 MCP server |

### 7.2 安裝 Addon

```bash
# 使用 CLI 安裝
npx storybook add <package>

# 直接 npm 安裝
npm install -D @storybook/addon-vitest
npx storybook add @storybook/addon-vitest
```

## 八、開發環境設置（Contributing）

### 8.1 本地開發環境

```bash
# 進入 Storybook 倉庫根目錄
cd path/to/your/storybook/fork

# 安裝依賴
yarn

# 啟動開發環境
yarn start
```

### 8.2 監聽模式編譯

```bash
# 在 code/ 目錄中
cd path/to/your/storybook/fork/code

# 監聽模式編譯指定套件
yarn build --watch react core-server api addon-docs
```

### 8.3 測試

```bash
# 執行所有測試
yarn test

# 監聽模式執行測試
yarn test:watch

# 執行 Storybook UI 的 stories 測試
yarn storybook:vitest
```

## 九、參考文獻

### 9.1 官方文件

1. **Storybook 官方安裝指南**
   - https://storybook.js.org/docs/get-started/install
   - https://storybook.js.org/docs/get-started/setup

2. **Storybook 官方測試指南**
   - https://storybook.js.org/docs/writing-tests
   - https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/index
   - https://storybook.js.org/docs/writing-tests/visual-testing

3. **Chromatic 視覺測試**
   - https://www.chromatic.com/docs/vitest/
   - https://storybook.js.org/addons/@chromatic-com/storybook

### 9.2 中文資源

1. **Storybook 中文安裝指南**
   - https://storybook.org.cn/docs/get-started/install

2. **前端工程日記 - Storybook 教學**
   - https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function

3. **Storybook React 教學（繁體中文）**
   - https://storybook.js.org/tutorials/intro-to-storybook/react/zh-TW/get-started/

### 9.3 GitHub 倉庫

1. **Storybook 官方倉庫**
   - https://github.com/storybookjs/storybook

2. **Storybook 貢獻指南**
   - https://github.com/storybookjs/storybook/blob/main/CONTRIBUTING.md

## 十、注意事項

### 10.1 Windows 使用者

- Windows 使用者需啟用 Windows Subsystem for Linux (WSL)
- 所有命令應在具有管理員權限的終端機中執行

### 10.2 版本相容性

- Storybook 10.x 需要 Node.js 20.19+ 或 22.12+
- 若使用舊版 Node.js（20.0-20.18），需先升級或退回 Storybook 9.0.0 之前版本

### 10.3 瀏覽器相容性

- 公司內網若使用舊版瀏覽器，可考慮退回 Storybook 9.0.0 之前版本
- 或確認瀏覽器版本符合最低要求

## 結論

本報告提供了 Storybook 的完整安裝、測試與驗證流程。透過 Vitest addon 進行組件測試，Chromatic 進行視覺測試，a11y addon 進行可訪問性測試，可以確保組件的品質與相容性。建議使用者先確認 Node.js 版本與瀏覽器支援，然後使用 `npm create storybook@latest` 快速開始。

## 查證結果摘要

本報告內容已透過 `source_check` 和 `web_search` 工具進行驗證：

### 驗證項目

1. **安裝命令**：`npm create storybook@latest` 自動偵測框架並提供最佳配置
   - 狀態：**已驗證**
   - 來源：[https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function](https://blog.hipro.cc/frontend-dev/blog/2026-11-19/storybook-tutorial-10-node-20-19-vitest-addon-a11y-test-play-function)

2. **Node.js 版本要求**：20.19+ 或 22.12+，npm 10+，pnpm 9+
   - 狀態：**已驗證**
   - 來源：[https://github.com/storybookjs/storybook/blob/main/MIGRATION.md](https://github.com/storybookjs/storybook/blob/main/MIGRATION.md)

3. **Vitest addon 功能**：允許在 Storybook 中測試組件，計算覆蓋率，支援可訪問性測試
   - 狀態：**已驗證**
   - 來源：[https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/index](https://storybook.js.org/docs/writing-tests/integrations/vitest-addon/index)

4. **Chromatic addon 功能**：用於視覺測試，自動擷取 story 快照並與基準線比較
   - 狀態：**已驗證**
   - 來源：[https://storybook.js.org/docs/writing-tests/visual-testing](https://storybook.js.org/docs/writing-tests/visual-testing)

5. **可訪問性測試**：基於 axe-core 庫，可自動檢測高達 57% 的 WCAG 問題
   - 狀態：**已驗證**
   - 來源：[https://storybook.js.org/docs/writing-tests/accessibility-testing](https://storybook.js.org/docs/writing-tests/accessibility-testing)

### 參考網址總覽

所有參考網址已列於「參考文獻」章節，包含官方文件、中文資源及 GitHub 倉庫連結。
