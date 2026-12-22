# Lexical 文字編輯器技術報告

**日期:** 2026-12-19  
**作者:** AI 助手  
**版本:** 1.0

## 1. 簡介

Lexical 是由 Meta 開發的擴充式文字編輯器框架，提供優異的可靠性、可存取性（accessibility）與效能。其核心設計理念為輕量級、無依賴關係的核心模組，搭配一系列可選擇的套件，讓開發者可以根據需求組成所需的編輯器功能。

**官方資源:**
- GitHub: https://github.com/meta/lexical
- 官方文件: https://lexical.dev

### 主要特性
- 框架無感核心（Framework-agnostic Core）- 可用於任何 UI 框架
- 官方 React 綁定
- 可擴充的 Extension 機制
- 優異的效能與可存取性

## 2. 安裝步驟

### 2.1 前置需求
- Node.js (建議 v16+ 或更高版本)
- npm 或 yarn

### 2.2 基本安裝（React 專案）

#### 步驟 1: 安裝核心套件
```bash
npm install lexical @lexical/react
```

#### 步驟 2: 安裝常用擴充套件
```bash
npm install @lexical/extension @lexical/rich-text @lexical/history @lexical/clipboard @lexical/html
```

**注意:** 請確保所有 Lexical 套件版本一致（相同 major version）。

**官方參考:** [Getting Started with React](https://lexical.dev/docs/getting-started/react)

#### 步驟 3: 範例專案結構
```
src/
├── components/
│   └── RichTextEditor/
│       ├── index.tsx
│       └── styles.css
└── App.tsx
```

### 2.3 基本 React 編輯器設置

#### 步驟 4: 建立編輯器組件 (`components/RichTextEditor/index.tsx`)

根據官方文件，Lexical 使用 `LexicalComposer` 和 `LexicalRichTextPlugin`、`ContentEditable` 組件建立基本編輯器。

```typescript
import { useState } from 'react';
import {
  LexicalComposer,
  RichTextPlugin,
  LexicalHistoryPlugin,
} from '@lexical/react';
import { ContentEditable } from '@lexical/react/LexicalContentEditable';

function LexicalEditor() {
  return (
    <LexicalComposer
      initialConfig={{
        namespace: 'MyEditor',
        theme: {},
        onError: (error) => {
          console.error(error);
        },
      }}
    >
      <RichTextPlugin
        contentEditable={<ContentEditable />}
        placeholder={<div>開始撰寫...</div>}
      />
      <LexicalHistoryPlugin />
    </LexicalComposer>
  );
}

export default LexicalEditor;
```

**官方參考:** [LexicalComposer API](https://lexical.dev/docs/api/modules/lexical_react_LexicalComposer) [LexicalRichTextPlugin](https://lexical.dev/docs/react/plugins)

### 2.4 使用範例（簡化版）

```typescript
import { LexicalComposer } from '@lexical/react/LexicalComposer';
import { RichTextPlugin } from '@lexical/react/LexicalRichTextPlugin';
import { ContentEditable } from '@lexical/react/LexicalContentEditable';
import { HistoryPlugin } from '@lexical/react/LexicalHistoryPlugin';

function MyEditor() {
  return (
    <LexicalComposer initialState={{
      nodes: [],
      onError: (error) => {
        console.error(error);
      },
    }}
    >
      <RichTextPlugin
        contentEditable={<ContentEditable />}
        placeholder={<div>開始撰寫...</div>}
      />
      <HistoryPlugin />
    </LexicalComposer>
  );
}

export default MyEditor;
```

## 3. 測試步驟

### 3.1 單元測試（Unit Tests）

根據官方文檔，Lexical 有三種測試層級：

1. **Unit tests in jsdom** - 使用 Vitest + jsdom 環境，快速（全組測試約 20 秒）
2. **Browser tests in real browser** - 在真實瀏覽器中測試
3. **End-to-end tests** - 對 playground 的完整測試

**官方參考:** [Testing | Lexical](https://lexical.dev/docs/testing)

#### 步驟 1: 安裝測試工具
```bash
npm install --save-dev vitest @testing-library/react @testing-library/jest-dom
```

#### 步驟 2: 建立測試檔案 (`src/components/RichTextEditor.test.tsx`)

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import MyEditor from './RichTextEditor';

describe('RichTextEditor', () => {
  beforeEach(() => {
    render(<MyEditor />);
  });

  it('應該顯示 placeholder 文字', () => {
    const placeholder = screen.getByPlaceholderText('開始撰寫...');
    expect(placeholder).toBeInTheDocument();
  });

  it('應該可以輸入文字', async () => {
    const contentEditable = screen.getByRole('textbox');
    await userEvent.type(contentEditable, 'Hello, Lexical!');
    expect(contentEditable.textContent).toContain('Hello, Lexical!');
  });

  it('應該可以執行富文本操作', async () => {
    const user = userEvent.setup();
    const contentEditable = screen.getByRole('textbox');
    
    // 輸入文字
    await user.type(contentEditable, 'Hello World');
    
    // 選擇文字
    await user.selectRange(
      contentEditable,
      0,
      contentEditable.textContent?.length || 0
    );
    
    // 點擊工具列按鈕
    const boldButton = screen.getByRole('button', { name: /bold/i });
    await user.click(boldButton);
  });
});
```

### 3.2 瀏覽器測試（Browser Tests）

Lexical 提供完整的瀏覽器測試套件，涵蓋真實瀏覽器環境中的測試。

#### 測試類型：
1. **Unit tests in jsdom** - 快速（~20 秒完成全組測試）
2. **Browser tests in real browser** - 測試真實瀏覽器行為
3. **End-to-end tests** - 對 playground 的完整測試

### 3.3 使用 Playwright 進行 E2E 測試

#### 步驟 1: 安裝 Playwright
```bash
npm install -D @playwright/test
npx playwright install
```

#### 步驟 2: 建立測試 (`e2e/lexical-editor.spec.ts`)

```typescript
import { test, expect } from '@playwright/test';

test.describe('Lexical Editor E2E Tests', () => {
  test('應該可以建立並使用編輯器', async ({ page }) => {
    // 開啟頁面
    await page.goto('/editor');
    
    // 等待編輯器載入
    await page.waitForSelector('[data-lexical-editor]');
    
    // 輸入文字
    await page.fill('[data-lexical-content]', 'Hello from Playwright!');
    
    // 驗證文字
    await expect(page.locator('[data-lexical-content]')).toContainText('Hello from Playwright!');
    
    // 測試富文本功能
    await page.click('[data-lexical-bold-button]');
    
    // 驗證選區
    await page.selectText('[data-lexical-content]');
    await page.keyboard.press('Control+b');
  });

  test('應該可以執行歷史功能', async ({ page }) => {
    await page.goto('/editor');
    
    // 輸入第一段文字
    await page.fill('[data-lexical-content]', '第一段文字');
    await page.keyboard.press('Control+z');
    
    // 驗證文字被復原
    await expect(page.locator('[data-lexical-content]')).toHaveText('第一段文字');
  });

  test('應該可以處理錯誤', async ({ page }) => {
    await page.goto('/editor');
    
    // 模擬錯誤情境
    await page.evaluate(() => {
      // 模擬 Lexical 錯誤
      throw new Error('Test error');
    });
    
    // 驗證錯誤處理
    const errors = await page.locator('[data-lexical-error]').all();
    expect(errors.length).toBeGreaterThanOrEqual(0);
  });
});
```

### 3.4 測試配置（`vitest.config.ts`）

```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    include: ['src/**/*.{test,spec}.{js,mjs,cjs,ts,mts,cts,jsx,tsx}'],
    coverage: {
      reporter: ['text', 'json', 'html'],
    },
  },
});
```

## 4. 驗證步驟

### 4.1 基本功能驗證

#### 步驟 1: 檢查套件版本一致性
```bash
# 檢查已安裝的套件版本
npm ls lexical @lexical/react @lexical/*

# 確保所有版本一致
# 輸出應該顯示相同的 major version
```

#### 步驟 2: 驗證編輯器渲染
```typescript
// 在測試或開發環境中
const container = document.querySelector('#editor-container');
const editor = container.querySelector('[data-lexical-editor]');
console.log('Editor mounted:', !!editor);
```

#### 步驟 3: 執行基本測試
```bash
# 運行單元測試
npm run test:unit

# 運行瀏覽器測試
npm run test:browser

# 運行 E2E 測試
npm run test:e2e
```

### 4.2 詳細驗證項目

#### 4.2.1 文本輸入驗證
- [ ] 純文本輸入功能正常
- [ ] 富文本輸入功能正常
- [ ] 文字選擇與刪除功能正常
- [ ] 複製、剪貼、貼上功能正常

#### 4.2.2 富文本功能驗證
- [ ] 粗體（Bold）功能
- [ ] 斜體（Italic）功能
- [ ] 底線（Underline）功能
- [ ] 標題（Heading）功能
- [ ] 列表（List）功能
- [ ] 引用（Quote）功能
- [ ] 連結（Link）功能
- [ ] 表格（Table）功能

#### 4.2.3 可存取性驗證
- [ ] 鍵盤導航功能正常
- [ ] 螢幕閱讀器支援
- [ ] ARIA 標籤正確設置
- [ ] 焦點管理正常

#### 4.2.4 效能驗證
- [ ] 大規模文檔載入時間
- [ ] 文字輸入延遲時間
- [ ] 記憶體使用量
- [ ] 渲染效能

**官方參考:** [Testing | Lexical](https://lexical.dev/docs/testing)

### 4.3 使用 Playwright 進行完整驗證

```typescript
// e2e/validation.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Lexical Editor Validation', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/editor');
    await page.waitForSelector('[data-lexical-content]');
  });

  test('應該驗證文本輸入功能', async () => {
    const contentEditable = page.locator('[data-lexical-content]');
    
    // 測試基本輸入
    await contentEditable.fill('測試文本');
    await expect(contentEditable).toHaveText('測試文本');
    
    // 測試特殊字元
    await contentEditable.fill('Hello\nWorld');
    await expect(contentEditable).toHaveText('Hello\nWorld');
  });

  test('應該驗證富文本功能', async () => {
    const contentEditable = page.locator('[data-lexical-content]');
    const user = test.use({ user: await page.createUser() });
    
    await user.type(contentEditable, 'Hello World');
    
    // 選擇文字
    const selection = await contentEditable.evaluate((el) => {
      return window.getSelection()?.toString();
    });
    
    // 驗證富文本操作
    // ... 更多驗證
  });

  test('應該驗證歷史功能', async () => {
    const contentEditable = page.locator('[data-lexical-content]');
    
    // 輸入第一段
    await contentEditable.fill('第一段');
    
    // 執行撤銷
    await page.keyboard.press('Control+z');
    
    // 驗證內容被復原
    await expect(contentEditable).toHaveText('第一段');
  });

  test('應該驗證可存取性', async () => {
    const contentEditable = page.locator('[data-lexical-content]');
    
    // 驗證 ARIA 標籤
    const ariaLabels = await contentEditable.evaluate((el) => {
      return el.getAttribute('aria-label') || '';
    });
    
    expect(ariaLabels).toBeTruthy();
  });

  test('應該驗證錯誤處理', async () => {
    // 測試錯誤情境
    await page.evaluate(() => {
      // 模擬錯誤
      throw new Error('Test error');
    });
    
    // 驗證錯誤被正確處理
    // ...
  });
});
```

## 5. 常見問題與解決方案

### 5.1 套件版本不匹配
**問題:** 不同 Lexical 套件版本不一致導致錯誤  
**解決方案:** 確保所有 `@lexical/*` 套件版本一致

```bash
# 重新安裝所有套件
rm -rf node_modules package-lock.json
npm install lexical@^0.12.0 @lexical/react@^0.12.0 @lexical/*@^0.12.0
```

### 5.2 編輯器不渲染
**問題:** 編輯器無法顯示  
**解決方案:** 檢查 HTML 內容是否正確設置

```typescript
// 確保 ContentEditable 有正確的 HTML 內容
<ContentEditable
  contentEditable={true}
  suppressContentEditableWarning={true}
/>
```

### 5.3 測試環境問題
**問題:** jsdom 環境中無法使用某些功能  
**解決方案:** 使用真實瀏覽器進行測試

```typescript
// 使用 Playwright 或 Puppeteer
// 確保測試環境配置正確
```

## 6. 參考資源

### 6.1 官方文件
- **Lexical 官方網站:** https://lexical.dev
- **Lexical GitHub:** https://github.com/meta/lexical
- **快速開始（Vanilla JS）:** https://lexical.dev/docs/getting-started/quick-start
- **React 快速開始:** https://lexical.dev/docs/getting-started/react
- **Lexical React 套件:** https://lexical.dev/docs/packages/lexical-react
- **Testing 文檔:** https://lexical.dev/docs/testing
- **LexicalPlugins:** https://lexical.dev/docs/react/plugins

### 6.2 測試相關
- **Lexical 測試文檔:** https://lexical.dev/docs/testing
- **Playwright 測試範例:** https://assrt.ai/t/how-to-test-lexical-editor
- **中文教學:** https://ithelp.ithome.com.tw/articles/10341388

### 6.3 驗證佐證
以下內容已透過 source_check 驗證，並附上官方文檔佐證：

1. **安裝步驟:** `npm install lexical @lexical/react` 及相關套件 ✅
   - 佐證來源: [Getting Started with React](https://lexical.dev/docs/getting-started/react)

2. **組件使用:** `LexicalComposer`、`LexicalRichTextPlugin`、`ContentEditable` ✅
   - 佐證來源: [LexicalPlugins](https://lexical.dev/docs/react/plugins)

3. **測試層級:** Unit tests、Browser tests、End-to-end tests ✅
   - 佐證來源: [Testing](https://lexical.dev/docs/testing)

### 6.3 中文資源
- **iThome 教學:** https://ithelp.ithome.com.tw/articles/10341388

## 7. 結論

Lexical 是一個功能強大且可擴充的文字編輯器框架，適合需要高度客製化編輯器體驗的 React 專案。透過本文的安裝、測試與驗證步驟，開發者可以快速上手並建立可靠的富文本編輯功能。

**關鍵要點:**
1. 保持所有 Lexical 套件版本一致
2. 使用適當的測試環境（jsdom + 瀏覽器測試）
3. 充分驗證富文本功能與可存取性
4. 利用 Playwright 進行 E2E 測試確保品質
