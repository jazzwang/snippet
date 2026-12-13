# K3D 技術報告

**日期:** 2026-12-13

**版本:** 5.9.0 (參考官方最新版本)

## 一、K3D 簡介

K3D 是一個輕量級的工具，用於在 Docker 容器中運行 K3s（Rancher Lab 的最小 Kubernetes 發行版）。K3D 讓使用者能夠輕鬆地在 Docker 中建立單節點或多節點的 K3s 集群，適用於本地開發 Kubernetes 應用。

### 主要特色

- **超輕量級**：K3s 砍掉了 Kubernetes 生產環境用不到的功能，記憶體佔用僅為 Minikube 的 1/4
- **多節點原生支援**：透過 `--agents` 參數即可快速建立多節點叢集
- **Docker 容器化**：每個 Node 都是一個 Docker container，啟動速度秒級
- **預設 Ingress Controller**：預設安裝 Traefik，無需額外設定即可使用 Ingress 限制
- **跨平台**：支援 Windows、macOS 和 Linux 系統

> **注意**：K3D 是一個社群驅動專案（community-driven project），但並非官方的 Rancher（SUSE）產品。

## 二、系統需求

### 基本需求

- **Docker**：必須安裝 Docker 才能使用 K3D
- **Docker 版本要求**：K3D v5.x.x 需要至少 Docker v20.10.5（runc >= v1.0.0-rc93）
- **Kubectl**：用於操作 Kubernetes 叢集

### 最低系統需求（K3s）

- Linux 3.10
- 512MB RAM (server)
- 75MB RAM (node)
- 200MB 記憶體範圍

## 三、安裝步驟

### 方法一：使用官方安裝腳本（推薦）

#### Linux / macOS

```bash
# 安裝最新版
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# 安裝指定版本（例如 v5.4.6）
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | TAG=v5.4.6 bash
```

#### Windows

```powershell
# 下載 Windows 版 zip 檔案
# 前往 https://github.com/k3d-io/k3d/releases
# 下載 k3d-windows-amd64.zip

# 解壓縮到 System32 目錄
# C:\Windows\System32\

# 驗證安裝
k3d version
```

### 方法二：使用包管理器

#### macOS（Homebrew）

```bash
brew install k3d
```

#### Linux

```bash
# Ubuntu / Debian
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# 或直接下載 tarball
curl -L https://github.com/k3d-io/k3d/releases/download/v5.9.0/k3d-v5.9.0-linux-amd64.tar.gz | tar xz
sudo mv k3d /usr/local/bin/
```

### 方法三：Windows（手動安裝）

1. 前往 [K3D 官方 Releases](https://github.com/k3d-io/k3d/releases)
2. 下載 `k3d-windows-amd64.zip`
3. 解壓縮到 `C:\Windows\System32\`
4. 開啟 PowerShell，執行：

```powershell
k3d version
```

## 四、測試與驗證步驟

### 步驟 1：驗證安裝

```bash
# 檢查 K3D 版本
k3d version

# 檢查 K3s 版本（K3D 內部使用的）
k3d cluster list
```

### 步驟 2：建立基本叢集

```bash
# 建立單節點叢集（1 個 master）
k3d cluster create mycluster

# 建立多節點叢集（1 個 master + 2 個 worker agents）
k3d cluster create mycluster --agents 2

# 建立叢集並指定端口映射
k3d cluster create mycluster \
  --agents 2 \
  -p '8082:80@loadbalancer' \
  -p '8443:443@loadbalancer'
```

**參數說明：**

- `--agents <數>`：指定 worker 節點數量
- `-p 'PORT_HOST:PORT_CONTAINER@NODE'`：端口映射，例如 `8082:80@loadbalancer` 表示將主機的 8082 端口映射到負載平衡器節點的 80 端口

### 步驟 3：驗證叢集狀態

```bash
# 列出所有叢集
k3d cluster list

# 查看叢集詳細資訊
k3d cluster info mycluster

# 使用 kubectl 驗證節點狀態
kubectl get nodes

# 預期輸出應類似：
# NAME              STATUS   ROLES           AGE    VERSION
# mycluster-server  Ready    control-plane   5m     v1.25.0
# mycluster-agent-0 Ready    worker          4m     v1.25.0
# mycluster-agent-1 Ready    worker          4m     v1.25.0
```

### 步驟 4：部署測試應用

#### 方法 A：部署 NGINX 測試

```bash
# 部署 NGINX Deployment
kubectl create deployment nginx-test \
  --image=nginx:1.21 \
  --port=80

# 暴露為 Service
kubectl expose deployment nginx-test \
  --type=NodePort \
  --port=80 \
  --name=nginx-svc

# 查看 Deployment 狀態
kubectl get deployment

# 查看 Service
kubectl get svc
```

#### 方法 B：使用 Traefik Ingress（預設）

```bash
# 建立 Ingress
kubectl create ingress nginx-ingress \
  --host=nginx.test.local \
  --path=/ \
  --backend=nginx-test

# 驗證 Ingress 已建立
kubectl get ingress
```

### 步驟 5：測試應用可訪問性

```bash
# 使用 curl 測試（根據端口映射調整端口號）
curl http://localhost:8082

# 或使用瀏覽器訪問
# http://localhost:8082

# 查看應用日誌
kubectl logs deployment/nginx-test
```

### 步驟 6：完整生命週期測試

```bash
# 刪除舊叢集
k3d cluster delete mycluster

# 建立新叢集（可指定版本）
k3d cluster create mycluster \
  --agents 2 \
  --k3s-version v1.25.0

# 部署應用
kubectl create deployment myapp --image=myapp:latest --port=80
kubectl expose deployment myapp --type=NodePort --port=80

# 驗證
kubectl get nodes
kubectl get pods
curl http://localhost:8082

# 刪除叢集
k3d cluster delete mycluster
```

## 五、常用指令速查

### 叢集管理

```bash
# 建立叢集
k3d cluster create mycluster --agents 2

# 刪除叢集
k3d cluster delete mycluster

# 列出所有叢集
k3d cluster list

# 查看叢集詳細資訊
k3d cluster info mycluster

# 暫停/恢復叢集
k3d cluster pause mycluster
k3d cluster resume mycluster

# 重置叢集
k3d cluster reset mycluster
```

### 端口映射

```bash
# 建立時指定端口
k3d cluster create mycluster -p '8080:80@loadbalancer'

# 修改現有叢集端口
k3d cluster edit mycluster -p '8081:80@loadbalancer'
```

### 節點管理

```bash
# 查看節點
kubectl get nodes

# 查看節點詳細資訊
kubectl describe node mycluster-server

# 查看節點事件
kubectl get events --sort-by=.lastTimestamp
```

## 六、最佳實踐

### 1. 叢集命名規範

```bash
# 使用有意義的名字
k3d cluster create dev-cluster
k3d cluster create prod-cluster
k3d cluster create staging-cluster
```

### 2. 多叢集隔離

```bash
# 建立多個獨立叢集
k3d cluster create dev-cluster --agents 2
k3d cluster create test-cluster --agents 2

# 切換叢集（k3d 自動管理 kubeconfig）
```

### 3. 使用 Kubeconfig 環境變數

```bash
# 在腳本中使用特定 Kubeconfig
export KUBECONFIG=~/.kube/config:~/.kube/k3d/mycluster.yaml

# 刪除環境變數後回到預設
unset KUBECONFIG
```

### 4. 資源限制

```bash
# 為叢集設定資源限制（透過 k3s 參數）
k3d cluster create mycluster \
  --agents 2 \
  --k3s-arg --default-node-ndc='cpu=500m,memory=512Mi'
```

## 七、故障排除

### 問題 1：Docker 版本過低

```bash
# 檢查 Docker 版本
docker version

# 如果版本過低，升級 Docker
# 參考：https://docs.docker.com/engine/install/
```

### 問題 2：端口被佔用

```bash
# 查看端口使用情况
netstat -an | grep <PORT>

# 刪除佔用端口的進程
# 或在建立叢集時使用不同端口
k3d cluster create mycluster -p '8083:80@loadbalancer'
```

### 問題 3：K3D 無法啟動

```bash
# 檢查 Docker 是否運行
docker ps

# 檢查 Docker 網路
docker network ls

# 重新安裝 K3D
k3d cluster delete mycluster
rm -rf ~/.local/share/k3d
k3d cluster create mycluster
```

### 問題 4：kubectl 命令失敗

```bash
# 驗證 Kubeconfig 是否存在
ls -la ~/.kube/config

# 檢查 Kubeconfig 內容
cat ~/.kube/config

# 重新加載 Kubeconfig
k3d cluster list
```

## 八、進階功能

### 1. 鏡像替換（用於網路環境）

```yaml
# k3d.yaml 配置檔案
apiVersion: k3d.io/v1alpha5
kind: Simple
metadata:
  name: dev-cluster
servers: 1
agents: 2
kubeAPI:
  hostPort: "6449"
ports:
  - port: 8085:80
    nodeFilters:
      - loadbalancer
  - port: 8087:30080
    nodeFilters:
      - loadbalancer
  - port: 8443:443
    nodeFilters:
      - loadbalancer
image:
  repo: gcr.io/gke-release
  tag: v1.25.0
endpoints:
  gcr.io:
    - https://gcr.m.daocloud.io
  k8s.gcr.io:
    - https://k8s-gcr.m.daocloud.io
```

```bash
# 使用 k3d import 載入配置
k3d import k3d.yaml
```

### 2. 使用 Simple API（YAML 定義）

```bash
# 建立 Simple 類型叢集
k3d cluster create mycluster --servers 1 --agents 2
```

### 3. 多叢集管理

```bash
# 建立多個叢集
k3d cluster create cluster-1
k3d cluster create cluster-2
k3d cluster create cluster-3

# 查看所有叢集
k3d cluster list
```

## 九、參考資源

- **官方 GitHub**：https://github.com/k3d-io/k3d
- **官方文檔**：https://k3d.io/
- **官方 Releases**：https://github.com/k3d-io/k3d/releases
- **K3D vs Minikube 比較**：https://yanchen.app/blog/k8s/k3d-vs-minikube-local-setup/
- **K3D 入門教學**：https://erhwenkuo.github.io/kubernetes/04-tutorials/hello-k3d/

## 十、附錄：測試腳本範例

### 基本驗證腳本

```bash
#!/bin/bash

set -e

CLUSTER_NAME="test-cluster"

echo "=== K3D 安裝驗證測試 ==="

# 1. 檢查 K3D 安裝
echo "1. 檢查 K3D 版本..."
k3d version

# 2. 檢查 Docker
echo "2. 檢查 Docker..."
docker version

# 3. 檢查 Kubectl
echo "3. 檢查 Kubectl..."
kubectl version --client

# 4. 建立叢集
echo "4. 建立叢集..."
k3d cluster create $CLUSTER_NAME --agents 2

# 5. 驗證叢集
echo "5. 驗證叢集狀態..."
kubectl get nodes

# 6. 部署測試應用
echo "6. 部署 NGINX 測試應用..."
kubectl create deployment nginx-test --image=nginx:1.21 --port=80
kubectl expose deployment nginx-test --type=NodePort --port=80 --name=nginx-svc

# 7. 驗證應用
echo "7. 驗證應用..."
kubectl get pods
kubectl get svc

# 8. 測試訪問
echo "8. 測試訪問應用..."
curl http://localhost:8082

# 9. 刪除叢集
echo "9. 清理..."
k3d cluster delete $CLUSTER_NAME

echo "=== 測試完成 ==="
```

**報告結束**
