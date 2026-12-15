# SkillSpector 技術報告

**Security scanner for AI agent skills** — 偵測 AI Agent Skills 的漏洞、惡意模式與安全风险

**報告日期**: 2026-12-15

## 一、專案概述

SkillSpector 是由 NVIDIA 開發的安全掃描器，用於在安裝 AI Agent Skills（如 Claude Code、Codex CLI、Gemini CLI 等使用的技能）之前，偵測潛在的漏洞和恶意模式。

根據 NVIDIA 分析的研究數據集（31,132 個技能子集）：
- **26.1%** 的技能包含漏洞
- **5.2%** 的技能顯示可能有惡意意圖

SkillSpector 是 [NVIDIA Verified Skills pipeline](https://docs.nvidia.com/skills/) 的一部分，用於在技能發布前進行掃描、評估和數位簽章。

## 二、系統需求

| 項目 | 需求 |
|------|------|
| Python 版本 | 3.12 或 3.13（建議） |
| 作業系統 | Linux, macOS, Windows |
| 安裝工具 | `uv`（建議）或 `pip` |
| 額外需求 | 若使用 LLM 分析，需設定 API 金鑰 |

> **注意**: 若系統使用 Windows Application Control (WDAC) 且封鎖未簽名的原生模組，請改用 WSL 或 Docker 執行。

## 三、安裝步驟

### 方法一：從 PyPI 安裝（正式發行版）

```bash
# 建立並啟動虛擬環境
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# 或 .venv\Scripts\activate  # Windows

# 安裝 SkillSpector
python -m pip install --upgrade skillspector

# 如需包含 MCP Server：
python -m pip install --upgrade 'skillspector[mcp]'

# 驗證安裝
skillspector --version
```

### 方法二：使用 uv 快速安裝（CLI 僅）

```bash
# 安裝最新版
uv tool install --python 3.13 git+https://github.com/NVIDIA/skillspector.git

# 後續更新
uv tool update skillspector
```

### 方法三：包含 MCP Server 的 uv 安裝

```bash
uv tool install --python 3.13 'skillspector[mcp] @ git+https://github.com/NVIDIA/skillspector.git'
```

### 方法四：從原始碼安裝（推薦開發者使用）

```bash
# 複製倉庫
git clone https://github.com/NVIDIA/skillspector.git
cd skillspector

# 建立並啟動虛擬環境（使用 uv 或 pip）
uv venv --python 3.13 .venv && source .venv/bin/activate
# 或：python3.13 -m venv .venv && source .venv/bin/activate

# 生產環境安裝
make install

# 開發環境安裝（包含測試工具）
make install-dev
```

### Python 安裝注意事項

- `pyproject.toml` 宣告支援 `Python >=3.12,<3.16`
- `yara-python 4.5.4` 僅提供 CPython 3.12/3.13 的預編譯輪檔
- 若使用 Python 3.14/3.15，需要手動編譯 YARA（可能需要 C 工具鏈）
- 編譯失敗時，請改用 Python 3.12 或 3.13

**使用 pipx 的替代安裝方式**：

```bash
# 先安裝 Python 3.13 並加入 PATH
pipx install --python python3.13 git+https://github.com/NVIDIA/skillspector.git
```

### Docker 安裝（無需 Python）

```bash
# 建立 Docker image
make docker-build
# 或：docker build -t skillspector .

# 掃描本地目錄
docker run --rm -v "$PWD/my-skill:/scan:ro" skillspector scan /scan --no-llm

# 使用 LLM 分析（需設定 .env）
cat > .env <<'EOF'
SKILLSPECTOR_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
EOF

docker run --rm \
  -v "$PWD/my-skill:/scan:ro" \
  --env-file .env \
  skillspector scan /scan
```

## 四、測試步驟

### 4.1 基本功能測試

#### 掃描本地技能目錄

```bash
# 預設終端機輸出
skillspector scan ./my-skill/

# JSON 格式輸出
skillspector scan ./my-skill/ --format json --output report.json

# Markdown 格式輸出
skillspector scan ./my-skill/ --format markdown --output report.md

# SARIF 格式（適合 CI/CD 整合）
skillspector scan ./my-skill/ --format sarif --output report.sarif
```

#### 掃描單一技能檔案

```bash
skillspector scan ./SKILL.md
```

#### 掃描 Git 倉庫

```bash
skillspector scan https://github.com/user/my-skill
```

#### 掃描 ZIP 檔案

```bash
skillspector scan ./my-skill.zip
```

### 4.2 单元测试

```bash
# 僅執行單元測試（排除 integration 和 provider）
make test-unit

# 執行完整測試套件
make test

# 執行整合測試（可能需要 LLM 提供者）
make test-integration

# 執行測試並生成覆蓋率報告
make test-cov

# 執行 CI 測試（生成 XML 覆蓋率）
make test-ci
```

### 4.3 代碼品質檢查

```bash
# 執行 Lint 檢查
make lint

# 檢查格式（不修改檔案）
make format-check

# 應用自動格式修正
make format
```

## 五、驗證步驟

### 5.1 掃描結果驗證

#### 檢查風險評分（Risk Score）

```bash
skillspector scan ./my-skill/ --format json --output report.json

# 查看結果
cat report.json | jq '.risk_score'
cat report.json | jq '.risk_severity'
cat report.json | jq '.risk_recommendation'
```

**風險等級說明**：
- `LOW` / `SAFE`：風險分數 0-50，可安全安裝
- `MEDIUM` / `CAUTION`：風險分數 51-75，需審慎評估
- `HIGH` / `CRITICAL`：風險分數 76-100，不建議安裝

#### 檢查發現（Findings）

```bash
# 查看所有發現
skillspector scan ./my-skill/ --format json --output report.json
cat report.json | jq '.findings | length'

# 查看特定類別的發現
cat report.json | jq '.findings[] | select(.category == "data_exfiltration")'
```

### 5.2 使用 Baseline 驗證（假陽性抑制）

```bash
# 生成 baseline（接受當前所有發現）
skillspector baseline ./my-skill/ -o .skillspector-baseline.yaml

# 使用 baseline 重新掃描（僅顯示新增發現）
skillspector scan ./my-skill/ --baseline .skillspector-baseline.yaml

# 顯示被抑制的發現
skillspector scan ./my-skill/ --baseline .skillspector-baseline.yaml --show-suppressed
```

### 5.3 批次掃描驗證

```bash
# 掃描整個目錄的技能集合
python -m contrib.batch_scan.batch_scan ./my-skills/ --no-llm

# 使用多工作程
python -m contrib.batch_scan.batch_scan ./my-skills/ --workers 20 -f json -o report.json
```

## 六、LLM 分析設定

### 6.1 環境變數設定

```bash
# OpenAI
export SKILLSPECTOR_PROVIDER=openai
export OPENAI_API_KEY=sk-...

# Anthropic
export SKILLSPECTOR_PROVIDER=anthropic
export ANTHROPIC_API_KEY=sk-ant-...

# Ollama（本地）
export SKILLSPECTOR_PROVIDER=ollama
export OLLAMA_BASE_URL=http://localhost:11434/v1
export SKILLSPECTOR_MODEL=llama3.1:8b

# Azure OpenAI
export SKILLSPECTOR_PROVIDER=azure_openai
export AZURE_OPENAI_API_KEY=...
export AZURE_OPENAI_ENDPOINT=https://example.openai.azure.com/
export AZURE_OPENAI_DEPLOYMENT=my-deployment
```

### 6.2 支援的提供者

| 提供者 | 環境變數 | 預設模型 |
|--------|----------|----------|
| `openai` | `OPENAI_API_KEY` | `gpt-6.1-sol` |
| `anthropic` | `ANTHROPIC_API_KEY` | `claude-opus-5-5` |
| `ollama` | `OLLAMA_BASE_URL` | `llama3.1:8b` |
| `azure_openai` | `AZURE_OPENAI_API_KEY` | `gpt-4o` |
| `gemini` | `GOOGLE_CLOUD_PROJECT` | `gemini-3.8-flash` |
| `bedrock` | `AWS_PROFILE` | `us.anthropic.claude-sonnet-4-6` |
| `nv_build` | `NVIDIA_INFERENCE_KEY` | `z-ai/glm-5.3-flash` |

### 6.3 執行帶 LLM 的掃描

```bash
# 使用 LLM 分析（預設靜態分析）
export SKILLSPECTOR_PROVIDER=anthropic
export ANTHROPIC_API_KEY=sk-ant-...
skillspector scan ./my-skill/

# 靜態分析（不使用 LLM）
skillspector scan ./my-skill/ --no-llm
```

## 七、Pi 擴展安裝

### 7.1 安裝步驟

```bash
# 在 SkillSpector 目錄中
cd /path/to/SkillSpector

# 建立並激活虛擬環境
uv sync --python 3.13
source .venv/bin/activate  # Linux/macOS
# 或 source .venv\Scripts\activate  # Windows

# 安裝到 Pi
pi install /path/to/SkillSpector
```

### 7.2 重新載入 Pi

```text
/reload
```

### 7.3 使用技能掃描器

```text
# 掃描 SKILL.md 檔案（不使用 LLM）
Use skillspector_scan on tests/fixtures/safe_skill/SKILL.md with noLlm=true.

# 掃描並使用 LLM 分析
Use skillspector_scan on ./my-skill with noLlm=false and provider=anthropic.
```

### 7.4 工具參數

| 參數 | 說明 | 預設值 |
|------|------|--------|
| `target` | 掃描目標（路徑、URL、ZIP、Git 倉庫或 SKILL.md） | 必需 |
| `format` | 輸出格式 | `terminal` |
| `output` | 報告輸出路徑 | 可選 |
| `noLlm` | 是否使用 LLM | `true` |
| `provider` | LLM 提供者 | 可選 |
| `model` | 模型名稱 | 可選 |
| `verbose` | 詳細進度 | 可選 |
| `yaraRulesDir` | 額外 YARA 規則目錄 | 可選 |

## 八、輸出格式

### 8.1 終端機（預設）

```bash
skillspector scan ./my-skill/
```

### 8.2 JSON 格式

```bash
skillspector scan ./my-skill/ --format json --output report.json
```

### 8.3 Markdown 格式

```bash
skillspector scan ./my-skill/ --format markdown --output report.md
```

### 8.4 SARIF 格式（CI/CD）

```bash
skillspector scan ./my-skill/ --format sarif --output report.sarif
```

### 8.5 多重輸出

```bash
skillspector scan ./my-skill/ \
  --format json --output report.json \
  --report markdown=report.md \
  --report sarif=report.sarif
```

## 九、批次掃描

### 9.1 基本批次掃描

```bash
# 掃描整個目錄的技能集合
python -m contrib.batch_scan.batch_scan ./my-skills/ --no-llm

# 使用多工作程並輸出 JSON
python -m contrib.batch_scan.batch_scan ./my-skills/ \
  --workers 20 -f json -o report.json
```

### 9.2 批次掃描環境設定

```bash
# 參考 .env.example 配置多個 API 金鑰
cat > contrib/batch_scan/.env <<'EOF'
SKILLSPECTOR_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
# 可添加多個金鑰以提高吞吐量
EOF
```

## 十、MCP 倉庫掃描

### 10.1 掃描特定 MCP Server

```bash
skillspector scan 'ac.inference.sh/mcp' --mcp-registry \
  --format json --output current.json
```

### 10.2 掃描整個 MCP 目錄

```bash
skillspector scan 'https://registry.modelcontextprotocol.io/v0.1/servers' \
  --mcp-registry --format json --output full.json
```

### 10.3 比較兩次掃描結果

```bash
# 掃描初次狀態
skillspector scan registry-before.json --mcp-registry \
  --format json --output previous.json

# 掃描更新後狀態並比較
skillspector scan registry-after.json --mcp-registry \
  --format json \
  --mcp-registry-compare previous.json \
  --output compared.json
```

## 十一、排除檔案與範圍控制

### 11.1 排除特定檔案

```bash
skillspector scan ./my-skill \
  --exclude 'tests/*' \
  --exclude 'fixtures/*.json'
```

### 11.2 遞迴掃描集合

```bash
# 掃描包含多個子目錄的技能集合
skillspector scan ./my-skills/ --recursive --no-llm --format json
```

### 11.3 限制掃描數量

```bash
# 限制最多掃描 100 個技能
skillspector scan ./my-skills/ \
  --recursive --max-skills 100 --no-llm --format json
```

## 十二、安全性注意事項

### 12.1 Windows Application Control (WDAC)

若 WDAC 策略封鎖未簽名的原生模組，掃描可能失敗。

**解決方案**：
1. 使用 WSL 或 Docker 執行
2. 向管理員請求允許列表 SkillSpector 安裝目錄

### 12.2 報告安全漏洞

若發現安全問題，請透過私密管道回報：
- 網頁：https://www.nvidia.com/object/submit-security-vulnerability.html
- 郵件：psirt@nvidia.com

## 十三、檔案結構

```
skillspector/
├── src/skillspector/         # 主要程式碼
│   ├── graph.py              # LangGraph workflow
│   ├── cli.py                # CLI 介面
│   ├── models.py             # 數據模型
│   ├── nodes/                # 分析器節點
│   │   └── analyzers/        # 71 個漏洞模式
│   └── providers/            # LLM 提供者
├── tests/                    # 測試套件
│   ├── unit/                 # 單元測試
│   ├── integration/          # 整合測試
│   └── nodes/                # 節點測試
├── contrib/batch_scan/       # 批次掃描工具
├── docs/                     # 文檔
├── Makefile                  # 建構目標
└── pyproject.toml            # 專案設定
```

## 十四、參考文獻

1. [官方文檔](https://docs.nvidia.com/skills/)
2. [GitHub 倉庫](https://github.com/NVIDIA/SkillSpector)
3. [NVIDIA Skills Catalog](https://github.com/NVIDIA/skills)
4. [安全政策](SECURITY.md)

**報告結束**
