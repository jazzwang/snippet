# Saetta 技術報告

**報告日期**: 2026-12-13  
**版本**: 0.41.10+  
**授權**: MIT License

## 概述

Saetta 是一款專為 Apple Silicon Mac 設計的在地編程 Agent，將大語言模型內嵌於單一進程中運行，無需 Python、Node.js 或外部伺服器。Saetta 是 pi 的 C 語言移植版，內建自帶推理引擎，將模型運行於同一進程內。

### 主要特性

- **單一 3 MB 二進製檔**: 內建推理引擎，無需 Python、Node.js 或伺服器
- **Apple Silicon 優化**: 支援 M1 至 M5，需 32 GB 或更多記憶體
- **多模型支援**: Qwen4-35B-A3B、Qwen3.8、Ternary Bonsai 2.5、Inkling 2 Mini、Ornith-1.5、DeepSeek-V4.1-Flash
- **高性能**: 比 pi 快 1.6 倍，比 HTTP 模式快 1.8 倍，比 mlx-lm 節省 3.5 倍記憶體
- **完整 Agent 功能**: 支援 sessions、tools、skills、MCP servers、parallel agents

## 系統需求

### 最低要求

- **作業系統**: macOS 26 或更新版本
- **處理器**: Apple Silicon（M1、M2、M3、M4、M5）
- **記憶體**: 32 GB 或更多（模型大小自動偵測）
- **磁碟空間**: 依模型而定（16 GB 至 190 GB）

### 開發環境（從源碼建構）

- 完整 Xcode，包含 Metal Toolchain
- Apple clang 21 或更新版本
- 支援 C23 標準
- Make 工具

## 安裝步驟

### 方法一：快速安裝（推薦）

```bash
# 安裝 command-line 版本（~/.local/bin）
curl -fsSL https://saetta.dev/install.sh | sh

# 驗證安裝
saetta --version

# 更新
saetta update
```

### 方法二：安裝 Mac App

```bash
# 一鍵安裝 command-line 和 Saetta.app
curl -fsSL https://saetta.dev/install.sh | sh -s -- --app

# 或使用 DMG 安裝
curl -L -o Saetta.dmg https://saetta.dev/download/mac
open Saetta.dmg
```

## 模型下載與配置

### 自動選擇（根據記憶體）

Saetta 會自動根據 Mac 記憶體選擇最佳模型：

| Mac 記憶體 | 選擇模型 | 記憶體使用 | 支援特性 |
|-----------|---------|-----------|---------|
| 48 GB+ | qwen4-35b | 32 GB | 1M tokens context, MTP draft head |
| 36-47 GB | 27b-turbo | 20 GB | MTP draft head |
| 32-35 GB | 27b-4bit | 16 GB | 標準推理 |

### 手動下載模型

```bash
# Qwen4-35B-A3B（48 GB+，預設）
saetta download qwen4-35b

# Qwen3.8-Flash-Next（96 GB+ 或 128 GB+）
saetta download coder      # Coder 版本（96 GB）
saetta download full       # 完整版（128 GB）

# Qwen3.8-27B（32 GB+）
saetta download 27b-4bit   # 32 GB Mac
saetta download 27b-8bit   # 48 GB Mac

# Ternary Bonsai 2.5（32 GB+）
saetta download bonsai-27b

# Inkling 2 Mini（32 GB+）
saetta download inkling
saetta download inkling-dspark   # 可選 DSpark drafter

# Ornith-1.5（32 GB+ 或 96 GB+）
saetta download ornith-35b
saetta download ornith-122b

# DeepSeek-V4.1-Flash（96 GB+）
saetta download deepseek-v41-coder

# 自定義 GGUF 導入
saetta import my-finetune.gguf ~/Models/my-finetune
```

## 使用與驗證

### 啟動 Agent

```bash
# 使用預設模型啟動編碼 Agent
cd ~/src/my-project
saetta start code

# 指定模型包啟動
saetta start code --pack coder

# 啟動 Claude Code 模式
saetta start claude

# 啟動 pi 模式
saetta start pi

# 從上次會話繼續
saetta code -c
```

### 驗證安裝成功

#### 1. 版本檢查

```bash
saetta --version
# 應顯示當前版本號
```

#### 2. 模型可用性測試

```bash
# 列出已下載模型
saetta --models

# 測試模型推理
saetta code -p "請介紹自己"
# 應返回模型回應
```

#### 3. 功能測試

**編碼任務測試：**

```bash
# 在測試目錄中啟動
cd ~/src/test-project
saetta start code -c "寫一個 Python 蛇遊戲"

# 驗證輸出
# Agent 應：
# 1. 生成 Python 程式碼
# 2. 顯示 diff
# 3. 執行測試（如適用）
```

**會話恢復測試：**

```bash
# 啟動會話
saetta start code -c "測試功能"

# 中斷後重新啟動
# 驗證會話狀態保留
```

**MCP 伺服器測試：**

```bash
# 啟動 MCP 伺服器
saetta serve coder
# 應在 http://127.0.0.1:8080/v1 可訪問

# 驗證 CLI 模式
saetta code --mode json
# 應輸出 JSON 格式
```

## 從源碼建構

### 環境設置

```bash
# 確認 Xcode 和 clang 版本
clang --version    # 應為 Apple clang 21+
make --version     # 應支援 C23
```

### 建構步驟

```bash
cd saetta

# 從源碼建構
make

# 執行測試
make test

# 安裝到系統
make install
```

### 源碼結構

```
src/
├── code*.c              # Saetta Code 核心功能
├── model.c              # Flash-Next, Qwen4-35B-A3B
├── dense.c              # 27B, Ornith-1.5, Ternary Bonsai
├── inkling.c            # Inkling 2 Mini
├── dsv41.c              # DeepSeek-V4.1-Flash
├── kernels/             # Metal GPU 核心
└── server.c             # HTTP 伺服器
```

## 性能驗證

### 基準測試（M5 Max, 128 GB）

| 任務 | Saetta | pi (mlx-lm) | 提升 |
|-----|--------|------------|------|
| 30 個編碼任務 | 450.9s | 741.7s | 1.64 倍 |
| 單一編輯 | 86.4s | 68.5s | -26% |
| Qwen 提示詞讀取 (78K) | 4,371 tok/s | - | - |

### 記憶體效能

| 引擎 | 相對 Saetta | 記憶體使用 |
|------|-------------|-----------|
| mlx-lm | +350% | 高 |
| llama.cpp | +200% | 高 |
| Strata | +100% | 中 |
| Saetta | 基準 | 低 |

### 時延測試（TTFT）

| 提示詞大小 | Saetta | Strata | 提升 |
|-----------|--------|--------|------|
| 4K | 1.52s | 1.92s | 21% |
| 16K | 6.88s | 8.86s | 22% |
| 64K | 31.7s | 39.7s | 20% |
| Agent 回合 | 6.83s | 8.99s | 24% |

## 支援的模型列表

### Qwen4-35B-A3B
- **記憶體**: 48 GB+
- **上下文**: 1M tokens
- **特色**: MTP draft head, 256 experts
- **包**: `qwen4-35b`

### Qwen3.8-Flash-Next
- **Coder 包**: 96 GB（76 GB 模型 + 256 experts）
- **Full 包**: 128 GB（105 GB 模型 + 512 experts）
- **SWE-bench Verified**: 82.8（full）, 79.2（coder）

### Qwen3.8-27B
- **記憶體**: 32 GB（4-bit）, 48 GB（8-bit）
- **包**: `27b-4bit`, `27b-8bit`, 多個 fine-tunes
- **LoRA 支援**: 內建於 Agent 進程

### Ternary Bonsai 2.5
- **記憶體**: 32 GB（8.6 GB）
- **特色**: Ternary weights, 2-bit 壓縮
- **包**: `bonsai-27b`

### Inkling 2 Mini
- **記憶體**: 32 GB（17 GB）
- **上下文**: 1M tokens
- **包**: `inkling`, `inkling-dspark`（可選）

### Ornith-1.5
- **35B 包**: 32 GB（20 GB）
- **122B 包**: 96 GB（70 GB）
- **特色**: 256 experts, 8 active per token

### DeepSeek-V4.1-Flash
- **記憶體**: 96 GB+
- **磁碟**: 190 GB（72 GB 權重 + 111 GB Engram table）
- **包**: `deepseek-v41-coder`

## 進階功能

### Parallel Agents（並行 Agent）

```bash
# 啟動多個並行 Agent（共用同一模型）
saetta code --subagents  # 最多 3 個子 Agent
```

### LoRA Adapters

```bash
# 下載並載入 LoRA 模組
saetta download 27b-8bit
saetta download 27b-pi

# 啟動時載入 LoRA
saetta start code --pack 27b-8bit --lora-modules qwen3.8-pi=27b-pi
```

### 互動模式

```bash
# 目標導向模式
saetta code -c "make test pass"

# 計劃模式
saetta code --mode json
saetta /plan add --json flag  # 只讀探索
# 批准後執行
```

### HTTP API

```bash
# 啟動伺服器
saetta serve coder

# OpenAI 相容端點
http://127.0.0.1:8080/v1

# Anthropic 相容端點
http://127.0.0.1:8080
```

## 故障排除

### 常見問題

**問題 1: 記憶體不足錯誤**

```bash
# 解決方案：切換到更小模型
saetta download 27b-4bit
saetta start code --pack 27b-4bit
```

**問題 2: 模型下載中斷**

```bash
# 重新下載（自動續傳）
saetta download qwen4-35b
```

**問題 3: 會話恢復失敗**

```bash
# 清除舊會話
rm -rf ~/.local/state/saetta/sessions/*
saetta start code -c "重新開始"
```

### 日誌查看

```bash
# 查看日誌
cat ~/.local/state/saetta/log/*.log

# 監控效能
saetta monitor
```

## 安全注意事項

### macOS Seatbelt（即將支援）

```bash
# 限制命令僅在專案目錄執行
# （功能開發中）
```

### 模型權重驗證

```bash
# 每層權重經 numpy 參考驗證
# 確保模型完整性
```

## 參考資源

- **官方網站**: https://saetta.dev
- **GitHub**: https://github.com/antonellof/saetta
- **文檔**: https://saetta.dev/docs
- **License**: MIT

## 更新日誌

### 0.41.10+
- Qwen4-35B-A3B 支援 1M tokens context
- GPU 批次處理優化（多請求同時編碼）
- M5 加速器支援

### 0.41.x 系列
- Inkling 2 Mini 支援
- Parallel agents 功能
- 效能提升（比前代快 1.6 倍）

**報告撰寫者**: AI Assistant  
**審閱日期**: 2026-12-13
