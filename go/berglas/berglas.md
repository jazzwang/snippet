# Berglas 技術報告

**日期**: 2026-12-25  
**來源**: [GoogleCloudPlatform/berglas](https://github.com/GoogleCloudPlatform/berglas)  
**授權**: Apache 2.0

---

## 簡介

Berglas 是 Google 維護的開源 CLI 工具和 Go 語言庫，用於在 Google Cloud Platform (GCP) 上儲存和取回機密資料。機密資料使用 [Cloud KMS](https://cloud.google.com/kms) 加密並儲存在 [Cloud Storage](https://cloud.google.com/storage) 中，同時也提供與 [Secret Manager](https://cloud.google.com/secret-manager) 的協同層。

**注意**: Berglas 不是 Google 官方支持的產品。

### 主要功能

- 作為 **CLI 工具**: 自動化在 GCP 上加密、解密和儲存資料的過程
- 作為 **Go 語言庫**: 自動化將機密資料納入各種 GCP 執行環境
- 支援兩種儲存方式:
  - Secret Manager 儲存 (現代方式)
  - Cloud Storage + Cloud KMS 儲存 (傳統方式)

---

## 安裝步驟

### 前置需求

1. **安裝 Cloud SDK**

   請安裝作業系統對應的 [Cloud SDK](https://cloud.google.com/sdk)。
   
   或者，您可以從 [Cloud Shell](https://cloud.google.com/shell) 執行這些指令，該環境已預先安裝 SDK 和許多流行工具。

   如果要在本地機器執行，還需要 **Default Application Credentials**：

   ```bash
   gcloud auth application-default login
   ```

   這將開啟瀏覽器並提示您進行 Google 帳號登入。
   
   > 在無頭設備（headless devices）上，您需要建立服務帳號。更多資訊請參閱 [Authentication](#authentication) 章節。

2. **設定專案 ID 環境變數**

   ```bash
   export PROJECT_ID=my-gcp-project-id
   ```

   > 請注意，這是專案 _ID_，而非專案 _名稱_ 或專案 _編號_。您可以執行 `gcloud projects list` 或在網頁介面中找到專案 ID。

---

### 安裝 berglas 工具

選擇以下 **其中一種** 方法安裝 berglas CLI：

#### 方法一：預編譯二進制檔

從 GitHub Releases 頁面下載適用於您作業系統的最新版二進制檔：

```bash
# 以 Linux amd64 為例
wget https://github.com/GoogleCloudPlatform/berglas/releases/download/v2.0.9/berglas_2.0.9_linux_amd64.tar.gz
tar -xzf berglas_2.0.9_linux_amd64.tar.gz
sudo mv berglas /usr/local/bin/
```

更多版本可參閱 [Releases](https://github.com/GoogleCloudPlatform/berglas/releases)。

#### 方法二：使用官方 Docker Container

```bash
docker run -it us-docker.pkg.dev/berglas/berglas/berglas
```

> 注意：較舊的 Docker container image 在 Container Registry 和 Artifact Registry 上可用，但新版本不會在那裡發布。

#### 方法三：macOS 使用 Homebrew

```bash
brew install berglas
```

> 注意：有時 Homebrew formula 可能會落後數個版本。

#### 方法四：從原始碼安裝（需要 Go 環境）

```bash
go install github.com/GoogleCloudPlatform/berglas/v2@latest
```

---

## 測試步驟

### 啟動 berglas CLI

確認安裝成功：

```bash
berglas
```

預期輸出應包含 Berglas 的使用說明。

---

### 啟用必要服務

根據您選擇的儲存方式，啟用對應的 GCP 服務：

#### Secret Manager 儲存（推薦）

```bash
gcloud services enable --project $PROJECT_ID \
  secretmanager.googleapis.com
```

#### Cloud Storage 儲存

```bash
gcloud services enable --project $PROJECT_ID \
  cloudkms.googleapis.com \
  storage-api.googleapis.com \
  storage-component.googleapis.com
```

---

## 驗證步驟

### 方法一：使用 Secret Manager 儲存（現代方式）

#### 步驟 1：建立機密

```bash
berglas create sm://${PROJECT_ID}/foo my-secret-data
```

預期輸出：

```
Secret sm://my-gcp-project-id/foo created with 1 version
```

#### 步驟 2：存取機密資料

```bash
berglas access sm://${PROJECT_ID}/foo
```

預期輸出：

```
my-secret-data
```

#### 步驟 3：授予存取權限（可選）

```bash
berglas grant sm://${PROJECT_ID}/foo --member user:user@example.com
```

預期輸出：

```
Granted sm://my-gcp-project-id/foo to user:user@example.com
```

#### 步驟 4：執行帶有機密的子流程

```bash
berglas exec -- myapp --flag-a --flag-b
```

這將啟動 `myapp`，其環境變數已通過 berglas 解析並注入機密值。

---

### 方法二：使用 Cloud Storage + Cloud KMS 儲存（傳統方式）

#### 步驟 1：設定儲存桶名稱

```bash
export BUCKET_ID=my-secrets
```

> **重要**: 請只輸入名稱，不要包含 `gs://` 前綴。該儲存桶尚不存在！

#### 步驟 2：Bootstrap Berglas 環境

```bash
berglas bootstrap --project $PROJECT_ID --bucket $BUCKET_ID
```

此指令會建立新的 Cloud Storage 儲存桶並建立 Cloud KMS 金鑰用於加密資料。

> 您可以使用 `berglas bootstrap -h` 查看更多參數選項。

#### 步驟 3：自訂儲存桶位置（可選）

預設情況下，berglas 儲存桶會建立於多區域位置 `US`。要指定其他位置：

```bash
export BUCKET_LOCATION=europe-west1
berglas bootstrap \
  --project $PROJECT_ID \
  --bucket $BUCKET_ID \
  --bucket-location $BUCKET_LOCATION
```

#### 步驟 4：建立機密

```bash
berglas create ${BUCKET_ID}/foo my-secret-data \
  --key projects/${PROJECT_ID}/locations/global/keyRings/berglas/cryptoKeys/berglas-key
```

預期輸出：

```
Secret ${BUCKET_ID}/foo created with 1 version
```

#### 步驟 5：存取機密資料

```bash
berglas access ${BUCKET_ID}/foo
```

預期輸出：

```
my-secret-data
```

---

### 方法三：存取特定版本的機密

#### Secret Manager 儲存

```bash
berglas access sm://${PROJECT_ID}/foo#1
```

#### Cloud Storage 儲存

```bash
berglas access ${BUCKET_ID}/foo#1563925940580201
```

---

### 方法四：刪除機密

#### Secret Manager 儲存

```bash
berglas delete sm://${PROJECT_ID}/foo
```

#### Cloud Storage 儲存

```bash
berglas delete ${BUCKET_ID}/foo
```

---

## Go 語言庫使用

### 自動解析環境變數

```go
package main

import (
    "context"
    "fmt"
    "log"
    "os"

    "github.com/GoogleCloudPlatform/berglas/v2/pkg/berglas"
)

func main() {
    ctx := context.Background()

    // 解析環境變數並替換 berglas:// 參考為實際機密值
    if err := berglas.Replace(ctx); err != nil {
        log.Fatalf("failed to replace secrets: %v", err)
    }

    // 直接從標準環境變數存取機密
    dbPassword := os.Getenv("DATABASE_PASSWORD")
    fmt.Printf("Resolved secret value: %s\n", dbPassword)
}
```

### 手動解析特定機密

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/GoogleCloudPlatform/berglas/v2/pkg/berglas"
)

func main() {
    ctx := context.Background()

    // 直接解析機密 URI
    secretURI := "berglas://my-bucket/my-secret"
    plaintext, err := berglas.Resolve(ctx, secretURI)
    if err != nil {
        log.Fatalf("failed to resolve secret: %v", err)
    }

    fmt.Printf("Decrypted secret: %s\n", string(plaintext))
}
```

### 使用 auto 套件自動解析

```go
package main

import (
    _ "github.com/GoogleCloudPlatform/berglas/v2/pkg/auto"
)

// 匯入後，berglas 套件會自動：
// 1. 下載並解密環境中所有符合 Berglas 環境變數參考語法的機密
// 2. 以解密的機密替換環境變數值
```

---

## 參考語法

Berglas 支援兩種參考語法：

| 儲存方式 | 參考語法 | 說明 |
|---------|---------|------|
| Secret Manager | `sm://<PROJECT_ID>/<SECRET_NAME>` | 現代方式，推薦使用 |
| Cloud Storage | `berglas://<BUCKET_NAME>/<SECRET_NAME>` | 傳統方式 |

### 指定版本

```bash
# Secret Manager 版本
berglas access sm://${PROJECT_ID}/foo#1

# Cloud Storage 版本（使用時間戳）
berglas access ${BUCKET_ID}/foo#1563925940580201
```

---

## 認證（Authentication）

### 預設行為

Berglas 預設使用 Google Cloud Default Application Credentials。

如果已在本地安裝 [gcloud](https://cloud.google.com/sdk)，請確保已設定 application default credentials：

```bash
gcloud auth application-default login
```

### 在 GCP 服務上

在 GCP 服務（如 Cloud Build、Compute Engine 等）上，Berglas 將使用附加到該資源的服務帳號。

### 使用特定服務帳號

要使用特定服務帳號，請設定 `GOOGLE_APPLICATION_CREDENTIALS` 環境變數為金鑰 JSON 檔案的路徑：

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/my/credentials.json
```

---

## 授權（Authorization）

### Secret Manager 儲存

| 操作 | 所需角色 |
|-----|---------|
| 建立機密 | `roles/secretmanager.admin`（專案級） |
| 存取機密 | `roles/secretmanager.secretAccessor`（機密級） |
| 刪除機密 | `roles/secretmanager.admin`（專案級） |

### Cloud Storage 儲存

| 操作 | 所需角色 |
|-----|---------|
| 建立機密 | `roles/storage.objectCreator`（儲存桶級） |
| 存取機密 | `roles/storage.objectViewer`（儲存桶級） |
| 刪除機密 | `roles/storage.objectAdmin`（儲存桶級） |
| 加密 | `roles/cloudkms.cryptoKeyEncrypter`（Cloud KMS 金鑰級） |
| 解密 | `roles/cloudkms.cryptoKeyDecrypter`（Cloud KMS 金鑰級） |

> 任何使用 Berglas 的服務帳號都必須使用 `cloud-platform` 範圍進行授權。

---

## GCP 執行環境整合

| 執行環境 | 支援語言 | 說明 |
|---------|---------|------|
| App Engine Flex | 任意 | Berglas 作為 Docker container 的 entrypoint |
| App Engine Standard | Go | 需要匯入 `auto/` 套件 |
| Cloud Run | 任意 | Berglas 作為 entrypoint |
| Cloud Functions | Go | 需要匯入 `auto/` 套件 |
| Cloud Build | 任意 | 僅支援 volume mounts，所有機密需指定 `?destination` 參數 |
| Kubernetes | 任意 | 透過 MutatingWebhook 在 Pod 注入環境變數 |
| 任意環境 | 任意 | 使用 `berglas exec --` 包裹任何流程 |

---

## 安全性與威脅模型

### 加密機制

Berglas 使用 **信封加密（Envelope Encryption）**：

1. **加密時**：
   - 為每個機密生成獨立的 AES-256-GCM 資料加密金鑰（DEK）
   - 使用 DEK 加密明文資料
   - 使用 Cloud KMS 金鑰（KEK）加密 DEK
   - 將 Cloud KMS 金鑰名稱、加密 DEK 和加密資料作為單一 blob 儲存在 Cloud Storage

2. **解密時**：
   - 從 Cloud Storage 下載 blob 並分离各部分
   - 使用 Cloud KMS 解密 DEK
   - 使用解密的 DEK 本地解密資料

### 安全特性

- 每個機密使用獨立的 DEK
- 加密資料包含額外的驗證資料（包括機密名稱），防止攻擊者通過重命名機密來濫用權限
- 支援 Cloud Audit 日誌記錄

### 威脅模型

詳細資訊請參閱 [Threat Model](https://github.com/GoogleCloudPlatform/berglas/blob/main/doc/threat-model.md)

---

## 常見問題（FAQ）

### Q: 我應該使用 Berglas 還是 Secret Manager？

**A**: Berglas 與 Secret Manager 相容，並提供管理機密的便利性封裝，無論機密是儲存在 Cloud Storage 還是 Secret Manager。
- 新專案建議直接調查使用 Secret Manager，因為它具有較少的作業負載和複雜性。
- Berglas 仍將支援 Cloud Storage + Cloud KMS 機密。

### Q: 我加密的資料大小限制是多少？

**A**: Berglas 針對應用機密（如證書、密碼、API 金鑰）設計。雖然可以加密較大的二進制檔案（如 PDF 或圖片），但 Berglas 使用 GCM 加密模式，資料必須記憶體中處理，並 **限制為 64GiB**。

### Q: 為什麼使用信封加密而不是直接用 Cloud KMS 加密資料？

**A**: 
- 信封加密允許在 **應用層** 加密資料
- Cloud KMS 有有效負載大小限制，使用信封加密可以加密更大的有效負載
- Cloud KMS 只加密固定大小的 DEK，節省頻寬（大有效負載在本地加密）
- 增加可加密的資料大小

---

## 參考文獻

### 原始來源

1. [GoogleCloudPlatform/berglas GitHub 倉庫](https://github.com/GoogleCloudPlatform/berglas)
2. [pkg.go.dev berglas v2 文件](https://pkg.go.dev/github.com/GoogleCloudPlatform/berglas/v2)
3. [Berglas Releases (v2.0.9 版本)](https://github.com/GoogleCloudPlatform/berglas/releases/tag/v2.0.9)
4. [Berglas Custom Setup 文件](https://github.com/GoogleCloudPlatform/berglas/blob/main/doc/custom-setup.md)
5. [Berglas Reference Syntax 文件](https://github.com/GoogleCloudPlatform/berglas/blob/main/doc/reference-syntax.md)
6. [Berglas Threat Model 文件](https://github.com/GoogleCloudPlatform/berglas/blob/main/doc/threat-model.md)
7. [Berglas GoDoc](https://godoc.org/github.com/GoogleCloudPlatform/berglas)

### 第三方來源（查證用）

8. [Berglas DeepWiki Documentation](https://deepwiki.com/GoogleCloudPlatform/berglas/2-getting-started)
9. [Homebrew berglas formula](https://formulae.brew.sh/formula/berglas)
10. [berglas CLI Reference (DeepWiki)](https://deepwiki.com/GoogleCloudPlatform/berglas/3-cli-reference)
11. [Google Cloud Blog: Secret Manager](https://cloud.google.com/blog/products/identity-security/introducing-google-clouds-secret-manager)
12. [Xebia: How To Store Secrets In GCP Using Berglas](https://xebia.com/blog/how-to-store-secrets-in-google-cloud-platform/)
13. [auto package (pkg.go.dev)](https://pkg.go.dev/github.com/GoogleCloudPlatform/berglas/v2@v2.0.22/pkg/auto)
14. [GCM 加密模式大小限制](https://crypto.stackexchange.com/questions/31793/plain-text-size-limits-for-aes-gcm-mode-just-64gb)

### 官方 Google Cloud 文件

15. [Google Cloud Secret Manager](https://cloud.google.com/secret-manager)
16. [Google Cloud KMS](https://cloud.google.com/kms)
17. [Google Cloud Storage](https://cloud.google.com/storage)

---

*本文檔最後更新：2026-12-25*

*查證日期：2026-12-25*
*驗證工具：source_check, web_search*
