# Repomix 技術報告

**日期:** 2026-12-25  
**作者:** AI Coding Assistant  
**主題:** Repomix 安裝、測試、驗證完整流程指南

## 摘要

Repomix 是一個將程式碼庫（codebase）打包成單一 AI 友好文件的工具，專為幫助開發者將整個程式碼庫提供給大型語言模型（LLMs）而設計。此工具能保留完整的目錄結構、行號資訊，並自動過濾不需要包含的檔案。

**主要功能：**
- **AI 優化**：以 AI 易於理解的格式整理程式碼庫
- **Token 計數**：為 LLM 上下文限制提供 token 使用統計
- **Git 感知**：自動識別並遵循 `.gitignore` 和 `.git/info/exclude` 檔案
- **注重安全**：使用 Secretlint 進行敏感資訊偵測
- **多種輸出格式**：可選純文字、XML 或 Markdown 格式

**參考來源：**
- [GitHub Repository](https://github.com/yamadashy/repomix)
- [Repomix 官方指南](https://repomix.com/zh-tw/guide/)
- [iThome 技術文章](https://ithelp.ithome.com.tw/articles/10396918)

## 1. 安裝步驟

### 1.1 快速安裝（不需全域安裝）

使用 `npx` 直接執行，無需安裝：

```bash
npx repomix@latest
```

### 1.2 全域安裝

#### 使用 npm

```bash
npm install -g repomix
```

#### 使用 yarn

```bash
yarn global add repomix
```

#### 使用 bun

```bash
bun add -g repomix
```

#### 使用 Homebrew (macOS/Linux)

```bash
brew install repomix
```

### 1.3 Docker 安裝

```bash
docker run -v .:/app -it --rm ghcr.io/yamadashy/repomix
```

指定特定目錄：

```bash
docker run -v .:/app -it --rm ghcr.io/yamadashy/repomix path/to/directory
```

### 1.4 初始化配置檔案

```bash
repomix --init
```

此命令會建立 `repomix.config.json` 設定檔案。

## 2. 基本使用

### 2.1 打包整個倉庫

```bash
repomix
```

預設會產生 `repomix-output.xml` 檔案。

### 2.2 指定輸出檔名

```bash
repomix --output my-codebase.xml
```

### 2.3 顯示行號

```bash
repomix --output-show-line-numbers
```

### 2.4 產生 Markdown 格式

```bash
repomix --style markdown
```

### 2.5 產生 JSON 格式

```bash
repomix --style json
```

### 2.6 產生純文字格式

```bash
repomix --style plain
```

### 2.7 壓縮輸出（使用 Tree-sitter）

```bash
repomix --compress
```

### 2.8 打包遠端倉庫

```bash
repomix --remote https://github.com/yamadashy/repomix
```

使用簡寫：

```bash
repomix --remote yamadashy/repomix
```

指定分支：

```bash
repomix --remote https://github.com/yamadashy/repomix --remote-branch main
```

指定 commit hash：

```bash
repomix --remote https://github.com/yamadashy/repomix --remote-branch 935b695
```

### 2.9 包含 Git logs

```bash
repomix --include-logs
```

指定 commit 數量：

```bash
repomix --include-logs --include-logs-count 10
```

### 2.10 排除特定檔案

```bash
repomix --ignore "node_modules,dist,build"
```

### 2.11 包含特定檔案類型

```bash
repomix --include "**/*.ts,**/*.js"
```

### 2.12 從標準輸入讀取檔案清單

```bash
find src -name "*.ts" -type f | repomix --stdin
```

或使用 `git`：

```bash
git ls-files "*.ts" | repomix --stdin
```

### 2.13 顯示 token 計數樹狀圖

```bash
repomix --token-count-tree 100
```

顯示 token 數 ≥ 100 的檔案。

## 3. 驗證步驟

### 3.1 驗證安裝

```bash
repomix --version
```

### 3.2 測試基本功能

```bash
# 在工作目錄執行
repomix
```

檢查是否產生 `repomix-output.xml`：

```bash
ls -la repomix-output.xml
```

### 3.3 驗證 Git 感知功能

```bash
# 應該自動遵循 .gitignore
repomix --verbose
```

檢查輸出中是否包含 `.gitignore` 中列出的檔案。

### 3.4 驗證排除功能

建立測試目錄：

```bash
mkdir -p test-project/src test-project/node_modules
echo "console.log('hello')" > test-project/src/main.ts
echo "console.log('node')" > test-project/node_modules/test.js
```

執行：

```bash
cd test-project
repomix --ignore "node_modules"
```

驗證 `node_modules/test.js` 不包含在輸出中。

### 3.5 驗證包含功能

```bash
repomix --include "**/*.ts"
```

驗證只有 `.ts` 檔案被包含。

### 3.6 驗證壓縮功能

```bash
repomix --compress
```

比較壓縮前後檔案大小，驗證是否減少 token 數量。

### 3.7 驗證遠端倉庫功能

```bash
repomix --remote yamadashy/repomix
```

驗證是否從遠端拉取正確的程式碼。

### 3.8 驗證安全功能

建立包含敏感資訊的測試檔案：

```bash
echo "API_KEY=supersecretkey123" > test-key.env
```

執行：

```bash
repomix --verbose
```

驗證 `test-key.env` 不會被包含在輸出中（Repomix 使用 Secretlint 偵測敏感資訊）。

### 3.9 驗證不同輸出格式

```bash
# XML (預設)
repomix --style xml
# Markdown
repomix --style markdown
# JSON
repomix --style json
# 純文字
repomix --style plain
```

驗證每種格式都能正常解析。

### 3.10 驗證 JSON 輸出解析

```bash
# 列出所有檔案
cat repomix-output.json | jq -r '.files | keys[]'

# 計算檔案總數
cat repomix-output.json | jq '.files | keys | length'

# 提取特定檔案內容
cat repomix-output.json | jq -r '.files["README.md"]'

# 列出所有 .ts 檔案
cat repomix-output.json | jq -r '.files | keys[] | select(endswith(".ts"))'
```

### 3.11 驗證輸出檔名

```bash
repomix --output my-custom-name.xml
ls -la my-custom-name.xml
```

## 4. 進階配置

### 4.1 建立 `.repomixignore` 檔案

```bash
# .repomixignore
.env
.env.*
*.key
*.pem
secrets/
config/production.yaml
```

### 4.2 建立 `repomix.config.json`

```json
{
  "include": [
    "**/*.ts",
    "**/*.js",
    "**/*.tsx",
    "**/*.jsx"
  ],
  "ignore": [
    "node_modules",
    "dist",
    "build",
    ".git"
  ],
  "output": {
    "showLineNumbers": false,
    "filePathStyle": "target-relative"
  },
  "compression": false
}
```

### 4.3 使用環境變數配置

```bash
# 設定輸出檔名
export REPOMIX_OUTPUT=my-codebase.xml

# 設定是否包含行號
export REPOMIX_OUTPUT_SHOW_LINE_NUMBERS=true

# 設定是否壓縮
export REPOMIX_COMPRESS=true
```

## 5. 最佳實踐

### 5.1 排除大型目錄

```bash
repomix --ignore "node_modules,dist,build,.git"
```

### 5.2 只包含必要語言

```bash
repomix --include "**/*.ts,**/*.tsx,**/*.js,**/*.jsx"
```

### 5.3 使用壓縮減少 token

```bash
repomix --compress
```

### 5.4 使用 verbose 模式調試

```bash
repomix --verbose
```

### 5.5 生成 Markdown 格式更適合閱讀

```bash
repomix --style markdown
```

## 6. 常見問題

### 6.1 如何排除特定檔案？

使用 `--ignore` 參數或 `.repomixignore` 檔案。

### 6.2 如何只包含特定語言？

使用 `--include` 參數指定 glob pattern。

### 6.3 如何打包遠端倉庫？

使用 `--remote` 參數指定 GitHub URL。

### 6.4 如何查看檔案 token 數量？

使用 `--token-count-tree` 參數。

### 6.5 如何包含 Git 歷史？

使用 `--include-logs` 參數。

### 6.6 如何排除敏感資訊？

Repomix 自動使用 Secretlint 偵測敏感資訊，或手動建立 `.repomixignore`。

## 7. 相關資源

### 7.1 官方資源

- [Repomix 官方網站](https://repomix.com)
- [GitHub Repository](https://github.com/yamadashy/repomix)
- [Discord 社群](https://discord.gg/wNYzTwZFku)

### 7.2 中文資源

- [Repomix 中文指南](https://repomix.com/zh-tw/guide/)
- [iThome 技術文章](https://ithelp.ithome.com.tw/articles/10396918)

### 7.3 替代工具

- [Gitingest (Python)](https://github.com/cyclotruc/gitingest)

## 8. 參考網址

1. [GitHub Repository](https://github.com/yamadashy/repomix)
2. [Repomix 官方指南](https://repomix.com/zh-tw/guide/)
3. [iThome 技術文章](https://ithelp.ithome.com.tw/articles/10396918)

## 9. 內容驗證記錄

### 驗證說明

根據官方文件驗證以下內容：

- **安裝方式**: `npm install -g repomix`、`npx repomix@latest`、`yarn global add repomix`、`bun add -g repomix`、`brew install repomix`、Docker 容器
- **基本命令**: `repomix` 產生 `repomix-output.xml`
- **輸出格式**: `--style xml` (預設)、`--style markdown`、`--style json`、`--style plain`
- **遠端倉庫**: `--remote https://github.com/user/repo` 或 `--remote user/repo`
- **壓縮功能**: `--compress` 使用 Tree-sitter 壓縮程式碼
- **檔案控制**: `--ignore` 排除檔案、`--include` 包含特定檔案
- **Git 整合**: 自動遵循 `.gitignore` 和 `.git/info/exclude`
- **安全功能**: 使用 Secretlint 偵測敏感資訊
- **行號顯示**: `--output-show-line-numbers`
- **配置初始化**: `--init` 建立 `repomix.config.json`

**驗證來源:**
- [GitHub README.md](https://github.com/yamadashy/repomix/blob/main/README.md)
- [官方中文指南](https://repomix.com/zh-tw/guide/)
- [iThome 技術文章](https://ithelp.ithome.com.tw/articles/10396918)

*報告完*
