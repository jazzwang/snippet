# fastsh 技術報告

**版本:** 1.4.0  
**生成日期:** 2026-12-09  
**專案:** https://github.com/QwinkleTee/fastsh

## 摘要

`fastsh` 是一款專為 Windows 10/11 設計的高效命令執行器、網頁內容精簡工具和 MCP（Model Context Protocol）伺服器。它解決了 AI 編碼代理在 Windows 平台上執行緩慢的核心問題——每條命令都需要啟動新的 PowerShell/Git Bash 進程，且背景進程的輸出管道容易造成長時掛載。

**核心優勢:**
- **速度提升:** 微命令執行快達 3,730 倍，整體工作負載快達 176 倍
- **AI 成本降低:** Claude Code API 花費降低 48%，減少重複的 prompt replay
- **零外部依賴:** 59 個內建工具（`rg`、`fd`、`awk`、`jq`、`sed`、`diff` 等）無需外部進程
- **64 MB RAM 快取:** 工作區快取 + 網頁快取（1 小時 TTL）
- **支援 15 種 AI 客戶端:** Antigravity、Claude Code/Desktop、Cursor、Devin、Windsurf 等

## 1. 安裝步驟

### 1.1 下載預編譯執行檔

前往 [GitHub Releases](https://github.com/QwinkleTee/fastsh/releases) 下載 `fastsh-windows-x86_64.exe`。

### 1.2 驗證完整性

```powershell
# 下載 SHA256SUMS.txt 並驗證
Get-FileHash .\fastsh-windows-x86_64.exe -Algorithm SHA256
```

### 1.3 預覽安裝（可逆）

```powershell
# 預覽檢測到的代理、配置路徑和開始功能表捷徑（不寫入磁碟）
.\fastsh-windows-x86_64.exe install --dry-run
```

### 1.4 正式安裝

```powershell
# 完整安裝：安裝 binary、MCP 配置、使用規則、PreToolUse 執行鉤子、開始功能表捷徑
.\fastsh-windows-x86_64.exe install --with-rules
```

**安裝選項:**
- `--with-rules`: 啟用使用規則和 PreToolUse 執行鉤子（預設）
- `--no-hooks`: 安裝規則但不用執行鉤子
- `--only <agent-id,...>`: 僅為指定代理安裝（如 `--only claude-code,devin`）
- `--root <path>`: 將內建工具限制在特定目錄

### 1.5 手動配置（不建議）

如需手動配置，參考下表：

| 客戶端 | 配置路徑 | 示例配置 |
|--------|----------|----------|
| Antigravity | `%USERPROFILE%\.gemini\config\mcp_config.json` | `{"mcpServers":{"fastsh":{"command":"<FASTSH_EXE>","args":["mcp"]}}}` |
| Claude Code | `%USERPROFILE%\.claude.json` | `{"mcpServers":{"fastsh":{"command":"<FASTSH_EXE>","args":["mcp"]}}}` |
| Cursor | `.cursor/mcp.json` 或 `%USERPROFILE%\.cursor\mcp.json` | `{"mcpServers":{"fastsh":{"command":"<FASTSH_EXE>","args":["mcp"]}}}` |
| Claude Desktop | `%APPDATA%\Claude\claude_desktop_config.json` | `{"mcpServers":{"fastsh":{"command":"<FASTSH_EXE>","args":["mcp"]}}}` |
| Codex CLI | `%USERPROFILE%\.codex\config.toml` | `[mcp_servers.fastsh]\ncommand = '<FASTSH_EXE>'\nargs = ['mcp']` |
| ZCode | `%USERPROFILE%\.zcode\cli\config.json` | `{"mcp":{"servers":{"fastsh":{"type":"stdio","command":"<FASTSH_EXE>","args":["mcp"],"enabled":true}}}}` |

### 1.6 安裝完成驗證

```powershell
# 重新載入代理後執行驗證
fastsh doctor
```

## 2. 測試步驟

### 2.1 基本功能測試

```powershell
# 1. 版本檢查
fastsh --version

# 2. 系統診斷（與 PowerShell 5.1 比較）
fastsh doctor

# 3. 微命令測試
fastsh run "echo test"
fastsh run "pwd"
fastsh run "hostname"
fastsh run "whoami"
fastsh run "date"

# 4. 檔案搜尋測試
fastsh run "fd -t f . src"
fastsh run "rg --counts -F -e 'fn ' -e 'struct ' src"

# 5. 批次執行測試
fastsh batch "echo 1" "echo 2" "echo 3"
```

### 2.2 內建工具測試

```powershell
# 文字處理工具
fastsh run "awk '{print $1}' sample.txt"
fastsh run "sed 's/old/new/g' input.txt"
fastsh run "jq '.name' data.json"
fastsh run "iconv -f cp932 -t utf-8 input.cp932"

# 程式碼分析工具
fastsh run "outline --match 'fn run_' src"
fastsh run "slice file:1-100 README.md"

# 網頁抓取測試
fastsh run "fetch https://example.com"
fastsh run "fetch https://doc.rust-lang.org/std/string/struct.String.html --lines 1-35"
```

### 2.3 批次執行測試（run_batch）

```powershell
# 並行執行多個命令
fastsh batch "rg --counts -F -e 'fn ' -e 'struct ' src" "fd -t f . src | wc -l"

# 使用 DAG 依賴關係
fastsh batch "jobs: [{id: 'a', cmd: 'echo first'}, {id: 'b', cmd: 'echo second', after: ['a']}]"

# 使用變數參考
fastsh batch "cmds: [{cmd: 'echo \$OUT_a'}, {cmd: 'echo \$FILE_b'}]"
```

### 2.4 網頁精簡測試

```powershell
# 第一次抓取建立結構化地圖
fastsh run "fetch https://doc.rust-lang.org/std/string/struct.String.html"

# 使用地圖查詢特定內容
fastsh run "fetch https://doc.rust-lang.org/std/string/struct.String.html --query 'Clone'"
fastsh run "fetch https://doc.rust-lang.org/std/string/struct.String.html --section 'Clone'"
fastsh run "fetch https://doc.rust-lang.org/std/string/struct.String.html --find 'Drop'"
fastsh run "fetch https://doc.rust-lang.org/std/string/struct.String.html --lines 100-200"

# 強制重新抓取（繞過快取）
fastsh run "fetch https://example.com --fresh"
```

### 2.5 背景會話測試

```powershell
# 啟動背景伺服器
fastsh session action="start" cmd="python server.py" wait_for="port:8000"

# 讀取會話狀態
fastsh session action="read" id="server"

# 寫入會話
fastsh session action="write" id="server" input="POST /api/data"

# 終止會話
fastsh session action="kill" id="server"
```

## 3. 驗證步驟

### 3.1 性能驗證

#### 3.1.1 微命令速度測試

```powershell
# 50 個混合微命令（echo, pwd, basename, dirname, test, true, hostname, whoami, date, $(( )) x5）
# fastsh: 1.70 ms (0.034 ms/cmd)
# PowerShell 5.1: 6,340 ms (126.7 ms/cmd)
# 加速比: ~3,730 倍
fastsh doctor
```

#### 3.1.2 實際工作負載測試

```powershell
# 6 個真實工作負載測試
# fastsh: 228 ms (排除 25 秒管道掛載後為 28 ms，加速 100 倍)
# PowerShell: 40,120 ms
# 整體加速: 176 倍
fastsh batch "rg --counts -F -e 'fn ' -e 'struct ' src" "fd -t f . src | wc -l"
```

#### 3.1.3 並行執行測試

```powershell
# 6 個並行 rg 命令（7,134 個檔案）
# fastsh v1.4.0: 107.4 ms → 7.5 ms (warm cache)
# 加速比: ~14 倍
fastsh batch "rg --counts src/*" "rg --counts src/*" "rg --counts src/*"
```

### 3.2 AI 代理效能驗證

#### 3.2.1 Antigravity IDE 測試

```powershell
# 相同 22 項檢查工作負載
# Stock Windows: 61.5 秒 (工具執行 38.0 秒)
# fastsh: 20.9 秒 (工具執行 1.0 秒)
# 加速比: 2.94 倍
# API 成本減少：工具調用從 12 次降至 1 批次
```

#### 3.2.2 Claude Code CLI 測試

```powershell
# 相同 22 項檢查工作負載
# Stock Windows: 39.1 秒 (工具執行 25.2 秒，API 成本 $0.43)
# fastsh: 21.3 秒 (工具執行 0.75 秒，API 成本 $0.22)
# 加速比: 1.83 倍
# API 成本降低: 48.3%
```

#### 3.2.3 Claude Desktop 測試

```powershell
# 相同 22 項檢查工作負載
# Stock Windows: 31.6 秒 (工具執行 12.6 秒)
# fastsh: 18.9 秒 (工具執行 0.72 秒)
# 加速比: 1.67 倍
# 輪數減少：從 6 輪降至 2 輪
```

### 3.3 網頁精簡測試

```powershell
# Rust std::String 文件精簡
# 原始大小: 146.8 KB
# 精簡輸出: 2,472 B
# 壓縮比: 59.4 倍
# 查詢時間: 12.4 ms
fastsh run "fetch https://doc.rust-lang.org/std/string/struct.String.html"

# arXiv 論文精簡
# 原始大小: 132.5 KB
# 精簡輸出: 8,375 B
# 壓縮比: 15.8 倍
# 回憶準確率: 4/4 隱藏事實 vs 0/4 盲目頭尾搜尋
fastsh run "fetch https://arxiv.org/abs/2405.07987"
```

### 3.4 管道掛載問題驗證

```powershell
# 測試 orphaned background-child pipe stall 修復
# Stock PowerShell: 25 秒 - 60 秒 管道 EOF 掛載
# fastsh: 75-99 ms (240.6 ms 在 8 任務冷批次中)
# 加速比: 250-800 倍
fastsh run "python -c \"import time; time.sleep(25)\" &"
```

### 3.5 記憶體快取驗證

```powershell
# 查看快取狀態
fastsh stats

# 確認快取啟用
# 預設啟用 64 MB RAM workspace cache
# 網頁快取 TTL: 1 小時
# 使用 FASTSH_NO_CACHE=1 可禁用快取
```

## 4. 安全邊界與最佳實踐

### 4.1 安全限制

#### --root / FASTSH_ROOT 工作區圍籬

- **作用範圍:** 限制 `fastsh` 內建工具的檔案讀取、寫入、刪除、重定向、glob、遞歸 `cp`/`rm`、`fetch -o` 和 `cwd`
- **重要說明:** **不是**OS 進程或網路沙箱——外部二進制（`git`、`cargo`、`node`、`python`、`powershell` 等）使用您的正常 Windows 用戶權限執行
- **啟用方式:**
  ```powershell
  fastsh install --root C:\my\repo --with-rules
  # 或使用環境變數
  $env:FASTSH_ROOT = "C:\my\repo"
  ```

#### fetch SSRF 防護策略

- **直接 fetch (第一跳):** 執行 `LoopbackOnly`，允許 `127.0.0.1`、`localhost`、`[::1]`，但封鎖:
  - 雲端 IMDS (`169.254.169.254`)
  - RFC1918 私網（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）
  - CGNAT (`100.64.0.0/10`)
  - Link-local、多播/保留 IPv4/IPv6 範圍
  - `.local`/`.internal`/`metadata*` 主機名
  - DNS 錯誤（fail-closed）

- **跨來源重新導向和 websearch --fetch:** 執行 `Strict` 模式，封鎖 loopback 及所有私網/IMDS/保留範圍

### 4.2 最佳實踐建議

#### 4.2.1 使用規則建議

將以下內容貼入 Cursor、Windsurf、Codex CLI、Claude Desktop 或 Muse 的規則/指示：

```markdown
# 優先使用 fastsh MCP 進行本地命令、並行批次和網頁文件

- 預設使用 `fastsh` MCP（`run`、`run_batch`、`session`）替代 PowerShell/Bash 執行搜尋、檔案計數、日誌/JSON 檢視、多步驟檢查和網頁文件
- 在 `run_batch` 中批次化獨立命令，包含頂級 `cwd` + `cmds: [...]`（或 `jobs: [{id, cmd, after: ["prev"]}]` 透過 `$OUT_prev` / `$FILE_prev`）。保持預設 `8,800 B` 上限，除非需要更多
- 使用零外部依賴內建工具而非 `python -c`：`rg`（`--counts`、`-E cp932`、`-N -I`）、`fd -H --no-ignore -t f`、`fd ... | xargs wc -l | grep -v ' total$' | sort -rn`、`outline`、`slice file:A-B`、`awk`、`jq`、`sed`、`iconv`、`diff`、`compact`
- 保持負載低於上下文預算：對建構/測試/日誌/diff 傳入 `compact: true`，對大規模讀取設定明確的 `max_output_bytes`（例如 `4000`–`8000`），並使用 `outline --match`、`slice file:a-b` 或 `rg --counts` 縮小讀取範圍
- 以兩步讀取網頁：`fetch <url>` 獲取 `L...` 地圖（1 小時快取），然後 `--query`、`--section`、`--find` 或 `--lines A-B`（< 10 ms；`--fresh` 繞過快取）
- 透過 `session(action="start", cmd="...", wait_for="READY"|"port:3000")` 啟動伺服器/watchers，然後 `read`、`write`、`kill`
- 若 `fastsh` 回報 `shell parse error` 或 `unsupported flag`，立即回退至原生 shell，或使用 `FASTSH_NO_BUILTIN=<tool>` 繞過特定內建工具
```

#### 4.2.2 環境變數配置

| 環境變數 | 用途 | 示例 |
|----------|------|------|
| `FASTSH_ROOT` | 工作區根圍籬（同 `--root`；非 OS 沙箱） | `C:\my\repo` |
| `FASTSH_NO_BUILTIN` | 繞過命名內建工具至外部 `PATH` 二進制（如 `awk,jq` 或 `1`/`*` 禁用所有） | `awk,jq` |
| `FASTSH_MAX_OUTPUT_BYTES` | 覆蓋上限（`run`: 16,384 / `run_batch`: 8,800；`0` 禁用） | `12000` |
| `FASTSH_FALLBACK_ENCODING` | 非 UTF-8 檔案回退編碼（`rg`/`iconv`，如 `cp932`、`utf-16le`） | `cp932` |
| `FASTSH_NO_CACHE` | 禁用 64 MB RAM 工作區快取（`1`/`true`/`yes`） | `1` |
| `FASTSH_QUIET` | 抑制互動式 CLI `fastsh run` 時間註腳（`1`/`true`/`yes`；管道/重定向始終乾淨） | `1` |
| `FASTSH_NO_METRICS` | 禁用本地計量記錄（任何非 `0`/`false`/`no`/`off` 的值） | `1` |
| `FASTSH_DISABLE_HOOK` | 繞過 `fastsh hook`/guard 執行（任何非 `0`/`false`/`no`/`off` 的值；或使用 `# allow-shell`） | `1` |

### 4.3 故障排除

#### 問題：內建工具回報 "shell parse error"

**解決方案:**
```powershell
# 繞過特定內建工具
$env:FASTSH_NO_BUILTIN="awk,jq"

# 或使用原生 shell
fastsh run "python -c 'print(42)'"
```

#### 問題：輸出超出預算限制

**解決方案:**
```powershell
# 設定明確的輸出限制
fastsh run "cat large.log" max_output_bytes=4000

# 或禁用限制
fastsh run "cat large.log" max_output_bytes=0
```

#### 問題：快取未命中導致慢速

**解決方案:**
```powershell
# 檢查快取狀態
fastsh stats

# 清除快取
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\fastsh\cache\web"

# 或禁用快取測試
$env:FASTSH_NO_CACHE=1
fastsh run "fetch https://example.com"
```

## 5. 除錯與監控

### 5.1 系統診斷

```powershell
# 執行完整系統診斷
fastsh doctor

# 檢視計量數據
fastsh stats

# 開啟行為儀表板（本地 127.0.0.1）
fastsh ui
```

### 5.2 計量數據

`fastsh` 在 `%LOCALAPPDATA%\fastsh\metrics.jsonl` 記錄：
- 命令計數（僅包含已知動詞）
-  sanitized 葉節點名稱
- 命令動詞（非完整命令）

**禁用計量:**
```powershell
$env:FASTSH_NO_METRICS=1
fastsh run "..."
```

### 5.3 清理臨時檔案

```powershell
# 清除網頁快取（1 小時 TTL）
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\fastsh\cache\web"

# 清除 UI 配置
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\fastsh\ui-profile"

# 清除計量記錄
Remove-Item -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\fastsh\metrics.jsonl"

# 清除 spill 檔案
Remove-Item -Force -ErrorAction SilentlyContinue "$env:TEMP\fastsh-out-*.txt"
```

## 6. 卸载步驟

### 6.1 完整卸载

```powershell
# 使用 fastsh 卸载命令
fastsh uninstall

# 手動清理剩餘檔案（如需）
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\fastsh"
```

### 6.2 驗證卸载

```powershell
# 確認 fastsh 已移除
fastsh --version  # 應回報 "fastsh: command not found"

# 確認配置已清除
Test-Path "$env:LOCALAPPDATA\fastsh"  # 應返回 False
```

## 7. 技術架構

### 7.1 核心組件

| 檔案路徑 | 責任範圍 |
|----------|----------|
| `build.rs` + `assets/fastsh.ico` | Win32 `.res` icon 零依賴嵌入 |
| `src/main.rs` | Clap CLI + `rmcp` stdio MCP 伺服器 |
| `src/shell.rs` | `deno_task_shell` POSIX 執行、Windows 路徑、`--root` 圍籬、DAG `run_batch`、核心內建工具 |
| `src/builtins_text.rs`、`src/builtins_code.rs`、`src/diff.rs`、`src/encoding.rs` | `awk`、`xargs`、`jq`、`outline`、`slice`、Myers `diff`、`iconv` 和 `rg -E/--encoding` 轉編碼、`fold`、`compact` 等 |
| `src/runner_win.rs` | 隔離 `CreateProcessW`、Job Objects、150 ms orphan-pipe 關閉、`NTFS`/`ReFS` 檢查 |
| `src/workspace_cache.rs` | 64 MB LRU 快取 + overlapped `ReadDirectoryChangesW` watcher（`FASTSH_NO_CACHE=1` 禁用） |
| `src/session.rs` | 背景 `SessionManager` + `fastsh doctor` |
| `src/web.rs`、`src/digest.rs`、`src/output.rs` | SChannel HTTPS `fetch`、`websearch`、`smart_digest`、SSRF guard、UTF-8 字節限制與 spill |
| `src/atomic_fs.rs` | 共用圍籬原子檔案寫入器（`SafeAtomicFile`/`write_atomic_safe`）與暫存 Windows lock retry |
| `src/agents.rs` | 所有 15 個支援編碼代理的標準 `AgentSpec` 註冊表 |
| `src/install.rs` | `AgentSpec` 驅動的 15 代理安裝器/卸载器（`--only`、MSIX physical-exe 解析、JSON/JSONC、Codex/Grok TOML、Hermes/DSH YAML）、Win32 Start Menu `.lnk`、MCP 閘道 `--with-rules` 和 `PreToolUse` hooks/guards |
| `src/metrics.rs`、`src/ui.rs`、`src/ui.html` | 隱私安全 `metrics.jsonl`（`FASTSH_NO_METRICS=1`，已知動詞 allowlist，運行時歸因）、共用 `SavingsConfig`、結構化 alert 參數、loopback `127.0.0.1` 伺服器 + CSRF/framing guards |

### 7.2 依賴套件

```toml
[dependencies]
aho-corasick = "1.1"          # 高效字串搜尋
clap = { version = "4", features = ["derive"] }  # CLI 解析
deno_task_shell = "0.33"      # POSIX shell 執行
encoding_rs = "0.8"           # 編碼轉換
futures = "0.3"               # 異步運算
glob = "0.3"                  # 字串 glob
grep-matcher = "0.1"          # 搜尋匹配
grep-regex = "0.1"            # Regex 搜尋
grep-searcher = "0.1"         # 搜尋檔案
htmd = "0.7"                  # HTML to Markdown
ignore = "0.4"                # 遞迴檔案搜尋
memchr = "2.8"                # 高效字串搜尋
parking_lot = "0.12"          # 同步原語
reqwest = { ... }              # HTTP 客戶端（native-tls、http2）
rmcp = { ... }                 # Model Context Protocol
schemars = "1"                # Schema 序列化
serde = { version = "1", features = ["derive"] }  # 序列化
serde_json = "1"              # JSON 處理
tokio = { ... }               # 事件驅動 async runtime
which = "8"                   # 二進制查找
windows-sys = { ... }         # Windows API 綁定
```

## 8. 參考資源

- **官方文件:**
  - [README.md](https://github.com/QwinkleTee/fastsh) - 專案概述與快速開始
  - [BENCHMARKS.md](https://github.com/QwinkleTee/fastsh/blob/main/BENCHMARKS.md) - 完整基準測試方法與數據
  - [docs/AGENT_SETUP.md](https://github.com/QwinkleTee/fastsh/blob/main/docs/AGENT_SETUP.md) - 手動 MCP 配置、規則、`--root` 圍籬
  - [SECURITY.md](https://github.com/QwinkleTee/fastsh/blob/main/SECURITY.md) - 威脅模型、`--root` 工作區防護、SSRF 防護
  - [AGENTS.md](https://github.com/QwinkleTee/fastsh/blob/main/AGENTS.md) - 完整內建工具列表

- **安全報告:** https://github.com/QwinkleTee/fastsh/security/advisories

- **來源代碼:** https://github.com/QwinkleTee/fastsh

## 9. 附註

- **版本:** 1.4.0
- **編譯目標:** `x86_64-pc-windows-msvc`
- **靜態編譯:** `+crt-static`
- **測試套件:** `cargo test --locked`
- **Clippy:** `cargo clippy --all-targets -- -D warnings`

**報告生成時間:** 2026-12-09
