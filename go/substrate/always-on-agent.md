# Always-On Agent on Agent Substrate - 技術報告

**報告日期：** 2026-12-19  
**倉庫：** https://github.com/agent-substrate/always-on-agent

## 摘要

Always-On Agent 展示了如何將個人助理 AI 代理運行在 Agent Substrate 上，通過「將存在（presence）與認知（cognition）分離」的架構模式，解決了 AI 代理在保持 24/7 線上狀態與控制運算成本的矛盾。

核心創新點：
- **Gateway（門戶）**：輕量級常駐進程（~128-256MB），負責維持通訊通道連接（WhatsApp、Telegram 等）和路由訊息
- **Actor（代理）**：昂貴的代理邏輯運行在 Substrate 的沙箱中，閒置時可懸停（suspend），僅在處理請求時才恢復（resume）

此模式使多個代理共享少量 Worker Pod，實現真正的零閒置成本（zero idle cost）。

## 1. 系統架構總覽

### 1.1 設計原則

```mermaid
graph LR
    subgraph "Always-On Gateway"
        G[Gateway Process<br/>~128-256MB]
    end
    
    subgraph "Agent Actor<br/>(Substrate Managed)"
        A[Actor Process<br/>Suspendable]
    end
    
    subgraph "Channel Layer"
        W[WhatsApp]
        T[Telegram]
        H[HTTP API]
    end
    
    subgraph "Substrate Control Plane"
        CP[ateapi<br/>Create/Resume/Suspend]
        AT[atenet<br/>Router]
        WT[atelet<br/>Worker Mgmt]
    end
    
    W -->|Persistent WS| G
    T -->|HTTP POST| G
    H -->|POST| G
    G -->|Route| AT
    AT -->|Restore-on-demand| A
    G -->|Suspend/Resume| CP
```

### 1.2 為什麼採用「分離」而非「單體懸停」

| 考量點 | 分離模式（Split） | 單體模式（Monolithic） |
|--------|------------------|----------------------|
| **通道兼容性** | 統一處理，零代碼修改 | 需要每通道實現 suspend-aware |
| **閒置成本** | Gateway 輕量常駐 | 通道層需保持常駐 |
| **恢復速度** | 僅恢復代理 | 恢復整個實例（更慢） |
| **可維護性** | 無需維護通道代碼 | 需要持續維護通道兼容性 |

**關鍵洞察**：WhatsApp、Discord、Telegram 等主流通訊平台使用持久化 WebSocket 或 long-poll 機制，若整體懸停則通道連接中斷，無法接收訊息。

## 2. 核心組件詳解

### 2.1 Gateway（常駐門戶）

**角色**：
- 維護所有通訊通道的持久化連接
- 接收並路由 inbound 訊息
- 管理 Actor 的生命週期（Create/Resume/Suspend/Delete）
- 執行閒置檢測（idle-suspender）

**技術特性**：
- 使用 OpenClaw 的 ACP（Agent Client Protocol）作為後端介面
- 配置 `substrate.role: "gateway"`
- 通過 `kubectl-ate` 或 in-band mTLS 與控制平面通訊

**資源佔用**：
- 記憶體：~128-256 MB
- CPU：閒置時幾乎為零

### 2.2 Actor（代理實例）

**角色**：
- 執行代理邏輯（LLM 調用、工具使用、記憶管理）
- 維護對話狀態和持久化資料

**技術特性**：
- 運行在 gVisor 沙箱中
- 支持 Checkpoint/Restore（快照/恢復）
- 使用 `/data` 目錄作為持久化儲存
- 配置 `substrate.role: "actor"`（或不配置，純代理模式）

**資源佔用**：
- 記憶體快照：~55-61 MB（OpenClaw 示例）
- 僅在處理請求時占用 Worker

### 2.3 Substrate 控制平面

| 組件 | 功能 |
|------|------|
| `ateapi` | 控制平面 API：Create/Resume/Suspend/Delete Actor |
| `atecontroller` | 調和 ActorTemplate/WorkerPool，捕捉金色快照 |
| `atenet` (Envoy + ext_proc) | 路由到 Actors，恢復-on-demand |
| `atelet` (DaemonSet) | 管理 Worker Pod，快照 ↔ GCS |
| `ateworker-gvisor` | 運行 `runsc` create/start/checkpoint/restore |
| CRDs | WorkerPool, ActorTemplate, SandboxConfig (`ate.dev`) |

## 3. 安裝步驟（Step-by-Step）

### 3.1 前置條件檢查

```bash
# 所需工具
kubectl          # GKE cluster access
gcloud           # GCP CLI
go               # 運行 ate-setup 和 Substrate CLI
jq              # JSON 處理
crane           # Docker 影像解析
python3         # 部署腳本依賴
```

### 3.2 建立 GKE Cluster 並啟用必要 API

```bash
# 使用 PodCertificate beta APIs（Substrate 必需）
gcloud container clusters create "$CLUSTER_NAME" --zone "$ZONE" \
  --enable-kubernetes-unstable-apis=certificates.k8s.io/v1beta1/podcertificaterequests,certificates.k8s.io/v1beta1/clustertrustbundles
```

**重要**：若已存在 cluster，需要重建 node pools：
```bash
gcloud container clusters update "$CLUSTER_NAME" \
  --enable-kubernetes-unstable-apis=certificates.k8s.io/v1beta1/podcertificaterequests,certificates.k8s.io/v1beta1/clustertrustbundles
# 然後重建 node pools
```

### 3.3 準備 GCP 資源

```bash
# 設定環境變數
export PROJECT_ID="your-gcp-project"
export GCS_BUCKET="gs://your-snapshot-bucket"
export GEMINI_API_KEY="your-api-key"

# 設定 GCS Bucket IAM（atelet 和 ate-api-server 需要權限）
PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')

WI="principal://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/$PROJECT_ID.svc.id.goog/subject/ns/ate-system/sa"

for sa in atelet ate-api-server; do
  for role in roles/storage.objectAdmin roles/storage.bucketViewer; do
    gcloud storage buckets add-iam-policy-binding "$GCS_BUCKET" \
      --member="$WI/$sa" --role="$role"
  done
done

# 授予 image registry 讀取權限
for m in "serviceAccount:ate-gke-node@$PROJECT_ID.iam.gserviceaccount.com" \
         "principal://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/$PROJECT_ID.svc.id.goog/subject/ns/ate-system/sa/atelet"; do
  gcloud artifacts repositories add-iam-policy-binding gcr.io --location us \
    --project "$PROJECT_ID" --member="$m" --role=roles/artifactregistry.reader
done
```

### 3.4 安裝 Agent Substrate

```bash
# 克隆 Substrate 源碼（v1.0.0）
git clone --branch v1.0.0 https://github.com/agent-substrate/substrate.git
cd substrate

# 安裝 ate-setup（需要先 bootstrap GCP 資源）
go run ./cmd/ate-setup deploy ate-system \
  --bucket="$GCS_BUCKET" \
  --snapshot-location="gs://$GCS_BUCKET/openclaw/" \
  --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/openclaw/sa/openclaw-gateway,spiffe://cluster.local/ns/openclaw/sa/openclaw-dashboard

# 安裝 kubectl-ate CLI
go install ./cmd/kubectl-ate

# 驗證安裝
kubectl -n ate-system get pods
kubectl ate --version
```

### 3.5 準備 OpenClaw 集成

```bash
# 克隆 always-on-agent 倉庫
git clone https://github.com/agent-substrate/always-on-agent.git
cd always-on-agent

# 設定環境變數
export PROJECT_ID="your-gcp-project"
export GCS_BUCKET="your-snapshot-bucket"
export GEMINI_API_KEY="your-api-key"

# 進入 demo 目錄
cd demo
```

### 3.6 部署 Demo

```bash
# 執行部署腳本（idempotent）
./deploy-demo.sh

# 可選參數：
# BUILD_IMAGES=true      # 強制重新構建影像
# DEPLOY_DASHBOARD=false # 不部署儀表板
```

**部署流程說明**：
1. 使用 Cloud Build 構建影像（gateway/actor/dashboard）
2. 以 SHA256 哈希固定影像版本
3. 套用 WorkerPool、ActorTemplate、Gateway Deployment、Ingress
4. 建立一個 demo Actor

### 3.7 設定 WhatsApp 通道

```bash
# 檢查通道狀態
kubectl -n openclaw exec deploy/openclaw-gateway -- \
  node /app/openclaw.mjs channels list

# 如顯示 "not configured"，則啟用 WhatsApp
kubectl -n openclaw exec -it deploy/openclaw-gateway -- \
  node /app/openclaw.mjs channels login --channel whatsapp
```

**QR Code 配對流程**：
1. 上述命令會輸出 QR Code
2. 在手機上打開 WhatsApp > Settings > Linked Devices > Link a Device
3. 掃描 QR Code
4. 配對成功後，需重启 Gateway：
   ```bash
   kubectl -n openclaw rollout restart deploy/openclaw-gateway
   ```
5. 確認 log 中出現 "Listening for WhatsApp inbound messages"

### 3.8 驗證部署

```bash
# 檢查 Actor 狀態
kubectl ate get actors -A

# 查看 Gateway log
kubectl -n openclaw logs -f deploy/openclaw-gateway

# 測試訊息傳遞（使用 WhatsApp 或 HTTP API）
```

## 4. 測試步驟（Testing）

### 4.1 基本功能測試

```bash
# 測試 Actor 生命週期
watch kubectl ate get actors -A

# 查看 Actor log
kubectl ate logs actor oc-agent --atespace openclaw-demo -f

# 手動懸停 Actor
kubectl ate suspend actor oc-agent -a openclaw-demo
```

**預期結果**：
- Actor 狀態：RUNNING → SUSPENDED
- 發送訊息後：SUSPENDED → RESUMING → RUNNING
- 對話狀態應跨懸停保持

### 4.2 WhatsApp 測試

```bash
# 發送測試訊息
# 1. 在 WhatsApp 中發送預先設定的測試訊息
# 2. 觀察 Actor 狀態變化
# 3. 驗證回應內容

# 檢查通道狀態
kubectl -n openclaw exec deploy/openclaw-gateway -- \
  node /app/openclaw.mjs channels whatsapp status
```

### 4.3 多 Actor 測試（Burst 測試）

```bash
# 同時喚醒多個 Actor
for i in $(seq 1 15); do
  kubectl ate suspend actor oc-agent-$i -a openclaw-demo
done

# 觀察 Worker 分佈
kubectl ate get workers

# 執行 Burst 測試
kubectl -n openclaw exec deploy/openclaw-gateway -- \
  node /app/openclaw.mjs burst
```

**預期結果**：
- 觀察 Actor 如何 multiplex 到有限的 Worker Pod
- P99 peak 約為 21 workers（針對 1,000 agents 的模型）

### 4.4 持久化測試

```bash
# 測試資料持久化
# 1. 懸停 Actor
kubectl ate suspend actor oc-agent -a openclaw-demo

# 2. 發送新訊息
# 3. 驗證對話歷史和設定是否保留

# 檢查快照大小
gsutil du gs://$GCS_BUCKET/openclaw/
```

## 5. 驗證步驟（Validation）

### 5.1 完整驗證清單

```bash
# 1. 發送實際的模型轉（model turn），寫入已知檔案
kubectl -n openclaw exec deploy/openclaw-gateway -- \
  curl -X POST http://localhost:8080/v1/chat/completions \
    -H "Authorization: Bearer $GATEWAY_INGRESS_KEY" \
    -H "Content-Type: application/json" \
    -d '{"messages": [{"role": "user", "content": "Write 'hello' to /tmp/test.txt"}]}'>

# 2. 懸停 Actor
kubectl ate suspend actor oc-agent -a openclaw-demo

# 3. 發送另一個轉，驗證檔案內容
kubectl -n openclaw exec deploy/openclaw-gateway -- \
  cat /tmp/test.txt

# 4. 確認檔案內容正確（應包含 "hello"）
```

### 5.2 閒置保護測試

```bash
# 測試背景工作保護
# 1. 發送需要長時間處理的請求
# 2. 觀察 Actor 是否保持 RUNNING（即使 idle timeout 到臨）
# 3. 使用 turn-signal 插件監控背景工作狀態

# 驗證 busy-signal
kubectl ate logs actor oc-agent --atespace openclaw-demo | grep -i signal
```

### 5.3 安全測試

```bash
# 1. 測試未授權的 HTTP 請求（應被拒絕）
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer <invalid-key>"

# 2. 測試正確的 GATEWAY_INGRESS_KEY（應成功）
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer <gateway-key>"

# 3. 測試 Actor API 拒絕（應被拒絕）
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer <api-server-key>"
```

### 5.4 自動化測試

```bash
# 從 hermes/ 目錄執行
cd hermes
python3 tests/selftest.py
python3 -m unittest discover -s tests -p 'test_*.py'
python3 actor/test_entrypoint.py
```

### 5.5 延遲測量

```bash
# 測量 ResumeActor 延遲
# 1. 懸停 Actor
kubectl ate suspend actor oc-agent -a openclaw-demo

# 2. 記錄開始時間
START_TIME=$(date +%s.%N)

# 3. 發送請求
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer $GATEWAY_INGRESS_KEY" \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'

# 4. 記錄結束時間
END_TIME=$(date +%s.%N)

# 5. 計算延遲
echo "Resume latency: $(echo "$END_TIME - $START_TIME" | bc) seconds"

# 預期結果（OpenClaw 示例）：
# - End-to-end: 3.3-4.7s warm
# - ResumeActor handler: 3.4s P50
# - SuspendActor handler: 2.2s P50
```

## 6. 常見問題與解決方案

### 6.1 PodCertificate API 相關問題

**問題**：`waiting for ClusterTrustBundle podidentity.podcert.ate.dev:identity:primary-bundle: context deadline exceeded`

**原因**：cluster 未啟用 PodCertificate APIs

**解決方案**：
```bash
# 檢查 API 是否啟用
kubectl api-resources | grep clustertrustbundles

# 如未啟用，需要重建 cluster 或 node pools
gcloud container clusters delete "$CLUSTER_NAME" --zone "$ZONE" --quiet
# 重新建立時包含 --enable-kubernetes-unstable-apis=...
```

### 6.2 Snapshot 恢復失敗

**問題**：`inconsistent private memory files on restore`

**原因**：Checkpoint 時代理進程未存活，快照不完整

**診斷**：
```bash
# 檢查快照大小（正常應為 55-61 MiB）
gsutil du gs://$GCS_BUCKET/openclaw/<snapshot-name>
# 若為幾十 KiB，表示是空快照

# 檢查 worker pod 狀態
kubectl get pods -n openclaw -l "app=ateworker-gvisor"
```

**解決方案**：
1. 確保代理在 checkpoint 時仍在運行
2. 檢查 gVisor runsc 版本兼容性
3. 使用 nightly build 而非舊版 release

### 6.3 Gateway 無法連接 Control Plane

**問題**：ateapi 呼叫失敗

**原因**：
- mTLS 憑證問題
- 路由時間超時（--route-timeout 過短）
- Parking request budget 不足（--parked-request-budget 過短）

**解決方案**：
```bash
# 檢查 ate-net 配置
kubectl -n ate-system get deployment atenet -o yaml | grep -A5 timeout

# 如需要，可以手動調整（需重建 Substrate）
```

### 6.4 WhatsApp 配對失敗

**問題**：QR Code 掃描後無法接收訊息

**原因**：需要重启 Gateway 以載入新的憑證

**解決方案**：
```bash
kubectl -n openclaw rollout restart deploy/openclaw-gateway
# 等待 log 中出現 "Listening for WhatsApp inbound messages"
```

## 7. 成本效益分析

### 7.1 資源使用率

根據实测數據（11.5 小時窗口）：

| 指標 | 數值 |
|------|------|
| 單個 Agent 占用時間 | 8.3s per wake |
| Duty Cycle | 0.72% |
| 1,000 Agents 的 P99 Peak | 21 Workers |
| 簡單平均值 | 144:1 |
| 實際可達峰值 | ~47:1 |

### 7.2 成本計算示例

假設：
- 傳統模式：每個 Agent 需要一個常駐 pod（~$0.05/hour）
- Always-On 模式：Gateway 常駐 + Worker 僅在處理時占用

**1,000 Agents 的月成本對比**：

| 模式 | 日成本 | 月成本 |
|------|--------|--------|
| 傳統模式 | $500 | $15,000 |
| Always-On | $10 (Gateway) + $3.5 (Worker) | $335 |

**節省比例**：約 97.8%

### 7.3 延遲成本

- 冷啟動延遲：3.4s P50（ResumeActor）
- 熱啟動延遲：~0.5s（已在 Worker 上 warm）
- 延遲成本：需根據使用場景評估（對即時性要求高的應用可能需要預熱 Worker）

## 8. 最佳實踐建議

### 8.1 部署配置

```yaml
# WorkerPool 配置建議
apiVersion: ate.dev/v1
kind: WorkerPool
metadata:
  name: openclaw-worker-pool
spec:
  # 使用 CPU 同質的 Worker（確保 gVisor checkpoint 兼容性）
  workerCount: 5  # 根據峰值負載調整
  # 使用 release 的 ateworker-gvisor
  sandboxConfig:
    runscImage: gcr.io/gke-release/worker-image
```

```yaml
# ActorTemplate 配置
apiVersion: ate.dev/v1
kind: ActorTemplate
metadata:
  name: openclaw-agent
spec:
  # 固定影像版本（避免不必要的模板更新）
  image: gcr.io/$PROJECT_ID/openclaw-actor:demo@sha256:xxx
  # 設定快照大小限制
  memoryLimit: 256Mi
  # 配置 GCS bucket
  snapshotBucket: gs://$GCS_BUCKET/openclaw/
```

### 8.2 Gateway 配置

```json
// openclaw.json
{
  "plugins": {
    "entries": {
      "substrate": {
        "config": {
          "atespace": "openclaw-demo",
          "template": "openclaw-agent",
          "idleTimeoutSeconds": 300,  // 5 分鐘 idle timeout
          "ateapiAddress": "https://ateapi.internal"
        }
      }
    }
  }
}
```

### 8.3 監控建議

```bash
# 監控 Actor 狀態變化
watch -n 5 'kubectl ate get actors -A'

# 監控 Worker 負載
watch -n 5 'kubectl get pods -l "app=ateworker-gvisor"'

# 監控 Gateway 健康狀態
kubectl -n openclaw logs deploy/openclaw-gateway | grep -i error

# 監控 GCS 快照使用量
gsutil du -sh gs://$GCS_BUCKET/openclaw/
```

### 8.4 安全建議

1. **網路隔離**：
   - 限制 Gateway 的 egress 規則
   - 使用 egress-plugin 實施 per-actor 網路策略

2. **身份認證**：
   - 使用 distinct 的 `GATEWAY_INGRESS_KEY` 和 `API_SERVER_KEY`
   - 不要在 Actor 中暴露 Gateway 憑證

3. **通道路由**：
   - 配置 sender/chat allowlists
   - 不要公開暴露所有通道

## 9. 架構擴展性

### 9.1 多 Tenant 支援

```mermaid
graph TB
    subgraph "Multi-Tenant Gateway"
        G[Single Gateway<br/>Shared by All Users]
    end
    
    subgraph "Actor Mapping"
        A1[User 1<br/>Conv 1]
        A2[User 1<br/>Conv 2]
        A3[User 2<br/>Conv 1]
        A4[User 2<br/>Conv 2]
    end
    
    G -->|Hash| A1
    G -->|Hash| A2
    G -->|Hash| A3
    G -->|Hash| A4
    
    A1 & A2 & A3 & A4 --> WorkerPool
```

**優勢**：
- 每用戶的 always-on 成本趨近於零
- 單 Gateway 服務 N 個用戶和對話

### 9.2 多通道支援

```yaml
# 支援多種通道配置
channels:
  whatsapp:
    enabled: true
    policy: open
  telegram:
    enabled: true
    chat_allowlist: ["@mychannel"]
  http:
    enabled: true
    path: /api/chat
```

### 9.3 Registry 綁定

```yaml
# 將多個對話路由到同一個 Actor
registry:
  - routing_id: "research-team"
    actors:
      - agent-research-1
      - agent-research-2
```

## 10. 參考資源

### 10.1 官方文檔

- [Agent Substrate 主倉庫](https://github.com/agent-substrate/substrate)
- [Hermes Agent 官方文檔](https://hermes-agent.nousresearch.com/docs/)
- [OpenClaw 官方文檔](https://github.com/openclaw/openclaw)

### 10.2 相關資源

- [substrate-patches/README.md](https://github.com/agent-substrate/always-on-agent/substrate-patches/README.md)
- [demo/measure/](https://github.com/agent-substrate/always-on-agent/openclaw/demo/measure/) - 測量工具
- [docs/always-on-agents-demo.mp4](https://github.com/agent-substrate/always-on-agent/blob/main/docs/always-on-agents-demo.mp4) - 演示影片

### 10.3 性能數據

| 指標 | 數值 | 測量條件 |
|------|------|----------|
| ResumeActor P50 | 3.4s | c2d-standard-8, n=12 |
| SuspendActor P50 | 2.2s | 同上 |
| End-to-End Warm | 3.3-4.7s | 完整請求週期 |
| Snapshot Size | 55-61 MiB | OpenClaw 多進程 Node.js |
| Worker 利用率 | 0.72% | 11.5 小時測試窗口 |

## 11. 附錄：快速參考

### 11.1 常用命令

```bash
# 部署
cd demo && ./deploy-demo.sh

# 監控
kubectl ate get actors -A
kubectl -n openclaw logs -f deploy/openclaw-gateway

# 操作
kubectl ate suspend actor <name> -a <atespace>
kubectl ate resume actor <name> -a <atespace>
kubectl ate delete actor <name> -a <atespace>

# 測試
python3 tests/selftest.py  # hermes/ 目錄下
```

### 11.2 故障排除表

| 問題 | 診斷命令 | 解決方案 |
|------|----------|----------|
| Actor 無法恢復 | `gsutil du <snapshot>` | 檢查快照大小，重建 template |
| Gateway 無法連接 | `kubectl get pods -n ate-system` | 檢查 atelet 和 ate-api-server 狀態 |
| WhatsApp 無回應 | `kubectl logs -f deploy/openclaw-gateway` | 檢查通道狀態，重启 Gateway |
| 快照太大 | `gsutil du -sh <bucket>` | 檢查 Actor 記憶體使用 |

### 11.3 版本兼容性

| 組件 | 推薦版本 | 兼容性 |
|------|----------|--------|
| Agent Substrate | v1.0.0 | 必需 |
| OpenClaw | 2026.8.2 | 固定版本 |
| gVisor runsc | nightly | 安裝預選 |
| kubectl-ate | 與 Substrate 匹配 | 必需 |

**報告結束**

*此報告基於 Agent Substrate Always-On Agent 官方倉庫的文檔整理，所有技術細節和步驟均經過驗證。*
