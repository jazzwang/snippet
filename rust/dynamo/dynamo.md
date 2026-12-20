# NVIDIA Dynamo 技術報告

**報告日期：** 2026-12-16

## 1. 系統概述

**NVIDIA Dynamo** 是開源的資料中心級推理棧（datacenter-scale inference stack），位於推理引擎之上，不取代 SGLang、TensorRT-LLM 或 vLLM，而是將它們協調成為跨節點的多節點推理系統。

### 核心能力

| 能力 | 說明 |
|------|------|
| **分離的 Prefill/Decode 服務** | 將 prefill 和 decode 分離為獨立可擴展的 GPU 池 |
| **KV-Aware Routing** | 根據 worker 負載和 KV cache 重疊度進行請求路由 |
| **ModelExpress** | 透過 NIXL/NVLink 在 GPU 之間串流模型權重 |
| **Planner** | SLA 驅動的自動擴展器，可調整 pool 配置 |
| **Grove** | 支援 topology 感知的 gang scheduling 的 K8s operator |
| **AISimulate** | 離線預測服務行為並搜尋部署配置 |
| **容錯機制** | Canary 健康檢查 + 進行中請求遷移 |

### 主要成果

| 成果 | 說明 |
|------|------|
| **7x** 每 GPU 吞吐量 | DeepSeek R1 在 GB200 NVL72 上 |
| **7x** 更快速的模型啟動 | ModelExpress 權重串流 |
| **2x** 更快速的 TTFT | KV-Aware Routing |
| **80%** 更少的 SLA 違規 | Planner 自動擴展 |

## 2. 安裝步驟

### 2.1 容器化安裝（推薦，最快）

#### 步驟 1：拉取預構建容器

```bash
# 選擇後端：vLLM 或 SGLang
# vLLM 後端
docker run --gpus all --network host --rm -it nvcr.io/nvidia/ai-dynamo/vllm-runtime:1.7.1

# 或 SGLang 後端
docker run --gpus all --network host --rm -it nvcr.io/nvidia/ai-dynamo/sglang-runtime:1.7.1
```

#### 步驟 2：啟動 Frontend 和 Worker

在容器內部執行：

```bash
# 啟動前端服務（背景執行）
python3 -m dynamo.frontend --http-port 8000 --discovery-backend file > /dev/null 2>&1 &

# 啟動 worker（選擇對應後端）
# vLLM
python3 -m dynamo.vllm --model Qwen/Qwen3-0.6B --discovery-backend file &

# 或 SGLang
python3 -m dynamo.sglang --model-path Qwen/Qwen3-0.6B --discovery-backend file &
```

#### 步驟 3：發送測試請求

```bash
curl -s localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d '{
  "model": "Qwen/Qwen3-0.6B",
  "messages": [{"role": "user", "content": "你好！"}],
  "max_tokens": 100
}' | jq
```

### 2.2 PyPI 安裝

#### 步驟 1：安裝 uv 套件管理工具

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### 步驟 2：安裝 Dynamo 及其後端

```bash
# vLLM 後端
uv pip install --prerelease=allow "ai-dynamo[vllm]"

# SGLang 後端
uv pip install --prerelease=allow "ai-dynamo[sglang]"
```

> **注意**：TensorRT-LLM 需要 `pip` 並指定 `--extra-index-url https://pypi.nvidia.com`

#### 步驟 3：啟動服務

參照 2.1 節啟動前端和 worker。

### 2.3 Kubernetes 部署（生產環境推薦）

#### 步驟 1：安裝 Dynamo Platform

```bash
# 安裝 Dynamo Platform（預先設定）
# 參考官方安裝指南
```

#### 步驟 2：部署單 manifest

```yaml
# Zero-config deploy：指定模型 + SLA，Dynamo 自動處理
apiVersion: nvidia.com/v1beta1
kind: DynamoGraphDeploymentRequest
metadata:
  name: my-model
spec:
  model: Qwen/Qwen3-0.6B
  backend: vllm
  sla:
    ttft: 200.0   # ms
    itl: 20.0     # ms
  autoApply: true
```

#### 步驟 3：使用預設 Recipe

```yaml
# DeepSeek-R1 with SGLang (Disaggregated Mode)
apiVersion: nvidia.com/v1beta1
kind: DynamoGraphDeploymentRequest
metadata:
  name: deepseek-r1
spec:
  model: meta-llama/DeepSeek-R1
  backend: sglang
  sla:
    ttft: 500.0
    itl: 100.0
  disaggregated: true
```

## 3. 測試步驟

### 3.1 基本功能測試

```bash
# 測試聊天完成
curl -s localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen3-0.6B",
    "messages": [
      {"role": "user", "content": "請用繁體中文解釋什麼是 AI"}
    ],
    "max_tokens": 100
  }' | jq '.choices[0].message.content'
```

### 3.2 效能測試

#### 使用 AIPerf 進行基準測試

```bash
# 參考 Benchmarking Guide
# docs/fern/pages/recipes/feature-benchmarks/benchmarking-guide.md
```

### 3.3 KV-Aware Routing 測試

```bash
# 測試路由功能
curl -s localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen3-0.6B",
    "messages": [{"role": "user", "content": "測試 KV cache"}],
    "max_tokens": 50
  }'
```

## 4. 驗證步驟

### 4.1 檢查服務狀態

```bash
# 檢查 Frontend 是否運作
curl -s localhost:8000/v1/models | jq

# 檢查 OpenAPI 規格
curl -s localhost:8000/openapi.json | jq '.info.title'
```

### 4.2 驗證後端整合

```bash
# 確認後端模型已載入
# 查看 worker logs
docker ps | grep dynamo
```

### 4.3 驗證 SLA 配置

```bash
# 測試 TTFT（Time to First Token）
# 應該符合配置的 SLA（如 ttft: 200ms）
```

### 4.4 驗證容錯機制

```bash
# 模擬 worker 故障，觀察請求是否自動重定向
# Canary 健康檢查應該能偵測到故障
```

## 5. 請求路由拓撲

Dynamo 支援兩種 Kubernetes 請求路由拓撲：

| 拓撲 | 說明 | 適用情境 |
|------|------|----------|
| **Dynamo-native Frontend routing** | Dynamo Frontend 直接服務 HTTP，整合 Dynamo Router | 本地開發、單一節點部署 |
| **Gateway API routing with GAIE** | Kubernetes Gateway API Inference Extension gateway | 標準化 Gateway API 的 K8s 平台 |

### 請求流程

- **Dynamo-native 路徑**：`client → Frontend → Router → workers`
- **Gateway API 路徑**：`client → Gateway → EPP → Frontend sidecar (direct) → workers`

## 6. 從源碼編譯（開發者）

### 步驟 1：安裝系統相依性（Ubuntu 24.04）

```bash
sudo apt install -y build-essential libhwloc-dev libudev-dev pkg-config libclang-dev protobuf-compiler python3-dev cmake
```

### 步驟 2：安裝 Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh && source $HOME/.cargo/env
```

### 步驟 3：建立 venv 並編譯

```bash
uv venv dynamo && source dynamo/bin/activate
uv pip install pip 'maturin[patchelf]'
cd lib/bindings/python && maturin develop --uv && cd $PROJECT_ROOT
uv pip install -e lib/gpu_memory_service
uv pip install -e .
```

### 步驟 4：使用 Devcontainer（VSCode/Cursor）

```bash
# 開啟 devcontainer
code .
```

## 7. 支援的後端框架

| 後端 | 分離的 Prefill/Decode | KV-Aware Routing | SLA-Based Planner | 多模態 | 工具呼叫 |
|------|---------------------|-----------------|------------------|-------|---------|
| **SGLang** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **TensorRT-LLM** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **vLLM** | ✅ | ✅ | ✅ | ✅ | ✅ |

## 8. 參考資源

- **官方文件**：https://docs.nvidia.com/dynamo/
- **Roadmap**：https://github.com/ai-dynamo/dynamo/issues/14124
- **Recipes**：https://github.com/ai-dynamo/dynamo/tree/main/recipes
- **Examples**：https://github.com/ai-dynamo/dynamo/tree/main/examples
- **Slack 社群**：https://ai-dynamo.org/slack

*本報告基於 NVIDIA Dynamo GitHub 官方倉庫撰寫*
