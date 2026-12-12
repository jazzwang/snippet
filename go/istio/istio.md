# Istio 技術報告：Github Codespace 搭配 k3s 與 Docker 測試沙盒

**撰寫日期：** 2026-12-12  
**版本：** 1.0  
**適用環境：** GitHub Codespace + k3s + Docker

## 摘要

本報告提供在 GitHub Codespace 環境下使用 k3s 與 Docker 搭建 Istio 測試沙盒的完整步驟，包含安裝、測試與驗證流程。報告優先推薦使用 GitHub Codespace 搭配 k3s（透過 k3d 或本地 k3s），提供輕量級開發環境與完整的 Istio 功能驗證能力。

## 目錄

1. [環境評估與選擇](#1-環境評估與選擇)
2. [前置條件](#2-前置條件)
3. [方法一：Github Codespace + k3d（推薦）](#3-方法一-github-codespace--k3d推薦)
4. [方法二：Github Codespace + 本地 k3s](#4-方法二-github-codespace--本地-k3s)
5. [方法三：Docker Desktop 本地開發](#5-方法三-docker-desktop-本地開發)
6. [Istio 安裝（以 k3d 為例）](#6-istio-安裝以-k3d-為例)
7. [測試與驗證](#7-測試與驗證)
8. [故障排除](#8-故障排除)
9. [參考資源](#9-參考資源)

## 1. 環境評估與選擇

### 1.1 環境選項比較

| 環境 | 優點 | 缺點 | 適用場景 |
|------|------|------|----------|
| **GitHub Codespace + k3d** | 輕量、隔離、可版本化 | 需額外安裝 k3d | 推薦：CI/CD、團隊協作 |
| **GitHub Codespace + k3s** | 直接原生 k3s 安裝 | 需手動清理、資源較低 | 開發測試、快速驗證 |
| **Docker Desktop** | 原生 Docker 支援、簡單 | 資源消耗較大 | 個人開發、學習 |

### 1.2 推薦配置

**推薦使用 GitHub Codespace + k3d** 的原因：

1. **完全隔離**：k3d 可隔離測試環境，不影響本地機
2. **版本控制**：可將環境配置版本化
3. **可重複性**：一鍵重置環境，保證測試一致性
4. **資源效率**：k3d 基於 k3s，資源消耗低

## 2. 前置條件

### 2.1 GitHub Codespace 設定

1. 在 GitHub 上建立或加入 Repositories
2. 開啟 Codespace 設定：`Settings > Codespaces > General`
3. 選擇作業系統：`Ubuntu 22.04` 或 `24.04`
4. 分配資源（建議）：
   - CPU：2+ 核心
   - RAM：4GB+
   - 儲存空間：20GB+

### 2.2 必要工具

```bash
# 檢查 kubectl（Codespace 預設安裝）
kubectl version --client

# 檢查 git（Codespace 預設安裝）
git --version
```

## 3. 方法一：Github Codespace + k3d（推薦）

### 3.1 建立 k3d 集群

```bash
# 1. 安裝 k3d（一鍵安裝）
curl -sfL https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# 2. 建立 k3d 集群（禁用預設 Traefik）
# 說明：
#   --agents 2：設定 2 個 Docker agent 以分散負載
#   --k3s-arg：傳遞參數給 k3s，禁用內建 Traefik
#   -p：設定端口映射（9080->80, 9443->443）
#   --api-port：設定 API 端口
k3d cluster create --agents 2 \
  --k3s-arg '--disable=traefik@server:*' \
  -p '9080:80@loadbalancer' \
  -p '9443:443@loadbalancer' \
  --api-port 6550

# 3. 設定 kubectl 使用 k3d 集群
export KUBECONFIG=$(k3d config get remote --cluster your-cluster-name)

# 驗證集群狀態
kubectl cluster-info
kubectl get nodes
```

### 3.2 驗證 k3d 集群

```bash
# 檢查節點狀態
kubectl get nodes

# 預期輸出：
# NAME              STATUS   ROLES           AGE    VERSION
# k3d-default-0    Ready    <none>          30s    v1.x.x
# k3d-default-1    Ready    <none>          30s    v1.x.x
```

## 4. 方法二：Github Codespace + 本地 k3s

### 4.1 安裝 k3s

```bash
# 1. 安裝 k3s（禁用 Traefik）
curl -sfL https://get.k3s.io | sh -s - --disable traefik

# 2. 設定環境變數
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
sudo chmod 644 /etc/rancher/k3s/k3s.yaml

# 3. 驗證安裝
kubectl cluster-info
kubectl get nodes
```

### 4.2 使用 k3s 集群

```bash
# 檢查節點
kubectl get nodes

# 檢查集群資訊
kubectl cluster-info
```

## 5. 方法三：Docker Desktop 本地開發

### 5.1 安裝 Docker Desktop

```bash
# Windows
# 下載：https://www.docker.com/products/docker-desktop
# Mac
# 下載：https://www.docker.com/products/docker-desktop

# 啟動 Docker Desktop
# 驗證
docker --version
```

### 5.2 建立 k3d 集群

```bash
# k3d 會自動使用 Docker Desktop
k3d cluster create --agents 2 \
  --k3s-arg '--disable=traefik@server:*' \
  -p '9080:80@loadbalancer' \
  -p '9443:443@loadbalancer'
```

## 6. Istio 安裝（以 k3d 為例）

### 6.1 下載與安裝 istioctl

```bash
# 1. 下載 istioctl
curl -L https://istio.io/downloadIstioctl | sh -

# 2. 進入安裝目錄
cd istio-1.x.x

# 3. 加入 PATH
export PATH=$PWD/bin:$PATH

# 4. 預檢查
istioctl x precheck

# 5. 驗證檢查結果
istioctl x precheck
```

### 6.2 選擇配置檔案

Istio 提供以下內建配置檔案：

| 配置檔案 | 說明 | 資源需求 | 推薦場景 |
|----------|------|----------|----------|
| **minimal** | 最小功能集 | 低（<4GB RAM） | 低資源環境、快速測試 |
| **default** | 預設生產環境 | 中等 | 生產環境、完整功能 |
| **demo** | 完整功能 | 高 | 開發測試、完整功能驗證 |

**對於 k3d/k3s 環境，建議使用 `minimal` 配置。**

### 6.3 安裝 Istio（minimal 模式）

```bash
# 1. 安裝 Istio base（CRDs）
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/istio-base.yaml

# 2. 安裝 Istiod（控制平面）
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/istiod.yaml

# 3. 安裝 Ingress Gateway
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/ingress-gateway.yaml

# 或使用 Helm（推薦）
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update

# 安裝 Istio base
helm install istio-base istio/base -n istio-system --create-namespace

# 安裝 Istiod（minimal 配置）
helm install istiod istio/istiod -n istio-system \
  --set profile=minimal \
  --wait

# 安裝 Ingress Gateway
helm install istio-ingress istio/gateway -n istio-system
```

### 6.4 Ambient 模式安裝（可選）

如需使用 Istio Ambient 模式，需要安裝 CNI 插件：

```bash
# 1. 安裝 Istio CNI（k3d 平台設定）
helm install istio-cni istio/cni -n istio-system \
  --set profile=ambient \
  --set global.platform=k3d \
  --wait

# 或使用 Istioctl
istioctl install --set profile=ambient \
  --set global.platform=k3d \
  -y
```

### 6.5 啟用側車注入

```bash
# 標記命名空間啟用側車注入
kubectl label namespace default istio-injection=enabled

# 驗證注入
kubectl get pods -n default -o wide
```

## 7. 測試與驗證

### 7.1 基本驗證

```bash
# 1. 檢查 Istio 組件狀態
kubectl get pods -n istio-system

# 預期輸出：
# NAME                    READY   STATUS    RESTARTS   AGE
# istiod-<hash>           1/1     Running   0          5m
# istio-ingress-<hash>    1/1     Running   0          5m

# 2. 檢查服務網關
kubectl get svc -n istio-system

# 3. 檢查 CRDs 是否安裝
kubectl get crd | grep istio.io

# 4. 驗證注入設定
kubectl get namespace default -o yaml | grep istio-injection
```

### 7.2 部署測試應用程式

#### 7.2.1 使用官方 BookInfo 示例

```bash
# 部署 BookInfo 應用
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/bookinfo/platform/kube/bookinfo.yaml

# 檢查部署
kubectl get pods -n bookinfo

# 預期輸出：
# NAME                 READY   STATUS    RESTARTS   AGE
# productpage-<hash>   1/1     Running   0          30s
# ratings-<hash>       1/1     Running   0          30s
# reviews-<hash>       1/1     Running   0          30s
# cart-<hash>          1/1     Running   0          30s
```

#### 7.2.2 使用 Minikube 示例（可選）

```bash
# 部署 Minikube 示例
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/minikube/kube/kube.yaml
```

### 7.3 訪問應用

```bash
# 方式 1：使用 Ingress Gateway（推薦）
# 透過端口 9080 訪問
curl http://localhost:9080/productpage

# 方式 2：直接訪問 Service
kubectl port-forward svc/productpage -n bookinfo 8080:9080
curl http://localhost:8080/
```

### 7.4 驗證 Istio 功能

#### 7.4.1 檢查 Envoy 代理

```bash
# 進入 Ingress Gateway Pod
kubectl exec -it istio-ingress-<hash> -n istio-system -- /bin/bash

# 檢查 Envoy 代理狀態
envoy list

# 退出
exit
```

#### 7.4.2 檢查流量追蹤（如果啟用）

```bash
# 查看追蹤日誌
kubectl logs -l app=ratings -n bookinfo | grep envoy

# 或使用 Kiali（如果安裝）
# 開啟 Kiali Dashboard
kubectl port-forward svc/kiali -n istio-system 20001:20001
# 訪問：http://localhost:20001
```

#### 7.4.3 驗證側車注入

```bash
# 查看 Pod 詳情
kubectl get pod productpage-<hash> -n bookinfo -o wide

# 應該看到附加的 sidecar 容器
# CONTAINER NAME         READY   STATUS    RESTARTS   AGE
# productpage            1/1     Running   0          2m
# istio-proxy            1/1     Running   0          2m
```

### 7.5 健康檢查清單

| 檢查項目 | 命令 | 預期結果 |
|----------|------|----------|
| Istiod 運行 | `kubectl get pods -n istio-system` | Running |
| Ingress Gateway 運行 | `kubectl get pods -n istio-system` | Running |
| 應用部署成功 | `kubectl get pods -n bookinfo` | Running |
| 側車注入生效 | `kubectl get pod <name> -o yaml` | 有 istio-proxy |
| 應用可訪問 | `curl http://localhost:9080/productpage` | HTTP 200 |
| Envoy 代理運行 | `kubectl exec <pod> -- envoy list` | 正常輸出 |

## 8. 故障排除

### 8.1 常見問題與解決方案

#### 問題 1：端口 80/443 衝突

**症狀：** Pod 無法啟動，報錯端口佔用

**原因：** k3s 預設內建 Traefik

**解決方案：**
```bash
# 方法 1：安裝時禁用
curl -sfL https://get.k3s.io | sh -s - --disable traefik

# 方法 2：移除現存 Traefik
sudo rm -rf /var/lib/rancher/k3s/server/manifests/traefik.yaml
helm uninstall traefik traefik-crd -n kube-system
systemctl restart k3s
```

#### 問題 2：Pod 無法調度（CNI 路徑問題）

**症狀：** Pod 狀態為 Pending

**原因：** k3s 使用非標準 CNI 路徑

**解決方案：**
```bash
# 檢查 CNI 路徑
ls /var/lib/rancher/k3s/server/manifests/
ls /opt/cni/bin/

# 使用 correct CNI 配置
helm install istio-cni istio/cni -n istio-system \
  --set profile=ambient \
  --set global.platform=k3s \
  --wait
```

#### 問題 3：Istio CNI 插件未找到

**症狀：** CNI Pod 無法啟動

**原因：** CNI 路徑配置不正確

**解決方案：**
```bash
# 檢查 Istio CNI 部署
kubectl get pods -n istio-system -l istio=cni

# 查看日誌
kubectl logs -n istio-system <cni-pod-name>

# 手動指定 CNI 路徑
helm install istio-cni istio/cni -n istio-system \
  --set profile=ambient \
  --set cniConfDir=/etc/cni/net.d \
  --set cniBinDir=/opt/cni/bin \
  --wait
```

#### 問題 4：資源不足

**症狀：** Istio 組件無法啟動

**原因：** k3s 資源限制過低

**解決方案：**
```bash
# 1. 使用 minimal 配置檔案
istioctl install --set profile=minimal -y

# 2. 增加 k3s 資源限制（rancher/k3s 設定）
# 編輯 /etc/rancher/k3s/config.yaml
[
  "default-runtime",
  --disable-traefik@server:*
]
```

#### 問題 5：kubectl 無法訪問集群

**症狀：** kubectl 報錯無法連接集群

**解決方案：**
```bash
# 設定 KUBECONFIG
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
sudo chmod 644 /etc/rancher/k3s/k3s.yaml

# 或對於 k3d
export KUBECONFIG=$(k3d config get remote --cluster your-cluster-name)
```

### 8.2 環境重置

```bash
# 完全重置環境
# 方法 1：刪除 k3d 集群
k3d cluster delete your-cluster-name

# 方法 2：刪除所有 Istio 資源
kubectl delete namespace istio-system
kubectl delete namespace bookinfo

# 方法 3：使用 k3d 的 reset 功能
k3d cluster delete --volumes your-cluster-name
```

## 9. 參考資源

### 9.1 官方文檔

- **Istio 官方安裝文檔**：https://istio.io/latest/docs/setup/install/
- **Istio Platform Setup**：https://istio.io/latest/docs/setup/platform-setup/
- **Istio k3d Platform Setup**：https://istio.io/latest/docs/setup/platform-setup/k3d/
- **Istio Install with Istioctl**：https://istio.io/latest/docs/setup/install/istioctl/
- **Istio Install with Helm**：https://istio.io/latest/docs/setup/install/helm/
- **Istio Ambient 模式**：https://istio.io/latest/docs/ambient/
- **Istio Ambient Platform Prerequisites**：https://istio.io/latest/docs/ambient/install/platform-prerequisites/

### 9.2 k3s 相關文檔

- **k3s 官方文檔**：https://docs.k3s.io/
- **k3s 資源配置**：https://docs.k3s.io/reference/resource-profiling
- **k3s 網絡配置**：https://docs.k3s.io/networking/basic-network-options

### 9.3 k3d 相關文檔

- **k3d 官方文檔**：https://k3d.io/
- **k3d GitHub**：https://github.com/k3d-io/k3d

### 9.4 社區資源

- **Rancher Istio 整合**：https://ranchermanager.docs.rancher.com/integrations-in-rancher/istio/
- **Kubevious Istio 配置**：https://kubevious.io/istio/

## 附錄 A：快速開始腳本

### A.1 完整安裝腳本（k3d + minimal）

```bash
#!/bin/bash
set -e

# 變數設定
CLUSTER_NAME="istio-dev"
NAMESPACE="istio-system"

# 1. 建立 k3d 集群
echo "建立 k3d 集群..."
k3d cluster create --agents 2 \
  --k3s-arg '--disable=traefik@server:*' \
  -p '9080:80@loadbalancer' \
  -p '9443:443@loadbalancer' \
  --api-port 6550 --wait

# 2. 設定 kubectl
export KUBECONFIG=$(k3d config get remote --cluster $CLUSTER_NAME)

# 3. 建立命名空間
kubectl create namespace $NAMESPACE

# 4. 安裝 Istio（minimal 模式）
echo "安裝 Istio..."
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update

helm install istio-base istio/base -n $NAMESPACE --create-namespace
helm install istiod istio/istiod -n $NAMESPACE --set profile=minimal --wait

# 5. 安裝 Ingress Gateway
helm install istio-ingress istio/gateway -n $NAMESPACE

# 6. 標記命名空間啟用注入
kubectl label namespace default istio-injection=enabled

# 7. 驗證安裝
echo "驗證安裝..."
kubectl get pods -n $NAMESPACE
kubectl get svc -n $NAMESPACE

# 8. 部署 BookInfo 示例
echo "部署 BookInfo 示例..."
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/bookinfo/platform/kube/bookinfo.yaml

# 等待部署完成
sleep 30

# 9. 驗證應用
echo "訪問應用..."
curl http://localhost:9080/productpage

echo "安裝完成！"
echo "訪問應用：http://localhost:9080/productpage"
```

### A.2 環境重置腳本

```bash
#!/bin/bash
set -e

CLUSTER_NAME="istio-dev"

echo "重置環境..."

# 刪除 Istio 命名空間
kubectl delete namespace istio-system
kubectl delete namespace default --ignore-not-found

# 刪除 BookInfo 命名空間
kubectl delete namespace bookinfo --ignore-not-found

# 刪除 k3d 集群
k3d cluster delete $CLUSTER_NAME

echo "環境重置完成！"
```

## 作者與版本歷史

| 版本 | 日期 | 作者 | 變更說明 |
|------|------|------|----------|
| 1.0 | 2026-12-12 | 技術團隊 | 初版撰寫 |

*本報告基於 Istio 官方文檔與社區最佳實踐編寫，實際環境可能因版本差異而有所不同。*
*請務必參考 [Istio 官方文檔](https://istio.io/latest/docs/) 獲取最新資訊。*
