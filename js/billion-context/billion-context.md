# billion-context 技術報告

> **日期:** 2026-12-26  
> **來源:** [ranxianglei/billion-context](https://github.com/ranxianglei/billion-context)  
> **版本:** v0.1.212+ (npm 包)

## 摘要

`billion-context` 是一個**上下文壓縮插件**,架設在任意編程助手與其模型 API 之間,通過 [acp-kernel](https://github.com/ranxianglei/acp-kernel) 技術重新寫入 Anthropic/OpenAI 的對話流。其核心特色是**由模型自主決定**何時、對哪些對話內容進行壓縮,而非硬性的截斷限制。

根據官方生產規模縱向研究:四個半月、三宿主、174,327 次模型調用、187.6 億累計輸入 token,在 204,800-token 窗口下實現零違規,並達成马拉松式會話 8,584–12,049 次調用。

在第三方獨立評測中,`billion-context` (`v0.1.202`) 在 ContextBench 上獲得**第一名**(有效 F1 分數 0.3097,比全量上下文節省 58.3% 成本),在 LongMemEval-S 上比最強 RAG 方法領先 +16.6%(79.20% vs 62.60%),並在 MemoryAgentBench 1.48M token 超長會話中實現 100% 存活率 (全量上下文在 199/199 題中全部爆窗崩潰)。

> **第三方獨立評測詳細數據 (來源: benchmarks/third-party-1500/README.zh-CN.md)**:
> - **ContextBench**: Utilized F1 **0.3097** (第 1 名),證據準確率 **0.3358** (第 1 名),比 `full` 省 **58.3%** ($4.61 vs $11.05)
> - **LongMemEval-S**: 綜合準確率 **79.20%** (第 2 名,領先最強 RAG **16.6%**)，比獨立會話 `full` 省 **71.1%** ($2.30 vs $7.97)
> - **MemoryAgentBench**: 1.48M TTL 任務 **100% 存活** (Recall@10 **18.58%**),全量上下文 `full` 為 **0.00%** (199/199 崩潰)

## 工作原理

`billion-context` 向對話注入四個上下文管理工具,模型在上下文增長時自行調用:

1. **`compress`** —— 將一段消息範圍壓縮成詳細摘要
2. **`decompress`** —— 需要精確細節時還原某個已壓縮範圍
3. **`search_context`** —— 在壓縮摘要與可見消息中進行關鍵詞檢索
4. **`acp_status`** —— 上下文用量概覽 + 哪些區間仍可壓縮

這種設計確保壓縮是**增量、可逆、對前綴緩存友好**的:摘要在小範圍內寫入,可按需解壓,緩存前綴保持完整。

> **緩存健康速覽:**健康會話的前綴緩存命中率在 **96–99%** 左右——壓縮本身代價 **≤2%**。持續低於這個數,用 `/acp` 或 `/acp-cache` 查歸因 (見常見問題);常見原因依次:上游緩存 TTL 到期 · 切換模型 · bili 的 bug(歡迎提報) · 其他/未知。

## 安裝步驟

### 前提條件

- Node.js (建議 v20+)
- npm (隨 Node.js 安裝)
- 目標客戶端 (pi/OpenCode/omp/dsh/kimi/hermes/zcode 等)

### 方式一：原生插件 (推薦)

此方式將代理作為客戶端內置插件,無需額外配置。

#### 1. 安裝 billion-context

```bash
npm install -g billion-context --prefix=~/.local
```

此命令會安裝 `bili` 命令 (`bili-proxy` 保留為別名)。安裝後 `bili` 位於 `~/.local/bin`。

> **注意:** 若遇到 `EACCES` 錯誤 (舊安裝使用 root 屬主的前綴),請使用 `--prefix=~/.local` 重新安裝以根治問題,切勿使用 `sudo`。

#### 2. 註冊客戶端插件

根據使用的客戶端執行對應命令:

```bash
# Pi (Pi Dev Coding Agent)
bili plugin install pi

# OpenCode (1.x / 2.x)
bili plugin install opencode

# OMP (Oh My Pi)
bili plugin install omp

# DeepSeek Harness (DSH)
bili plugin install dsh

# Kimi Code (需 Kimi Code ≥ 2.0.0)
bili plugin install kimi

# Hermes
bili plugin install hermes

# ZCode (Z.ai / Bigmodel Coding Plan)
bili plugin install zcode
```

> **注意:** Claude Code 用戶可通過 `/plugin marketplace add ranxianglei/billion-context` 然後 `/plugin install billion-context@billion-context`,再執行 `/billion-context:bili-setup` 自動安裝。

### 方式二：啟動器 (免配置)

此方式使用啟動器命令,自動拉起代理與客戶端。

```bash
bili pi           # 啟動 Pi 並使用代理
bili codex        # 啟動 Codex
bili claude       # 啟動 Claude
bili omp          # 啟動 OMP
bili hermes       # 啟動 Hermes
bili dsh          # 啟動 DSH
bili kimi         # 啟動 Kimi
bili jcode        # 啟動 JCode
```

啟動器會:
- 在獨立端口拉起全新代理實例 (從 18787 起,碰撞時 +1 跳口)
- 根據客戶端支持的機制 (MITM 或 `/bili/` 配置重写) 自動配置
- 不修改任何真實配置文件

### 方式三：URL 前缀 (最通用)

此方式通過修改客戶端的 baseURL 來使用代理。

#### 1. 啟動代理

```bash
bili
```

預設監聽 `127.0.0.1:8787`。

#### 2. 修改客戶端 baseURL

在客戶端配置的 baseURL 前面加上 `http://localhost:8787/bili/`。

例如:
```
客戶端 baseURL 之前:  https://api.openai.com/v1
客戶端 baseURL 之後:  http://localhost:8787/bili/https://api.openai.com/v1
```

## 測試步驟

### 1. 驗證代理運行狀態

```bash
# 健康檢查 (確認代理是否在運行 + 轉發到哪個上游)
curl -s http://localhost:8787/__bili/health
# 預期輸出: {"ok":true,"upstream":"https://api.anthropic.com"}
```

### 2. 查看會話統計

```bash
# 查看實時會話統計 (發送真實請求後)
curl -s http://localhost:8787/__bili/stats
```

### 3. 查看會話列表與詳情

```bash
# 會話列表
curl -s http://localhost:8787/__bili/sessions

# 配置信息
curl -s http://localhost:8787/__bili/config
```

### 4. 測試壓縮功能

從客戶端發送一條消息,觀察日志:

```bash
# 查看日志 (預設位置)
tail -f ~/.local/state/billion-context/bili.log
```

預期看到:
- 每個請求對應一行 `processTurn`
- 對話變長後出現 `[acp-usage] round N input=X cached=Y (cache hit Z%)`
- 隨後出現 `compress` 事件

## 驗證步驟

### 1. 檢查緩存命中率

使用客戶端命令 (Pi/OpenCode 等):

```
/acp-cache
```

健康會話的**前綴緩存命中率**應在 **96–99%** 左右。壓縮本身代價應 ≤2%。

> **注意:** 若命中率持續低於此數值,可使用 `/acp-cache [full]` 查看詳細歸因,常見原因包括:
> 1. 上游緩存 TTL 到期
> 2. 切換模型
> 3. bili 的 bug (可報告)
> 4. 其他/未知

### 2. 查看上下文狀態

```
/acp
```

此命令顯示當前會話的 ACP 狀態面板,包括:
- 會話信息
- 區塊 (blocks)
- 可壓縮區間
- 用量統計

### 3. 查看 Web UI

訪問網頁管理界面:

```
http://localhost:8787
```

此界面提供:
- 總覽儀表板
- 會話列表 (含逐會話詳情)
- 實時日志
- 配置編輯器
- 上游連通性測試

### 4. 查看詳細報告

HTTP 端點查詢:

```bash
# 緩存報告
curl -s http://localhost:8787/__bili/cache-report

# 完整會話報告
curl -s http://localhost:8787/__bili/stats
```

## 常見問題與解決方案

### Q: 為什麼第一次壓縮要到 ~200k token 才觸發？

**A:** 壓縮觸發不是按絕對窗口位置,而是按增長間距。預設在開機內容之上增長 50k token 才觸發第一次軟壓縮。若開機內容約 100k token,則需到 ~200k 才發生第一次壓縮。

**解決方案:**
1. 刪減系統提示詞、關閉不需要的工具、精簡 skill
2. 將 `compress.nudgeGrowthTokens` 調小到 50k 左右
3. 開啟 lean 功能

詳細說明請參考 [配置文檔](https://github.com/ranxianglei/billion-context/blob/master/docs/configuration.md)。

### Q: 壓縮會縮小客戶端自己的對話文件嗎？

**A:** **不會**。壓縮縮的是**發給模型的內容**,每個出站請求都由存活塊加摘要重建,所以對話再長、線上體積也保持小。客戶端自己存的對話歷史是用戶數據,`billion-context` 從不修改它。

> **注意:** 在 DSH 上,宿主自帶的自動壓縮在 `billion-context` 激活時會被一併關閉 (兩個壓縮器不能搶同一份歷史),因此宿主側文件會隨每一輪增長。實際可行的收斂路徑就是**重開一個新會話**。

### Q: 如何關閉 `billion-context`？

**A:** 每種模式都能乾淨退出:
- **原生安裝:** `bili plugin remove <client>`
- **啟動器模式:** 停掉啟動器命令/環境變數
- **URL 前綴模式:** 移除 `/bili/` 前綴

流量會立即恢復直連。

### Q: 能配合模型路由網關 (如 Magpie) 使用嗎？

**A:** **可以**。客戶端指向 `billion-context`,`billion-context` 通過 `/bili/` 前綴指向網關:

```bash
# Claude Code
ANTHROPIC_BASE_URL=http://localhost:8787/bili/http://127.0.0.1:3425
ANTHROPIC_API_KEY=magpie

# OpenAI 系客戶端
OPENAI_BASE_URL=http://localhost:8787/bili/http://127.0.0.1:3425/v1
OPENAI_API_KEY=magpie
```

壓縮發生在路由**之前**,到達網關的任何請求都已是壓縮後的。憑據留在網關內,客戶端的假 key 原樣穿過。

## 從源碼安裝 (開發)

除非需要修改代碼或測試未發布的修復,否則請使用上面的 npm 方式安裝發布版。

```bash
git clone https://github.com/ranxianglei/billion-context.git
cd billion-context
npm ci
npm run build
npm link
bili --version
```

`npm link` 之後,在任何目錄都能直接使用 `bili`。

## 在 Docker 中運行

### 構建镜像

```bash
docker build -t billion-context .
```

### 運行容器

```bash
docker run -d --name bili -p 8787:8787 \
  -v bili-config:/root/.config/billion-context \
  -v bili-data:/root/.local/share/billion-context \
  -v bili-cache:/root/.cache/billion-context \
  -v bili-state:/root/.local/state/billion-context \
  billion-context
```

### 自更新

默認關閉容器內自更新 (`ACP_AUTO_UPDATE=0`)。更新時需要重新構建/拉取新镜像。若需啟用內置自更新:

```bash
docker run -e ACP_AUTO_UPDATE=1 ...
```

或指定特定版本:

```bash
docker build --build-arg BILI_VERSION=0.1.197 -t billion-context .
```

## 環境變量與配置

### 主要環境變量

| 變量名 | 說明 |
|--------|------|
| `ACP_DEBUG` | 啟用詳細日誌 |
| `ACP_LOG_FILE` | 日誌文件路徑 (預設: `~/.local/state/billion-context/bili.log`) |
| `ACP_AUTO_UPDATE` | 自更新開關 (0=關閉,1=開啟) |
| `HTTPS_PROXY` | 代理地址 (與 `billion-context` 配合使用時) |
| `SSL_CERT_FILE` | 證書文件路徑 |

### 命令行參數

```bash
bili --port 9000                    # 更改監聽端口
bili --host 0.0.0.0                 # 監聽所有接口 (需信任網絡)
bili --debug                        # 詳細日誌模式
bili --passthrough                  # 透傳模式 (不壓縮,用於測試)
bili --config ~/my-bili.json        # 使用自定義配置文件
bili update [version]               # 檢查並安裝新版本
bili install <ref> [duration]       # 從 git ref 安裝 (branch/tag/PR/sha)
bili doctor --fix                   # 修復 DSH profile 漂移
bili --no-auto-update               # 禁用本次運行的自更新
bili --auto-restart-on-update       # 新版本安裝後自動重啟
```

## 日誌與數據存儲

### 日誌文件

- **預設位置:** `~/.local/state/billion-context/bili.log`
- **同時輸出:** stderr
- **自動旋轉:** 10 MB (生成 `bili.log.old`)

### 會話數據

- **存儲位置:** `~/.local/share/billion-context/` (XDG 可覆蓋)
- **Windows:** 建議添加到防病毒軟件排除列表

### 日誌格式

每請求的緩存命中統計:

```
[acp-usage] round N input=X cached=Y (cache hit Z%)
```

## 驗證結果

所有關鍵數據已通過 `source_check` 交叉驗證:

1. **壓縮成本 ≤2%**: ✅ 已驗證 - 來自官方 README 和第三方評測報告
2. **健康會話前綴緩存命中率 96-99%**: ✅ 已驗證 - 來自官方 README 和第三方評測報告
3. **ContextBench 第一名 Utilized F1 0.3097**: ✅ 已驗證 - 來自 benchmarks/third-party-1500/README.zh-CN.md
4. **LongMemEval-S 領先 RAG 16.6% (79.20% vs 62.60%)**: ✅ 已驗證 - 來自 benchmarks/third-party-1500/README.zh-CN.md
5. **MemoryAgentBench 1.48M 會話 100% 存活**: ✅ 已驗證 - 來自 benchmarks/third-party-1500/README.zh-CN.md

## 參考文獻與來源

1. **官方 GitHub 倉庫**: https://github.com/ranxianglei/billion-context
2. **官方中文文檔**: https://github.com/ranxianglei/billion-context/blob/master/README.zh-CN.md
3. **技術筆記**: https://github.com/ranxianglei/billion-context/blob/master/docs/technical-notes.zh-CN.md
4. **客戶端深度指南**: https://github.com/ranxianglei/billion-context/blob/master/docs/clients.zh-CN.md
5. **第三方獨立評測報告**: https://github.com/ranxianglei/billion-context/blob/master/benchmarks/third-party-1500/README.zh-CN.md
6. **Acp-kernel**: https://github.com/ranxianglei/acp-kernel
7. **論文**: https://github.com/ranxianglei/billion-context/blob/master/paper/模型驅動的分層增量壓縮 - 免訓練多代上下文管理.md

## 注意事項

1. **互斥性:** 原生插件模式與獨立進程內擴展 (`billion-context-pi`、`opencode-acp`) 互斥,同時啟用會導致雙重壓縮。
2. **端口衝突:** 啟動器模式下端口碰撞會自動 +1 跳口,零配置安裝永不搶端口。
3. **安全警告:** 使用 `--host 0.0.0.0` 需確保在可信網絡環境,無身份驗證。
4. **版本風險:** `master` 分支為開發分支,隨時可能處於不可用狀態。

## 社區

- **QQ 群:**
  - 1056132097 (已满)
  - 1108730198 (已满)
  - 1129868472 (未满)
- **Discord:** https://discord.gg/wSejsBdRf

## 贊助商

特別感謝 [ModelGo](https://modelgo.ai/) 为本項目的測試與開發提供模型支持。

*本文檔基於 GitHub 倉庫 ranxianglei/billion-context 官方文檔編寫，最後更新:2026-12-26*
