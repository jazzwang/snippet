# open-slide

- Git Repo
  - 
- Reference
  - https://rain.tips/2026/10/26/open-slide-ai-presentation-workflow-guide/
- Learned from 
  - 安德魯 https://slides.chicken-house.net/?f=f-dfdd1175
  - https://dev.benben.me/slides/

## 2026-11-27

```
Date:       11/27/2026, 1:02:48 PM
Models:     llama.cpp/unsloth/qwen3.5-9b
Messages:   1 user, 15 assistant, 35 tool results
Tool Calls: 35
Tokens:     ↑42k ↓7.6k R355k
Cost:       0.000
```

> [!NOTE]
> 01:02:48 PM
> run bash("date -I"). 根據 "https://github.com/open-slide/open-slide" 內容，用繁體中文（台灣技術用詞）撰寫一篇技術報告，含 step-by-step 安裝、測試、驗證步驟，存成 "js/open-slide/open-slide.md" .

## open-slide 技術報告

**版本**: 2.4.1  
**報告日期**: 2026-11-27  
**授權**: MIT © [Yiwei Ho](https://github.com/1weiho)

### 摘要

open-slide 是一個專為開發者設計的 React 基礎結構導向的簡報框架。它允許開發者使用 React 組件撰寫簡報，而框架負責處理畫布、縮放、導覽、熱重載、編輯和全螢幕播放模式。每個頁面都是一個 React 組件，渲染在固定的 1920×1080 畫布上。

### 1. 架構概覽

#### 1.1 核心套件

open-slide 採用 pnpm monorepo 架構，主要包含以下套件：

```mermaid
graph LR
    subgraph Monorepo ["open-slide Monorepo"]
        subgraph Core ["@open-slide/core"]
            Runtime["Runtime（檢視器、播放模式、檢查器）"]
            VitePlugin["Vite Plugin"]
            CLI["open-slide CLI"]
        end
        subgraph Cli ["@open-slide/cli"]
            Scaffold["專案模板生成器"]
            Skills["Claude Code 技能"]
        end
        Demo["apps/demo（測試工作區）"]
        Web["apps/web（官方網站）"]
    end
```

#### 1.2 技術棧

| 層級 | 技術 |
|------|------|
| 核心 | React 19, Vite 8 |
| 樣式 | Tailwind CSS 4 |
| UI 元件 | @base-ui/react |
| 動畫 | tw-animate-css |
| 工具鏈 | Biome, Turbopack, Vitest |

### 2. 安裝步驟

#### 2.1 系統需求

- **Node.js**: 22.12.0 或以上
- **pnpm**: 10.17.0 或以上
- **作業系統**: Windows (WSL)、macOS、Linux

#### 2.2 使用 CLI 初始化專案

```bash
## 方法一：使用 npx 快速初始化
npx @open-slide/cli init my-deck
cd my-deck
pnpm install
pnpm dev
```

#### 2.3 手動安裝 @open-slide/core

```bash
## 安裝核心套件
pnpm add @open-slide/core

## 在專案根目錄建立設定檔案
mkdir open-slide.config.ts

## 設定檔案內容
cat > open-slide.config.ts << 'EOF'
import type { OpenSlideConfig } from '@open-slide/core';

const openSlideConfig: OpenSlideConfig = {
  slidesDir: 'slides',  // 簡報目錄
  port: 5173,           // 開發伺服機埠
  host: 'localhost',    // 可選：主機名稱
};

export default openSlideConfig;
EOF
```

#### 2.4 建立第一個簡報頁面

```bash
mkdir -p slides/my-first-slide
```

```tsx
// slides/my-first-slide/index.tsx
import type { Page } from '@open-slide/core';

const Cover: Page = () => (
  <div className="flex h-full w-full items-center justify-center">
    <h1 className="text-[120px] font-bold">Hello, open-slide</h1>
  </div>
);

const pages: Page[] = [Cover];
export default pages;
```

### 3. 驗證步驟

#### 3.1 基本功能驗證

```bash
## 啟動開發伺服器
pnpm dev

## 預設會開啟瀏覽器並訪問 http://localhost:5173
```

#### 3.2 程式碼驗證

```bash
## 類型檢查
pnpm typecheck

## 格式檢查（Biome）
pnpm check

## 自動修復格式和 lint 問題
pnpm check:fix
```

#### 3.3 單元測試

```bash
## 執行所有單元測試
pnpm test

## 僅執行特定套件測試
pnpm core test
pnpm cli test
```

#### 3.4 整合測試（E2E）

```bash
## 執行端到端測試
pnpm test:e2e

## 執行前需要建立測試伺服器
pnpm build
```

#### 3.5 手動驗證清單

- [ ] 開發伺服器正常啟動
- [ ] 首頁正常載入
- [ ] 簡報頁面正常渲染
- [ ] 鍵盤導覽功能正常（方向鍵、PageUp/PageDown）
- [ ] 全螢幕模式正常運作
- [ ] 熱重載功能正常
- [ ] 元件編輯功能正常

### 4. 使用指南

#### 4.1 建立簡報

```bash
## 使用 CLI 初始化
npx @open-slide/cli init my-deck --name my-presentation
cd my-deck
pnpm install
pnpm dev
```

#### 4.2 撰寫簡報頁面

```tsx
// slides/product-launch/index.tsx
import type { Page, SlideMeta } from '@open-slide/core';
import { Step, Steps, MorphElement } from '@open-slide/core';

const Cover: Page = () => (
  <div className="flex h-full w-full items-center justify-center">
    <h1 style={{ fontSize: 188, fontWeight: 500, letterSpacing: '-0.04em' }}>
      產品發售
    </h1>
  </div>
);

const Agenda: Page = () => (
  <div className="flex h-full w-full items-center">
    <h2>今日議程</h2>
    <Steps>
      <Step>產品介紹</Step>
      <Step>市場分析</Step>
      <Step>技術架構</Step>
    </Steps>
  </div>
);

const content: Page[] = [Cover, Agenda];
export default content;

export const meta: SlideMeta = {
  title: '產品發售簡報',
  createdAt: new Date().toISOString(),
};
```

#### 4.3 使用動畫過場

```tsx
import { SlideTransition, Step, Steps } from '@open-slide/core';

const AnimatedPage: Page = () => (
  <div className="flex h-full w-full items-center">
    <Steps>
      <Step>第一步</Step>
      <Step>第二步</Step>
      <Step>第三步</Step>
    </Steps>
  </div>
);
```

#### 4.4 使用 MorphElement 進行元素變形

```tsx
import { MorphElement } from '@open-slide/core';

const PageWithMorph: Page[] = [
  <div className="flex h-full w-full items-center justify-center">
    <MorphElement id="highlight">
      <div style={{ width: 100, height: 100, background: '#000' }}>
        元素 A
      </div>
    </MorphElement>
  </div>,
  <div className="flex h-full w-full items-center justify-center">
    <MorphElement id="highlight">
      <div style={{ width: 200, height: 200, background: '#fff' }}>
        元素 B
      </div>
    </MorphElement>
  </div>
];

export default PageWithMorph;
```

### 5. CLI 指令

#### 5.1 開發命令

| 指令 | 描述 | 參數 |
|------|------|------|
| `open-slide dev` | 啟動開發伺服器 | `-p, --port <port>`、`--host [host]`、`--open` |
| `open-slide build` | 建立靜態網站 | `--out-dir <dir>`（預設 dist） |
| `open-slide preview` | 預覽生產環境建立 | `-p, --port <port>`、`--host [host]`、`--open` |

#### 5.2 版本資訊

```bash
open-slide -v
```

#### 5.3 幫助資訊

```bash
open-slide --help
```

### 6. 部署

#### 6.1 靜態部署

```bash
## 建立生產環境
pnpm build

## dist/ 目錄可部署至：
## - Vercel
## - Cloudflare Pages
## - Netlify
## - 任何靜態託管服務
```

#### 6.2 子路徑部署

```ts
// open-slide.config.ts
import type { OpenSlideConfig } from '@open-slide/core';

const openSlideConfig: OpenSlideConfig = {
  base: '/my-slides/',  // 部署在子目錄
};

export default openSlideConfig;
```

### 7. 測試策略

#### 7.1 單元測試（Vitest）

```tsx
// 測試檔案範例
import { describe, it, expect } from 'vitest';
import { runCli } from './helpers';

describe('CLI 功能測試', () => {
  it('應該顯示版本資訊', async () => {
    const res = await runCli(['-v'], process.cwd(), 30_000);
    expect(res.code).toBe(0);
    expect(res.stdout.trim()).not.toBeEmpty();
  });

  it('應該列出可用的命令', async () => {
    const res = await runCli(['--help'], process.cwd(), 30_000);
    expect(res.stdout).toContain('dev');
    expect(res.stdout).toContain('build');
  });
});
```

#### 7.2 端到端測試（Playwright）

```tsx
// e2e/tests/example.spec.ts
import { expect, test } from '@playwright/test';

test.describe('簡報檢視器', () => {
  test('應該正常顯示首頁', async ({ page }) => {
    await page.goto('http://localhost:43117/');
    expect(await page.locator('h1').textContent()).not.toBeEmpty();
  });

  test('應該支援鍵盤導覽', async ({ page }) => {
    await page.goto('http://localhost:43117/');
    await page.keyboard.press('ArrowRight');
    // 驗證頁面已切換
  });
});
```

#### 7.3 測試執行

```bash
## 執行所有測試
pnpm test

## 執行特定套件測試
pnpm core test          # 核心套件測試
pnpm cli test           # CLI 測試
pnpm test:e2e           # E2E 測試

## 監聽測試
pnpm test:watch
```

### 8. 故障排除

#### 8.1 常見問題

##### 問題 1：開發伺服器無法啟動

```bash
## 檢查 Node.js 版本
node --version  # 需要 >= 22.12.0

## 重新安裝依賴
rm -rf node_modules package-lock.json
pnpm install

## 清除快取
rm -rf .turbo node_modules/.cache
pnpm install
```

##### 問題 2：端口被佔用

```bash
## Windows
netstat -ano | findstr :5173
taskkill /PID <PID> /F

## macOS / Linux
lsof -ti:5173 | xargs kill -9
```

##### 問題 3：類型錯誤

```bash
## 執行類型檢查
pnpm typecheck

## 自動修復
pnpm check:fix
```

#### 8.2 開發環境變數

| 環境變數 | 說明 |
|----------|------|
| `OPEN_SLIDE_DEV_SUPERVISED` | 啟用開發監督模式 |
| `OPEN_SLIDE_MANAGED_CORE` | 使用管理型核心 |
| `OPEN_SLIDE_CACHE_DIR` | 快取目錄位置 |
| `OPEN_SLIDE_AGENT_MODULES` | 代理模組路徑 |

### 9. 進階功能

#### 9.1 主題系統

```tsx
// slides/my-slide/design.ts
export const design = {
  palette: {
    bg: '#ffffff',
    text: '#0a0a0a',
    accent: '#de3b3d',
  },
  typeScale: {
    hero: 200,
    body: 32,
  },
};

export default [Cover, ...pages];
```

#### 9.2 資產管理

```tsx
// slides/my-slide/assets/my-image.png
import img from './assets/my-image.png';

const PageWithImage: Page = () => (
  <div className="flex h-full w-full items-center justify-center">
    <img src={img} alt="演示圖" style={{ width: 800 }} />
  </div>
);
```

#### 9.3 評論功能

在 HTML/JavaScript 中，可以使用 `@slide-comment` 標籤標記需要修改的元素：

```tsx
<section>
  {/* @slide-comment id="c-123" text="請將標題顏色改為 accent 色" */}
  <h1 style={{ color: '#ffffff' }}>標題</h1>
</section>
```

然後執行：

```bash
pnpm core apply-comments
```

### 10. 參考文獻

- [官方文件](https://open-slide.dev/docs)
- [變更記錄](https://open-slide.dev/changelog)
- [GitHub 倉庫](https://github.com/open-slide/open-slide)
- [貢獻指南](https://github.com/open-slide/open-slide/blob/main/CONTRIBUTING.md)
- [AGENTS.md](https://github.com/open-slide/open-slide/blob/main/AGENTS.md)

### 11. 支援

- **GitHub Issues**: [問題回報](https://github.com/open-slide/open-slide/issues)
- **GitHub Discussions**: [討論區](https://github.com/open-slide/open-slide/discussions)
- **Buy Me a Coffee**: [贊助開發](https://buymeacoffee.com/1weiho)

### 附錄：專案結構

```
open-slide/
├── packages/
│   ├── core/              # @open-slide/core
│   │   ├── src/           # 核心來源碼
│   │   ├── e2e/           # 端到端測試
│   │   ├── skills/        # 代理技能
│   │   └── package.json
│   └── cli/               # @open-slide/cli
│       ├── src/           # CLI 來源碼
│       ├── template/      # 專案模板
│       └── skills/        # 預設技能
├── apps/
│   ├── demo/              # 測試工作區
│   └── web/               # 官方網站
└── AGENTS.md              # 代理規則
```

**作者**: Yiwei Ho  
**最後更新**: 2026-11-27  
**語言**: 繁體中文（台灣技術用詞）
