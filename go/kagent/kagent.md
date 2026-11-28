# Kagent 技術報告

**日期**: 2026-11-28  
**版本**: v0.1.0（參考文檔）  
**授權**: Apache 2.0

## 簡介

**Kagent** 是一個 Kubernetes 原生的 AI Agent 管理框架，讓開發者能夠在 Kubernetes 上輕鬆構建、部署和管理 AI Agent。Kagent 與 CNCF 的 **Agent Substrate** 協同運作，提供沙箱化、掛起/恢復的執行環境，支援高密度的 Agent 部署。

### 核心特性

- **Kubernetes Native**: 透過 Kubernetes API 和熟悉的 `kubectl` 工作流程管理 Agent
- **沙箱化執行**: 每個 Agent 在獨立的沙箱（gVisor 或 microVM）中運行
- **掛起/恢復**: 閒置時掛起 Agent，恢復時僅需 150ms
- **零信任安全**: 預設封鎖外連，憑證透過策略動態注入
- **多模型支援**: 支援 OpenAI、Anthropic、Gemini、Ollama 等模型提供者
- **MCP 工具**: 內建 Kubernetes、Grafana、Prometheus 等 MCP 工具

## 系統需求

### 前置條件

| 項目 | 版本 | 說明 |
|------|------|------|
| Docker | v0.23.0+ | 含 **Docker Buildx** |
| Git | - | 版本控制 |
| Go | v1.27.3+ | 程式語言 |
| Helm | - | 應用程式套件管理 |
| Kind | v0.33.0+ | Kubernetes 開發環境 |
| kubectl | v1.36.0+ | Kubernetes 指令列工具 |
| Make | - | 構建自動化 |
| Node.js | v24.13.0+ | 含 **Corepack/Yarn** |
| uv | v0.10.4+ | Python 包管理工具 |

### 推薦配置

- CPU: 8 核心以上
- 記憶體: 16GB RAM
- 磁碟空間: 50GB 以上（用於 Kind 叢集和影像）
- 網路: 穩定的連接以拉取 Docker 影像

## 步驟一：安裝 Kagent

### 1.1 建立 Kind 叢集

首先建立一個 Kind Kubernetes 叢集：

```bash
make create-kind-cluster
```

這會自動建立包含 PostgreSQL 和必要基礎設施的開發環境。

### 1.2 設定模型提供者

選擇您需要的 AI 模型提供者並設定對應的 API 金鑰：

```bash
# 選擇提供者（支援：openAI, anthropic, azureOpenAI, gemini, ollama）
export MODEL_PROVIDER=openAI
# 或
export MODEL_PROVIDER=anthropic
```

然後設定對應的 API 金鑰：

```bash
# OpenAI
export OPENAI_API_KEY=sk-your-openai-api-key

# Anthropic
export ANTHROPIC_API_KEY=sk-ant-your-anthropic-api-key

# 或建立 .env 檔案（Git 忽略）
cat > .env << EOF
MODEL_PROVIDER=openAI
OPENAI_API_KEY=sk-your-openai-api-key
EOF
```

> **注意**: `.env` 檔案會被 `.gitignore` 忽略，適合開發環境使用。

### 1.3 編譯並推送到 Kind 註冊表

編譯 Kagent 並推送到 Kind 的內部 Docker 註冊表：

```bash
make build
```

這會編譯以下組件影像：
- `kagent/controller`
- `kagent/ui`
- `kagent/cli`
- `kagent/adk`

### 1.4 安裝 Kagent

執行安裝命令：

```bash
make kagent-cli-install
```

此命令會執行以下操作：

1. 安裝 Kagent 和 Substrate CRDs
2. 建立憑證權威（CA）材料
3. 安裝 Substrate 的 PodCertificate Controller
4. 建立開發用 PostgreSQL 部署並初始化 Schema
5. 安裝 `substrate-atelet` DaemonSet
6. 安裝 Substrate 和 Kagent，使用憑證認證的 PostgreSQL 連線

安裝完成後，Kagent 儀表板會自動開啟。

### 1.5 可選：安裝監控工具

安裝可選的監控和可視化工具：

```bash
make kagent-addon-install
```

這會安裝以下組件：

| Addon | 描述 | 命名空間 |
|-------|------|----------|
| Istio | 服務網格（Demo Profile） | `istio-system` |
| Grafana | 儀表板和可視化 | `kagent` |
| Prometheus | 指標收集 | `kagent` |
| Metrics Server | Kubernetes 資源指標 | `kube-system` |

### 1.6 訪問 Web 介面

執行 Port-forward 以訪問 Web UI：

```bash
kubectl port-forward svc/kagent-ui 8001:8080
```

然後在瀏覽器中開啟 `http://localhost:8001`。

### 1.7 自訂安裝參數

如需自訂安裝設定，可在 `.env` 檔案中設定 `HELM_ARGS`：

```bash
# .env
HELM_ARGS=--set ui.replicas=0 --set config.logging.level=debug
```

或指定其他 Substrate 和 PodCertificate 的 Chart 來源：

```bash
make kagent-cli-install \
  SUBSTRATE_REPO=oci://example.com/substrate/helm \
  SUBSTRATE_VERSION=1.1.0-alpha1 \
  SUBSTRATE_PODCERT_REPO=oci://example.com/podcert/helm \
  SUBSTRATE_PODCERT_VERSION=0.5.1
```

## 步驟二：測試 Kagent

### 2.1 建立您的第一個 Agent

使用 Kagent 的指令列工具建立一個測試 Agent：

```bash
# 建立 Agent 模板
kagent agent create test-agent \
  --template test-template \
  --harness default \
  --model-config default-model-config
```

或使用 YAML 檔案定義：

```bash
cat > test-agent.yaml << 'EOF'
apiVersion: kagent.io/v1alpha1
kind: Agent
metadata:
  name: test-agent
  namespace: kagent
spec:
  agentTemplate:
    name: default-agents/test-agent
  harness:
    name: default
  modelConfig:
    name: default-model-config
EOF

kubectl apply -f test-agent.yaml
```

### 2.2 啟動 Agent

使用 Kagent CLI 啟動 Agent：

```bash
# 啟動並與 Agent 對話
kagent run test-agent << 'EOF'
Hello, can you help me write a simple Python script?
EOF
```

### 2.3 使用 Web UI 測試

透過 Web UI 測試 Agent：

1. 開啟 `http://localhost:8001`
2. 在左側選擇或建立一個 Agent
3. 在對話視窗中輸入測試問題
4. 觀察 Agent 的回應和執行流程

### 2.4 測試 MCP 工具

Kagent 內建多個 MCP 工具，例如 Kubernetes、Grafana、Prometheus：

```bash
# 查看可用的 MCP 工具
kagent tool list

# 測試 Kubernetes MCP 工具
kagent tool run kubernetes --command "kubectl get pods -n kagent"
```

### 2.5 測試 Session 和 Checkpoint

測試 Agent 的會話持續性和 Checkpoint 功能：

```bash
# 建立會話
kagent session create test-session --agent test-agent

# 暫停 Agent
kagent session suspend test-session

# 稍後恢復 Agent
kagent session resume test-session
```

## 步驟三：驗證安裝

### 3.1 驗證基礎設施

#### 檢查 Kubernetes 資源

```bash
# 檢查 Kagent Deployment
kubectl get deployments -n kagent

# 檢查 Substrate Atelet DaemonSet
kubectl get daemonset substrate-atelet -n kagent

# 檢查 PostgreSQL 狀態
kubectl get pods -n kagent -l app=postgres

# 查看 Controller 日誌
kubectl logs -n kagent deployment/kagent-controller
```

#### 驗證 CRDs 已安裝

```bash
kubectl get crd | grep kagent.io
# 應看到：
# kagent.agent.kagent.io
# kagent.agenttemplate.kagent.io
# kagent.harness.kagent.io
# kagent.modelconfig.kagent.io
# kagent.session.kagent.io
# kagent.task.kagent.io
```

### 3.2 驗證 Agent Substrate

#### 檢查 Sandboxing

```bash
# 查看 Agent 的 Sandbox 設定
kubectl describe pod -n kagent -l app=agent

# 驗證 gVisor 或 microVM 沙箱
docker ps -a | grep sandbox
```

#### 測試掛起/恢復

```bash
# 監控 Agent 狀態
watch kubectl get pods -n kagent -l app=agent

# 觸發 Agent 後觀察其掛起
# Agent 在閒置時應自動掛起並儲存 snapshot
# 下次請求時應快速恢復
```

### 3.3 驗證安全性

#### 檢查憑證注入

```bash
# 驗證 Agent 沒有直接暴露 API 金鑰
kubectl exec -n kagent deployment/kagent-controller -- cat /etc/secrets | grep -v "injected"

# 檢查 Egress Policy
kubectl get egresspolicy -n kagent
```

#### 驗證沙箱隔離

```bash
# 確認每個 Agent 在獨立的沙箱中運行
kubectl describe pod -n kagent -l app=agent <pod-name> | grep -A 20 "Containers"
```

### 3.4 驗證可視化

```bash
# 驗證 Prometheus 收集指標
curl http://localhost:9090/api/v1/query \
  --data-urlencode "query=up"

# 驗證 Grafana 儀表板
curl http://localhost:3000/api/dashboards/db

# 驗證 OpenTelemetry Tracing
make otel-local
# 開啟 http://localhost:16686
```

### 3.5 驗證模型連線

```bash
# 測試模型提供者連線
kubectl logs -n kagent deployment/kagent-controller | grep -i "model.*connected"

# 檢查模型配置
kubectl get modelconfig -n kagent -o wide
```

### 3.6 壓力測試

執行簡單的壓力測試：

```bash
# 建立多個 Agent 測試並發
for i in {1..10}; do
  kagent agent create test-agent-$i \
    --template default-agents/test-agent \
    --harness default
done

# 同時啟動所有 Agent
for i in {1..10}; do
  kagent run test-agent-$i << 'EOF'
Ping
EOF
done

# 監控資源使用
kubectl top pods -n kagent
```

## 故障排除

### 問題 1：Buildx 本地存儲存取超時

**症狀**: `make build` 失敗，提示 `DeadlineExceeded: failed to push localhost:5001/...`

**解決方案**: 重新建立 buildx builder 使用 host networking：

```bash
docker buildx rm kagent-builder-v0.23.0
docker buildx create --name kagent-builder-v0.23.0 \
  --platform linux/amd64,linux/arm64 \
  --driver docker-container \
  --use \
  --driver-opt network=host
make build
```

### 問題 2：PostgreSQL 連線失敗

**症狀**: Controller 日誌顯示無法連線到 PostgreSQL

**診斷**:

```bash
# 檢查 PostgreSQL 狀態
kubectl get pods -n kagent -l app=postgres

# 查看 PostgreSQL 日誌
kubectl logs -n kagent deployment/kagent-postgres

# 驗證憑證認證設定
kubectl get secret kagent-postgres-owner -n kagent -o yaml
```

**解決方案**:

```bash
# 驗證資料庫連接
kubectl logs -n kagent deployment/kagent-controller | grep -i postgres

# 如有必要，重新初始化資料庫
kubectl delete deployment kagent-postgres -n kagent
kubectl apply -f <postgres-manifest>
```

### 問題 3：Agent 無法恢復

**症狀**: Agent 恢復時失敗或回應異常

**診斷**:

```bash
# 查看 Agent 日誌
kubectl logs -n kagent deployment/kagent-controller | grep -A 20 "resume"

# 檢查 Snapshot 狀態
kubectl get pods -n kagent -l app=agent -o wide

# 驗證 Substrate 狀態
kubectl logs -n kagent deployment/substrate-controller
```

**解決方案**:

```bash
# 清除損壞的 snapshot
kubectl delete pods -n kagent -l app=agent
kubectl scale -n kagent deployment/kagent-controller --replicas=0
kubectl scale -n kagent deployment/kagent-controller --replicas=1
```

### 問題 4：MCP 工具連線失敗

**症狀**: Agent 報告無法連線到 MCP 工具

**診斷**:

```bash
# 檢查 MCP Server 狀態
kubectl get pods -n kagent -l app=mcp-server

# 查看 MCP 工具日誌
kubectl logs -n kagent deployment/kagent-mcp-server

# 驗證工具配置
kubectl get remotemcpservers -n kagent -o yaml
```

## 參考資源

### 官方文件

- [Kagent 官方網站](https://kagent.dev/)
- [Kagent 文件](https://kagent.dev/docs/kagent/1.x/)
- [安裝指南](https://kagent.dev/docs/kagent/1.x/setup/installation/)
- [架構指南](https://kagent.dev/docs/kagent/1.x/about/architecture/)
- [核心概念](https://kagent.dev/docs/kagent/1.x/about/core-concepts/)

### GitHub 資源

- [Kagent 原始碼](https://github.com/kagent-dev/kagent)
- [Release 頁面](https://github.com/kagent-dev/kagent/releases)
- [Issue Tracker](https://github.com/kagent-dev/kagent/issues)
- [貢獻指南](https://github.com/kagent-dev/kagent/blob/main/CONTRIBUTING.md)
- [開發指南](https://github.com/kagent-dev/kagent/blob/main/DEVELOPMENT.md)

### 社群

- [Discord](https://discord.gg/Fu3k65f2k3)
- [CNCF Slack - #kagent](https://cloud-native.slack.com/archives/C08ETST0076)
- [Calendar Meetings](https://calendar.google.com/calendar/u/0?cid=Y183OTI0OTdhNGU1N2NiNzVhNzE0Mjg0NWFkMzVkNTVmMTkxYTAwOWVhN2ZiN2E3ZTc5NDA5Yjk5NGJhOTRhMmVhQGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20)

### 採用者

- Solo.io
- Amdocs
- Au10tix
- Krateo
- Welzin
- CodeWizard
- CloudRaft
- Sopra Steria
- ushift

## 附錄：快速命令參考

### 叢集管理

```bash
# 建立 Kind 叢集
make create-kind-cluster

# 摧毀 Kind 叢集
make destroy-kind-cluster
```

### 編譯與安裝

```bash
# 編譯所有組件
make build

# 安裝 CLI 和 Kagent
make kagent-cli-install

# 安裝 Addons（監控工具）
make kagent-addon-install

# 發布 Nightly 版本
gh workflow run nightly.yaml --ref main
```

### 開發流程

```bash
# 啟動本地開發環境
make kagent-cli-install
kubectl scale -n kagent deployment kagent-controller --replicas=0

# 啟動本地 Agent
docker run --rm --net=host \
  -v "$PWD/config.json:/config/config.json:ro" \
  localhost:5001/kebab:latest

# 開啟 Telemetry 檢視
make otel-local
# 開啟 http://localhost:16686
```

### 診斷命令

```bash
# 查看 Controller 狀態
kubectl get deployments -n kagent -o wide

# 查看 Substrate 狀態
kubectl get daemonsets -n kagent -o wide

# 查看 PostgreSQL 狀態
kubectl get pods -n kagent -l app=postgres

# 查看日誌
kubectl logs -n kagent deployment/kagent-controller -f
```

## 版本歷史

### v0.1.0（參考）

- 初始版本
- 支援 OpenAI、Anthropic、Ollama 模型提供者
- 內建 Kubernetes、Grafana、Prometheus MCP 工具
- 完整的沙箱化執行環境

### 未來版本

- 更多模型提供者支援
- 增强的可視化工具
- 更好的性能優化
- 更多預設 Agent 範本

## 授權

本文檔基於 Apache 2.0 授權開源的 Kagent 專案內容整理而成。

* * *

**編寫日期**: 2026-11-28  
**最後更新**: 2026-11-28  
**作者**: Kagent 技術文檔團隊
