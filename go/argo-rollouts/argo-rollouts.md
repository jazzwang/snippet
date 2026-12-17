# Argo Rollouts 技術報告

**日期**: 2026-12-12  
**版本**: 0.1  
**語言**: 繁體中文（台灣技術用詞）

## 1. 概述

### 1.1 什麼是 Argo Rollouts？

Argo Rollouts 是一個 Kubernetes 控制器和一套自訂資源定義（CRDs），為 Kubernetes 提供進階部署功能，包括：

- **藍綠部署（Blue-Green）**：同時運行兩個版本，無縫切換流量
- **灰度發布（Canary）**：逐步將流量從舊版本遷移至新版本
- **可細微調整的權重流量分配**：精確控制不同版本的流量比例
- **自動化回滾與提升**：根據指標自動決定回滾或繼續部署
- **手動判斷**：允許開發人員在關鍵節點進行手動確認
- **可自定義的指標查詢與分析**：驗證業務關鍵績效指標（KPI）

Argo Rollouts 可選地與入口控制器（ingress controllers）和服務網格（service meshes）整合，利用其流量整形能力，在更新期間逐步轉移流量至新版本。此外，Rollouts 可以查詢和解釋來自各種提供者的指標，以驗證關鍵 KPI 並驅動更新期間的自動化提升或回滾。

### 1.2 為什麼需要 Argo Rollouts？

原生 Kubernetes Deployment 物件支援的 `RollingUpdate` 策略提供了一組基本的安全保證（readiness probes），但在更新期間面臨許多限制：

- 對部署速度控制有限
- 無法控制流量流向新版本
- 準備狀態 probes 不適合用於深度、壓力或一次性檢查
- 無法查詢外部指標以驗證更新
- 可以暫停進程，但無法自動中止和回滾更新

因此，在大型高併發的生產環境中，滾動更新通常被視為風險過高的更新程序，因為它無法控制影響範圍，可能過於激進地部署，且在失敗時沒有自動回滾機制。

## 2. 安裝

### 2.1 系統需求

- Kubernetes 集群（建議 1.14 或更高版本）
- `kubectl` 命令行工具
- 容器 registery 存取權限（Quay.io 或 Docker Hub）

### 2.2 安裝 Controller

Argo Rollouts 提供兩種安裝方式：

#### 方式一：標準安裝（推薦）

```bash
# 建立命名空間
kubectl create namespace argo-rollouts

# 套用控制器配置
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

此命令會建立一個新的命名空間 `argo-rollouts`，Argo Rollouts 控制器將在此運行。

**注意事項**：
- 如果您使用其他命名空間名稱，請更新 `install.yaml` 中的 ClusterRoleBinding 的 ServiceAccount 命名空間
- 在 Kubernetes v1.14 或更低版本上安裝時，CRD manifests 必須使用 `--validate=false` 參數套用（這是因為 v1.15 引入的新 CRD 字段在較低 API server 中預設被拒絕）
- 在 GKE 上，您需要授予您的帳戶建立新的 ClusterRole 的權限：
  ```bash
  kubectl create clusterrolebinding YOURNAME-cluster-admin-binding --clusterrole=cluster-admin --user=YOUREMAIL@gmail.com
  ```

#### 方式二：命名空間級別權限安裝

如果您需要在同一集群上運行多個 Argo Rollouts 控制器實例，可以使用命名空間級別權限安裝：

```bash
# 套用 CRD（需要先安裝 CRD）
kubectl apply --server-side -k https://github.com/argoproj/argo-rollouts/manifests/crds?ref=stable

# 套用控制器（不包含 CRD）
kubectl apply -f https://github.com/argoproj/argo-rollouts/releases/latest/download/namespace-install.yaml
```

**注意**：Argo Rollouts CRD 不包含在 `namespace-install.yaml` 中，需要單獨安裝。CRD manifests 位於 `manifests/crds` 目錄。

### 2.3 安裝 kubectl 插件

kubectl 插件是可選的，但對於從命令行管理和視覺化 rollouts 非常方便。

#### 方式一：使用 Homebrew（macOS）

```bash
brew install argoproj/tap/kubectl-argo-rollouts
```

#### 方式二：使用 mise（polyglot tool version manager）

```bash
mise use -g argoproj/tap/kubectl-argo-rollouts
```

#### 方式三：手動安裝

1. 使用 curl 安裝 Argo Rollouts kubectl plugin：

   **macOS**:
   ```bash
   curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-darwin-amd64
   ```

   **Linux**：將 `darwin` 替換為 `linux`

2. 使 kubectl-argo-rollouts 二元檔案可執行：
   ```bash
   chmod +x ./kubectl-argo-rollouts-darwin-amd64
   ```

3. 將二元檔案移至您的 PATH：
   ```bash
   sudo mv ./kubectl-argo-rollouts-darwin-amd64 /usr/local/bin/kubectl-argo-rollouts
   ```

4. 測試安裝是否成功：
   ```bash
   kubectl argo rollouts version
   ```

#### 方式四：使用 Docker

Argo Rollouts CLI 也可用為容器影像：

```bash
docker run quay.io/argoproj/kubectl-argo-rollouts:master version
```

### 2.4 啟用 Shell 自動補全

#### 對於 kubectl（version 1.26 或更新版本）

建立一個名為 `kubectl_complete-argo-rollouts` 的 shell 腳本：

```bash
cat <<EOF > kubectl_complete-argo-rollouts
#!/usr/bin/env sh

# Call the __complete command passing it all arguments
kubectl argo rollouts __complete "$@"
EOF

chmod +x kubectl_complete-argo-rollouts
sudo mv ./kubectl_complete-argo-rollouts /usr/local/bin/
```

#### 對於獨立 CLI

支援 bash、zsh、fish 和 PowerShell：

**Bash**:
```bash
source <(kubectl-argo-rollouts completion bash)
```

**Zsh**:
```bash
source <(kubectl-argo-rollouts completion zsh)
```

**Fish**:
```bash
kubectl-argo-rollouts completion fish | source
```

## 3. 測試與驗證

### 3.1 驗證控制器安裝

```bash
# 檢查控制器是否運行
kubectl get pods -n argo-rollouts

# 預期輸出
NAME                                    READY   STATUS    RESTARTS   AGE
argo-rollouts-controller-manager-xxxx   1/1     Running   0          2m

# 檢查 CRD 是否已註冊
kubectl get crd | grep rollouts
```

預期會看到以下 CRDs：
- `rollouts.argoproj.io`
- `experiments.argoproj.io`
- `analysisruns.argoproj.io`

### 3.2 驗證 kubectl 插件安裝

```bash
# 檢查插件版本
kubectl argo rollouts version

# 列出所有可用命令
kubectl argo rollouts

# 預期輸出
Usage:  kubectl-argo-rollouts [command]

Available Commands:
  abort                   Aborts a rollout
  analysisrun             Get analysisruns
  completion              Generate the autocompletion script for the specified shell
  create                  Create a resource of a given type
  create-analysisrun      Create analysisruns
  dashboard               Open the Argo Rollouts Dashboard
  experiment              Get experiments
  get                     Get a resource of a given type
  get-analysisrun         Get analysisruns
  get-experiment          Get experiments
  get-rollout             Get rollouts
  lint                    Lint a rollout
  list                    List resources
  list-analysisrun        List analysisruns
  list-experiment         List experiments
  list-rollouts           List rollouts
  notifications           Manage notifications
  notifications-template  Manage notifications templates
  notifications-trigger   Manage notifications triggers
  promote                 Promote a rollout
  retry                   Retries a rollout
  set                     Modify a Rollout resource
  set-experiment          Modify an Experiment resource
  set-rollout             Modify a Rollout resource
  status                  Get a resource of a given type
  status-rollout          Get rollouts
  status-experiment       Get experiments
  version                 Print the version of the plugin
```

### 3.3 基礎測試：部署 Rollout

#### 步驟 1：部署基本 Rollout 和 Service

```bash
# 部署初始 Rollout 和 Service
kubectl apply -f https://raw.githubusercontent.com/argoproj/argo-rollouts/master/docs/getting-started/basic/rollout.yaml
kubectl apply -f https://raw.githubusercontent.com/argoproj/argo-rollouts/master/docs/getting-started/basic/service.yaml
```

#### 步驟 2：使用插件監控部署

```bash
# 監控 Rollout 部署進度
kubectl argo rollouts get rollout rollouts-demo --watch
```

**預期輸出**：
```
NAME                  NAMESPACE       REVISION   AGE     STRATEGY   STATUS        CONTAINERS
rollouts-demo         default         1          30s     Canary     Running       rollouts-demo
```

#### 步驟 3：更新 Rollout（灰度發布測試）

```bash
# 使用插件更新為 "yellow" 版本
kubectl argo rollouts set image rollouts-demo \
  rollouts-demo=argoproj/rollouts-demo:yellow
```

#### 步驟 4：監控更新進程

```bash
# 監控更新進度直到進入 paused 狀態
kubectl argo rollouts get rollout rollouts-demo --watch
```

**預期行為**：
- 控制器會按照 Rollout 的更新策略逐步進程
- 本例設定 20% 的流量權重到 canary，並無限期暫停直到用戶採取行動
- 更新影像後，監控 Rollout 直到進入 paused 狀態

#### 步驟 5：手動提升（Promote）

```bash
# 手動將 Rollout 提升到下一階段
kubectl argo rollouts promote rollouts-demo
```

**預期結果**：
- Rollout 將繼續執行剩餘步驟
- 剩餘步驟是自動化的，Rollout 最終會完成所有步驟直到完全過渡到新版本

#### 步驟 6：驗證最終狀態

```bash
# 監控直到完成所有步驟
kubectl argo rollouts get rollout rollouts-demo --watch
```

**預期輸出**：
```
NAME                  NAMESPACE       REVISION   AGE     STRATEGY   STATUS    CONTAINERS
rollouts-demo         default         2          10m     Canary     Healthy   rollouts-demo
```

### 3.4 中止測試（Aborting）

#### 步驟 1：部署新版本並等待進入 paused 狀態

```bash
# 部署 "red" 版本
kubectl argo rollouts set image rollouts-demo \
  rollouts-demo=argoproj/rollouts-demo:red
```

#### 步驟 2：中止更新

```bash
# 手動中止 Rollout
kubectl argo rollouts abort rollouts-demo
```

**預期行為**：
- 控制器將擴展 "stable" 版本的 ReplicaSet（在本例中為 yellow 影像）
- 縮小任何其他版本
- 雖然 stable 版本可能正在運行且健康，但整體 Rollout 仍被視為 `Degraded`，因為期望的版本（red 影像）不是實際運行的版本

#### 步驟 3：恢復到健康狀態

```bash
# 將期望狀態重新設定為上一個 stable 版本
kubectl argo rollouts set image rollouts-demo \
  rollouts-demo=argoproj/rollouts-demo:yellow
```

**預期結果**：
- Rollout 立即變成 Healthy
- 沒有關於新 ReplicaSet 被建立的活動

### 3.5 驗證指標收集

```bash
# 查看 Rollout 的詳細資訊，包括指標
kubectl argo rollouts get rollout rollouts-demo -o wide

# 預期輸出包含
# METRICS    ANALYSIS   AGE
# 10m        -          10m
```

### 3.6 驗證流量分發

#### 基本 Kubernetes Service 測試（僅用於驗證）

```bash
# 查看 Pod 狀態
kubectl get pods -l app=rollouts-demo

# 預期看到多個 Pod，每個運行不同版本
```

**注意**：基本範例使用標準 Kubernetes Service 網路（即 kube-proxy）實現大致的 canary 權重，基於新舊 replica 數目的最接近比例。此 Rollout 的限制是只能實現最小 20% 的 canary 權重，透過將 5 個 Pod 中的 1 個擴展為運行新版本來實現。

若要實現更精細的 canary，需要 ingress 控制器或服務網格。

## 4. 最佳實踐

### 4.1 部署策略建議

1. **生產環境建議使用流量路由整合**：
   - Istio
   - NGINX Ingress
   - ALB Ingress
   - Service Mesh Interface (SMI)

2. **Canary 步驟設計**：
   - 從低流量開始（如 10%）
   - 在每個階段設置暫停時間進行監控
   - 逐步增加流量（10% → 25% → 50% → 75% → 100%）

3. **監控與分析**：
   - 設置適當的 AnalysisRun 來驗證關鍵指標
   - 使用 Prometheus、Datadog、New Relic 等指標提供者
   - 設置自動化回滾閾值

### 4.2 故障恢復策略

1. **自動化回滾**：
   - 配置 AnalysisRun 失敗時自動回滾
   - 設置合理的時間間隔避免誤觸發

2. **手動介入**：
   - 在關鍵節點設置 pause 步驟等待手動確認
   - 保留 abort 命令用於緊急情況

### 4.3 監控建議

1. **指標監控**：
   - 應用層指標（回應時間、錯誤率、吞吐量）
   - 業務指標（訂單數量、用戶活躍度等）

2. **告警設置**：
   - 部署失敗告警
   - 指標異常告警
   - 部署時間過長告警

## 5. 故障排除

### 5.1 常見問題

#### 問題 1：Controller 無法啟動

**症狀**：Controller Pod 處於 Pending 或 CrashLoopBackOff 狀態

**解決方案**：
```bash
# 查看 Pod 事件
kubectl describe pod -n argo-rollouts | grep -A 20 Events

# 檢查 RBAC 權限
kubectl get clusterrolebinding -n argo-rollouts

# 檢查 CRD 是否正確安裝
kubectl get crd | grep rollouts
```

#### 問題 2：kubectl 插件無法使用

**症狀**：`command not found: kubectl argo`

**解決方案**：
```bash
# 檢查插件是否在 PATH 中
which kubectl-argo-rollouts

# 檢查版本
kubectl argo rollouts version

# 如果問題仍然存在，重新安裝
# 參考安裝章節 2.3
```

#### 問題 3：流量無法正確分發

**症狀**：所有請求都路由到同一個版本

**解決方案**：
- 確保使用 ingress 控制器或服務網格
- 檢查服務配置是否正確指向 Rollout
- 驗證 trafficWeight 設置

### 5.2 資源檢查清單

```bash
# 檢查控制器健康狀態
kubectl get pods -n argo-rollouts

# 檢查控制器日志
kubectl logs -n argo-rollouts deployment/argo-rollouts-controller-manager

# 檢查 Rollout 狀態
kubectl argo rollouts get rollouts

# 檢查相關資源
kubectl get replicaSets,analysisRuns,experiments
```

## 6. 參考文獻

- [Argo Rollouts 官方文檔](https://argo-rollouts.readthedocs.io/en/stable/)
- [Argo Rollouts GitHub 倉庫](https://github.com/argoproj/argo-rollouts)
- [Argo Rollouts 範例應用](https://github.com/argoproj/rollouts-demo)
- [Kubernetes 部署策略](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Argo Rollouts 社群](https://argoproj.github.io/community/join-slack)

## 7. 更新日誌

### 7.1 升級 Argo Rollouts

Argo Rollouts 是一個 Kubernetes 控制器，不持有任何外部狀態。它只在實際部署發生時才活躍。

升級步驟：
1. 嘗試找到沒有部署發生的時間段
2. 刪除先前版本的控制器並套用/安裝新版本
3. 當新的 Rollout 發生時，新的控制器將被激活

如果部署正在進行時您升級控制器，則不應有任何停機時間。當前的 Rollout 將被暫停，一旦新控制器變得活躍，它將恢復所有正在進行的部署。

### 7.2 支援的版本

請檢查 [e2e 測試文件](https://github.com/argoproj/argo-rollouts/blob/master/.github/workflows/testing.yaml) 以查看 Kubernetes 版本正在進行完全測試。您可以切換到不同的標籤以查看對應版本測試的 Kubernetes 版本。

## 8. 附錄

### 8.1 快速命令參考

| 命令 | 說明 |
|------|------|
| `kubectl argo rollouts get rollout <name> -w` | 監控 Rollout 狀態 |
| `kubectl argo rollouts promote <name>` | 手動提升 Rollout |
| `kubectl argo rollouts abort <name>` | 中止 Rollout |
| `kubectl argo rollouts set image <name> <image>=<version>` | 更新影像版本 |
| `kubectl argo rollouts notifications template create <name>` | 建立通知模板 |

### 8.2 常用配置文件範例

#### Canary 部署範例

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: myapp
spec:
  replicas: 10
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myapp:latest
  strategy:
    canary:
      steps:
      - setWeight: 20
      - pause: {duration: 3m}
      - setWeight: 50
      - pause: {duration: 5m}
      - setWeight: 100
```

#### 藍綠部署範例

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: myapp
spec:
  replicas: 10
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myapp:latest
  trafficRouting:
    type: Istio
```

**報告編寫者**: AI Assistant  
**審核狀態**: 待審核  
**最後更新**: 2026-12-12
