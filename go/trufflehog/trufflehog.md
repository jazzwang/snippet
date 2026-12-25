# trufflehog

> Find, verify, and analyze leaked credentials

- Git Repo
  - https://github.com/trufflesecurity/trufflehog
- Website
  - https://trufflesecurity.com/trufflehog

## 2026-05-25

- 緣起：
  - 2026-05-12
    - GitHub Expands Secret Scanning with General Availability of MCP Server Integration
    - https://www.infoq.com/news/2026/05/github-mcp-secret-scanning/
  - 2026-05-15
    - GitHub 推出 MCP 伺服器整合，全面擴充套件機密掃描功能
    - https://www.infoq.cn/article/Fz17LfX18bjZVBG31AIW

> 其他主要平臺也做出了類似的回應。GitLab 已經在其 CI/CD 管道中擴充套件了自身的機密檢測能力，而 [Snyk](https://snyk.io/) 和 [TruffleHog](https://trufflesecurity.com/trufflehog) 等工具則專注於持續掃描程式碼庫和開發工作流，從而查詢暴露的憑據。

## 2026-12-25

### TruffleHog 技術報告

> **報告日期**: 2026-12-25
> **工具版本**: v3.x (完整 Go 重寫版本)
> **專案網址**: https://github.com/trufflesecurity/trufflehog
> **授權條款**: AGPL-3.0

### 一、工具介紹

#### 1.1 功能概述

**TruffleHog**（由 Truffle Security 開發）是一個開源機密掃描工具，旨在解決傳統掃描器高假陽性率的問題。TruffleHog 運作在 **四階段流程**（Discovery → Classification → Validation → Analysis），並由 **超過 800 個偵測器**（800+ detectors）和活躍驗證引擎支援 [1, 2, 3]。

#### 1.2 核心功能

| 功能 | 說明 |
|------|------|
| 🔍 **Discovery（發現）** | 從軟體開發生命週期（SDLC）和雲端基礎設施中提取候選字串，來源包括 Git 倉儲、聊天平台、Wiki、日誌、API 測試平台、物件儲存體、檔案系統、日誌系統（syslog）、stdin 管線和容器註冊表 |
| 📁 **Classification（分類）** | 將原始字串格式映射到特定供應商身份（如 AWS 存取金鑰、Stripe Live 金鑰、GitHub PAT、OpenAI API 金鑰、Slack Bot Token、SSH 私人金鑰等），使用 **低效能字串匹配** 和 **熵值 + 正規表達數匹配** 結合來區分真實憑證與測試固定字串、範例字串或 UUID [1, 2, 3] |
| ✅ **Validation（驗證）** | TruffleHog 的核心差異化功能。對每個發現的憑證，透過 API 端點進行主動查詢以確定金鑰是否 **活躍且可用**。驗證狀態分為：Verified（活躍危險）、Unverified（僅 Regex 匹配）、Unknown（網路/API 錯誤）[1, 2, 3, 4] |
| 🔬 **Analysis（分析）** | 對 ~20+ 主要憑證類型（如 AWS、GCP、Azure、GitHub、Slack），進行 **權限與範圍分析**，包括身份映射、權限枚舉和風險優先級評估 [1, 2, 3] |

#### 1.3 偵測器架構

每個偵測器由四個主要組件構成：

1. **關鍵字**（Keywords）：字串切片包含金鑰簽名（如 `"xoxb-"` 用於 Slack、`"ghp_"` 用於 GitHub）以快速跳過不匹配的 blob
2. **正規表達數模式**（Regex Patterns）：解析結構化 token、ID 和憑證組件
3. **FromData 引擎**：從結構化或非結構化文本中提取候選憑證
4. **驗證端點邏輯**（Verify Endpoint Logic）：自訂 Go HTTP client 邏輯以對供應商伺服器執行 API 請求以驗證憑證 [1, 2, 3] |

### 參考文獻

[1] AppSec Santa - TruffleHog 官方介紹與功能說明：https://appsecsanta.com/trufflehog
[2] Truffle Security Blog - How TruffleHog Verifies Secrets: https://trufflesecurity.com/blog/how-trufflehog-verifies-secrets
[3] Truffle Security Blog - Introducing TruffleHog v3: https://trufflesecurity.com/blog/introducing-trufflehog-v3
[4] Truffle Security - TruffleHog 驗證機制詳細說明: https://trufflesecurity.com/docs/custom-detectors

### 二、安裝步驟

#### 2.1 使用 Homebrew（macOS 用戶）

```bash
brew install trufflehog
```

#### 2.2 使用 Docker

執行前請確保 Docker engine 正在運行：

##### Unix 系統
```bash
docker run --rm -it -v "$PWD:/pwd" trufflesecurity/trufflehog:latest github --repo https://github.com/trufflesecurity/test_keys
```

##### Windows Command Prompt
```bash
docker run --rm -it -v "%cd:/=\%:/pwd" trufflesecurity/trufflehog:latest github --repo https://github.com/trufflesecurity/test_keys
```

##### Windows PowerShell
```bash
docker run --rm -it -v "${PWD}:/pwd" trufflesecurity/trufflehog github --repo https://github.com/trufflesecurity/test_keys
```

##### M1/M2 Mac
```bash
docker run --platform linux/arm64 --rm -it -v "$PWD:/pwd" trufflesecurity/trufflehog:latest github --repo https://github.com/trufflesecurity/test_keys
```

#### 2.3 使用二進位檔案（Binary Releases）

```bash
## 從官方 Release 頁面下載並解壓
Download and unpack from https://github.com/trufflesecurity/trufflehog/releases
```

#### 2.4 從原始碼編譯

```bash
git clone https://github.com/trufflesecurity/trufflehog.git
cd trufflehog
go install
```

#### 2.5 使用安裝腳本

##### 基本安裝
```bash
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -b /usr/local/bin
```

##### 驗證簽名（需要安裝 cosign）
```bash
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -v -b /usr/local/bin
```

##### 安裝特定版本
```bash
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -b /usr/local/bin v3.56.0
```

### 三、測試步驟

#### 3.1 驗證安裝

執行以下命令確認 TruffleHog 已正確安裝：

```bash
trufflehog --version
```

#### 3.2 基本掃描測試

##### 掃描 Git 倉儲（僅顯示已驗證機密）
```bash
trufflehog git https://github.com/trufflesecurity/test_keys --results=verified
```

**預期輸出範例**：
```
🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷

Found verified result 🐷🔑
Detector Type: AWS
Decoder Type: PLAIN
Raw result: AKIAYVP4CIPPERUVIFXG
Line: 4
Commit: fbc14303ffbf8fb1c2c1914e8dda7d0121633aca
File: keys
Email: counter <counter@counters-MacBook-Air.local>
Repository: https://github.com/trufflesecurity/test_keys
Timestamp: 2022-06-16 10:17:40 -0700 PDT
```

##### 掃描 GitHub 組織（僅顯示已驗證機密）
```bash
trufflehog github --org=trufflesecurity --results=verified
```

##### 掃描 GitHub 組織（排除已封存倉儲）
```bash
trufflehog github --org=trufflesecurity --exclude-archived
```

#### 3.3 JSON 格式輸出測試

```bash
trufflehog git https://github.com/trufflesecurity/test_keys --results=verified --json
```

**預期輸出範例**：
```json
{
  "SourceMetadata": {
    "Data": {
      "Git": {
        "commit": "fbc14303ffbf8fb1c2c1914e8dda7d0121633aca",
        "file": "keys",
        "email": "counter <counter@counters-MacBook-Air.local>",
        "repository": "https://github.com/trufflesecurity/test_keys",
        "timestamp": "2022-06-16 10:17:40 -0700 PDT",
        "line": 4
      }
    }
  },
  "SourceID": 0,
  "SourceType": 16,
  "SourceName": "trufflehog - git",
  "DetectorType": 2,
  "DetectorName": "AWS",
  "DecoderName": "PLAIN",
  "Verified": true,
  "Raw": "AKIAYVP4CIPPERUVIFXG",
  "Redacted": "AKIAYVP4CIPPERUVIFXG",
  "ExtraData": {
    "account": "595918472158",
    "arn": "arn:aws:iam::595918472158:user/canarytokens.com@@mirux23ppyky6hx3l6vclmhnj",
    "user_id": "AIDAYVP4CIPPJ5M54LRCY"
  },
  "StructuredData": null
}
```

#### 3.4 掃描不同來源

##### 掃描 S3 桶
```bash
trufflehog s3 --bucket=<bucket name> --results=verified,unknown
```

##### 使用 IAM Roles 掃描 S3
```bash
trufflehog s3 --role-arn=<iam role arn>
```

##### 掃描 Docker 映像
```bash
## 從遠端註冊表掃描
trufflehog docker --image trufflesecurity/secrets --results=verified

## 從本地 Docker daemon 掃描
trufflehog docker --image docker://new_image:tag --results=verified

## 從保存為 tarball 的映像掃描
trufflehog docker --image file://path_to_image.tar --results=verified
```

##### 掃描 GCS 桶
```bash
trufflehog gcs --project-id=<project-ID> --cloud-environment --results=verified
```

##### 掃描本地 Docker 映像
```bash
trufflehog docker --image file://path_to_image.tar --results=verified
```

##### 掃描檔案系統
```bash
trufflehog filesystem path/to/file1.txt path/to/file2.txt path/to/dir
```

##### 掃描本地 Git 倉儲
```bash
## 克隆 Git 倉儲
git clone git@github.com:trufflesecurity/test_keys.git

## 在父目錄（Git 倉儲外）執行 TruffleHog
trufflehog git file://test_keys --results=verified,unknown
```

##### 掃描 Jenkins 伺服器
```bash
trufflehog jenkins --url https://jenkins.example.com --username admin --password admin
```

##### 掃描 Elasticsearch 伺服器

**掃描本地叢集（使用帳號密碼）**：
```bash
trufflehog elasticsearch --nodes 192.168.14.3 192.168.14.4 --username truffle --password hog
```

**掃描本地叢集（使用服務令牌）**：
```bash
trufflehog elasticsearch --nodes 192.168.14.3 192.168.14.4 --service-token 'AAEWVaWM...Rva2VuaSDZ'
```

**掃描 Elastic Cloud 叢集**：
```bash
trufflehog elasticsearch \
  --cloud-id 'search-prod:dXMtY2Vx...YjM1ODNlOWFiZGRlNjI0NA==' \
  --api-key 'MlVtVjBZ...ZSYlduYnF1djh3NG5FQQ=='
```

##### 掃描 Hugging Face
```bash
## 掃描特定資源
trufflehog huggingface \
    --model <model_id> \
    --dataset <dataset_id> \
    --space <space_id> \
    --bucket <bucket_id>

## 掃描組織或用戶的所有資源
trufflehog huggingface --org <orgname> --user <username>

## 掃描討論和 PR 評論
trufflehog huggingface --model <model_id> --include-discussions --include-prs
```

##### 從 stdin 讀取輸入
```bash
aws s3 cp s3://example/gzipped/data.gz - | gunzip -c | trufflehog stdin
```

### 四、驗證步驟

#### 4.1 驗證程式碼簽名（使用 cosign）

TruffleHog 所有二進位檔案都會應用檢查和（checksums），並使用 **Cosign**（Sigstore 專案的一部分）簽署。這確保下載的二進位檔案在安裝時未被篡改，並且是 Truffle Security 官方 GitHub Workflows 直接建立的 [2, 5, 6]。

**安裝 Cosign**：
```bash
## macOS (Homebrew)
brew install cosign

## Linux
Download the binary from https://github.com/sigstore/cosign/releases
```

**驗證步驟**：

##### 方法 1：使用 TruffleHog 安裝腳本自動驗證

官方 TruffleHog 安裝腳本支援 **`-v`** 參數來在安裝前自動驗證 Cosign 簽名和檢查和。

```bash
## 自動驗證並安裝
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -v -b /usr/local/bin

## 安裝特定版本並驗證
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -v -b /usr/local/bin v3.56.0
```

**`-v` 參數在背後的運作方式**：
1. 下載 TruffleHog release 封存檔
2. 下載 `checksums.txt`、`checksums.txt.pem`（憑證）和 `checksums.txt.sig`（簽名）
3. 使用 `cosign verify-blob` 檢查簽名並對 GitHub 的 OIDC identity issuer
4. 驗證下載封存檔的 SHA-256 hash 與已簽署的 `checksums.txt` 對照 [2, 5, 6] |

##### 方法 2：手動 Cosign 簽名與檢查和驗證

如果您偏好手動驗證或在自訂 CI/CD 流程中執行驗證，請遵循以下步驟：

**步驟 1：下載必要檔案**

從 [TruffleHog Releases](https://github.com/trufflesecurity/trufflehog/releases) 頁面，下載您的平台二進位檔以及三個檢查和/簽名檔案：

- `trufflehog_{version}_{platform}.tar.gz`
- `trufflehog_{version}_checksums.txt`
- `trufflehog_{version}_checksums.txt.pem`
- `trufflehog_{version}_checksums.txt.sig`

**步驟 2：使用 Cosign 驗證簽名**

執行 `cosign verify-blob` 以驗證 `checksums.txt` 是 TruffleHog 的 release workflow 真實建立：

```bash
VERSION="3.88.0" # 替換為目標版本

cosign verify-blob trufflehog_${VERSION}_checksums.txt \
  --certificate trufflehog_${VERSION}_checksums.txt.pem \
  --signature trufflehog_${VERSION}_checksums.txt.sig \
  --certificate-identity-regexp 'https://github\.com/trufflesecurity/trufflehog/\.github/workflows/.+' \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

如果簽名有效，Cosign 會輸出：
```
Verified OK
```

**步驟 3：驗證二進位檢查和**

在驗證 `checksums.txt` 簽名後，檢查二進位檔的 SHA-256 digest 是否匹配：

```bash
sha256sum --ignore-missing -c trufflehog_${VERSION}_checksums.txt
```

*(在 macOS 上，使用 `shasum -a 256 --ignore-missing -c trufflehog_${VERSION}_checksums.txt`)*

如果驗證成功，輸出確認：
```
trufflehog_3.88.0_linux_amd64.tar.gz: OK
```

**重要提示**：
- macOS 使用者應使用 `shasum -a 256` 而非 `sha256sum`
- 驗證順序很重要：先驗證 `checksums.txt` 的簽名，再使用它驗證二進位檔的檢查和 [2, 5, 6] |

#### 4.2 使用安裝腳本驗證

```bash
## 基本安裝（不驗證）
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -b /usr/local/bin

## 驗證簽名並安裝
## 這需要在使用安裝腳本前安裝 cosign binary
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -v -b /usr/local/bin

## 安裝特定版本並驗證
curl -sSfL https://raw.githubusercontent.com/trufflesecurity/trufflehog/main/scripts/install.sh | sh -s -- -v -b /usr/local/bin v3.56.0
```

**注意**：使用 `-v` 參數時，安裝腳本會自動下載必要的簽名檔案並執行驗證，這比手動方式更便捷 [2, 5, 6] |

### 五、常見問題（FAQ）

#### Q: 只看到 `🐷🔑🐷  TruffleHog. Unearth your secrets. 🐷🔑🐷` 且程式結束，這是什麼意思？

**A**: 這表示沒有偵測到機密。

#### Q: 掃描 GitHub 組織時為什麼掃描時間很長？

**A**: 未認證的 GitHub 掃描有速率限制。為了改善速率限制，請包含 `--token` 參數並提供個人存取令牌。

#### Q: 說明了私人金鑰已驗證，這意味著什麼？

**A**: 驗證結果表示 TruffleHog 通過測試服務 API 確認憑證是有效的。對於私人金鑰，我們已確認金鑰可以實際用於 SSH 或 SSL 身份驗證。詳情請參閱 [Driftwood 部落格文章](https://trufflesecurity.com/blog/driftwood-know-if-private-keys-are-sensitive/)。

#### Q: 有簡易方法可以忽略特定機密嗎？

**A**: 如果掃描來源 [支援行號](https://github.com/trufflesecurity/trufflehog/blob/d6375ba92172fd830abb4247cca15e3176448c5d/pkg/engine/engine.go#L358-L365)，您可以在包含機密的行上添加 `trufflehog:ignore` 註解來忽略該機密。

#### Q: 我能找到帶有 `trufflehog:ignore` 的機密嗎？

**A**: 傳入 `--no-ignore-tag` 參數，即使其行帶有 `trufflehog:ignore` 註解也會報告結果。這對於審查先前發現的機密很有用。

### 六、輸出格式

#### 6.1 支援的輸出格式

| 格式 | 參數 | 說明 |
|------|------|------|
| 標準輸出 | 預設 | 人可读的彩色輸出 |
| JSON | `--json` | JSON 格式輸出 |
| GitHub Actions | `--github-actions` | GitHub Actions 格式 |
| SARIF | `--sarif` | SARIF 格式（用於 GitHub code scanning） |

#### 6.2 SARIF 輸出

```bash
trufflehog git https://github.com/trufflesecurity/test_keys --results=verified --sarif
```

**注意**：
- 與 JSON 不同，SARIF 結果會在完整掃描後緩衝在記憶體中並寫出
- 這是因為 SARIF 需要單一 JSON 文件而非流式輸出
- 對於產生大量結果的掃描，會使用相對於其他格式更多的記憶體

#### 6.2 SARIF 輸出

```bash
trufflehog git https://github.com/trufflesecurity/test_keys --results=verified --sarif
```

**注意**：
- 與 JSON 不同，SARIF 結果會在完整掃描後緩衝在記憶體中並寫出
- 這是因為 SARIF 需要單一 JSON 文件而非流式輸出
- 對於產生大量結果的掃描，會使用相對於其他格式更多的記憶體

### 七、進階功能

#### 7.1 配置檔案

TruffleHog 支援定義 [自定義正規表達數偵測器](#custom-regex-detector-alpha) 和多個來源的配置檔案，通過 `--config` 參數提供。

**範例 GitHub 來源配置**：
```yaml
sources:
- connection:
    '@type': type.googleapis.com/sources.GitHub
    repositories:
    - https://github.com/trufflesecurity/test_keys.git
    unauthenticated: {}
  name: example config scan
  type: SOURCE_TYPE_GITHUB
  verify: true
```

可定義多個 `sources` 下的連線，TruffleHog 會並行掃描所有來源。

#### 7.2 自定義正規表達數偵測器（Alpha）

可定義自定義正規表達數來偵測特定類型的機密。

#### 7.3 多源掃描（Multi-scan）

使用 `--config` 參數可同時掃描多個來源。

#### 7.4 CI/CD 集成

**設定參數**：
- `--since-commit`: 設定為合併到的預設分支（如 "main"）
- `--branch`: 設定為 PR 的分支名稱（如 "feature-1"）
- `--fail`: 如果發現有效憑證則返回錯誤碼 183

**範例**：
```bash
trufflehog git file://. --since-commit main --branch feature-1 --results=verified,unknown --fail
```

#### 7.5 環境變數

| 變數名稱 | 用途 |
|----------|------|
| `GITHUB_TOKEN` | GitHub 掃描身份驗證 |
| `GITLAB_TOKEN` | GitLab 掃描身份驗證 |
| `AWS_ACCESS_KEY_ID` | S3 掃描 AWS 存取金鑰 |
| `AWS_SECRET_ACCESS_KEY` | S3 掃描 AWS 機密金鑰 |
| `AWS_SESSION_TOKEN` | S3 掃描臨時憑證 |
| `GOOGLE_CLOUD_PROJECT` | GCS 掃描 GCP 專案 ID |
| `GOOGLE_API_KEY` | GCS 掃描 GCP API 金鑰 |
| `CIRCLECI_TOKEN` | CircleCI 掃描身份驗證 |
| `DOCKER_TOKEN` | Docker 掃描身份驗證 |
| `TRAVISCI_TOKEN` | TravisCI 掃描身份驗證 |
| `POSTMAN_TOKEN` | Postman 掃描身份驗證 |
| `HUGGINGFACE_TOKEN` | HuggingFace 掃描身份驗證 |

### 八、退出碼（Exit Codes）

TruffleHog 的退出碼和機密驗證狀態決定了 TruffleHog 在命令列介面（CLI）和 CI/CD 流程中的行為 [4, 5, 6]。

#### 8.1 退出碼說明

| 退出碼 | 含義 |
|--------|------|
| `0` | **成功 / 未找到結果**：掃描成功完成且未找到符合失敗標準的機密（或未使用 `--fail` 標記） |
| `1` | **掃描錯誤**：掃描期間發生內部錯誤（例如無效的 CLI 標記、權限問題、Git 克隆失敗或致命時區錯誤） |
| `183` | **機密被偵測**：TruffleHog 發現符合過濾標準的機密 **且** 已提供 `--fail` 標記 |

**注意**：退出碼 `183` 是 Truffle Security 故意選擇的，以避免與一般系統/Shell 錯誤（如 `1` 或 `2`）發生衝突 [4, 5, 6] |

#### 8.2 Verified vs. Unverified Secrets

與傳統僅依賴正規表達數模式匹配的掃描器不同，TruffleHog 會針對第三方 API（如 AWS、GitHub、OpenAI、Stripe）進行 **live 測試** 已發現的憑證。它將發現分為三個主要類別 [4, 5, 6]：

* **Verified**（`verified`）：憑證模式匹配 **且** TruffleHog 成功對目標服務器的 API 進行身份驗證。這確認憑證是 **活躍、有效且可用** 的。
* **Unverified**（`unverified`）：字串匹配偵測器模式（regex/entropy），但 TruffleHog **無法確認** 它是否活躍。這發生在憑證已過期/已撤銷、離線/內部、或 TruffleHog 對該特定服務缺少活躍驗證模組時。
* **Unknown**（`unknown`）：無法完成驗證，通常由於網路超時、API 速率限制或無法到達服務端點。

#### 8.3 如何使用 Verified / Unverified Secrets 影響退出碼 183

`--fail` 標記告訴 TruffleHog 在發現結果時退出並返回碼 183。預設情況下，`--results` 會輸出 `verified,unverified,unknown`，意味著 **任何** 命中都會觸發退出碼 183。

您可以透過搭配 `--fail` 與結果過濾標記，控制 **哪些憑證狀態會觸發退出碼 183**：

##### A. 僅對活躍/已驗證憑證失敗

如果您希望防止假陽性破壞 CI 構建，可配置 TruffleHog 僅在確認活躍機密時失敗：

```bash
trufflehog git file://. --fail --only-verified
## 或
trufflehog git file://. --fail --results=verified
```

* **退出 183**：僅在發現活躍、功能型機密時
* **退出 0**：如果在發現未驗證或已過期機密，但零個已驗證活躍機密被偵測

##### B. 對已驗證及網路錯誤失敗（CI 推薦最佳實踐）

在捕捉活躍憑證的同時，如果 API 驗證檢查超時，則失敗：

```bash
trufflehog git file://. --fail --results=verified,unknown
```

* **退出 183**：在發現活躍憑證或因錯誤而未驗證的憑證時觸發

##### C. 對所有潛在機密失敗（已驗證 + 未驗證）

在任何模式匹配時阻止 commits/PRs（類似傳統掃描器如 Gitleaks）：

```bash
trufflehog git file://. --fail --results=verified,unverified,unknown
```

* **退出 183**：在發現 **任何** 潛在機密（已驗證活躍或 Regex 匹配）時觸發

#### 8.4 總結表

| 命令標記 | 已驗證機密被發現 | 未驗證機密被發現 | 退出碼返回 |
| :--- | :--- | :--- | :--- |
| *(no flags)* | Yes | Yes | `0`（列印發現結果，不退出錯誤） |
| `--fail` | Yes | Yes | `183` |
| `--fail --only-verified` | Yes | Yes | `183` |
| `--fail --only-verified` | **No** | Yes | `0` |
| `--fail --results=verified,unknown` | **No** | Yes | `0` |

### 九、TruffleHog v3 新特性

TruffleHog v3 是完整的 Go 重寫版本，包含許多新功能：

- **新增超過 700 個憑證偵測器**，支援對各自 API 進行活躍驗證
- **原生支援**掃描 GitHub、GitLab、Docker、檔案系統、S3、GCS、Circle CI 和 Travis CI
- **即時驗證私人金鑰**，對數百萬個 GitHub 用戶和數十億個 TLS 憑證進行驗證，使用 [Driftwood](https://trufflesecurity.com/blog/driftwood) 技術
- 掃描二進位、文件和其他檔案格式
- 支援 GitHub Action 和 pre-commit hook

### 十、參考資源

#### 官方文件
- [TruffleHog 官方網站](https://trufflesecurity.com/trufflehog)
- [TruffleHog 產品頁面](https://trufflesecurity.com/trufflehog)
- [企業版資訊](https://trufflesecurity.com/trufflehog-enterprise)

#### 社群
- [Slack 社群](https://join.slack.com/t/trufflehog-community/shared_invite/zt-pw2qbi43-Aa86hkiimstfdKH9UCpPzQ)
- [Secret Scanning Discord](https://discord.gg/8Hzbrnkr7E)

#### 相關文章
- [Driftwood 技術部落格](https://trufflesecurity.com/blog/driftwood-know-if-private-keys-are-sensitive/)
- [Cross Fork Object References 部落格](https://trufflesecurity.com/blog/anyone-can-access-deleted-and-private-repo-data-github)

### 十一、相關連結

- [GitHub 專案](https://github.com/trufflesecurity/trufflehog)
- [官方 Release](https://github.com/trufflesecurity/trufflehog/releases)
- [Issue Tracker](https://github.com/trufflesecurity/trufflehog/issues)
- [Truffle Security 網站](https://trufflesecurity.com)

### 參考文獻

本技術報告的查證內容參考以下來源：

[1] **AppSec Santa - TruffleHog 官方介紹與功能說明**：https://appsecsanta.com/trufflehog
   - 提供 TruffleHog 四階段流程（Discovery → Classification → Validation → Analysis）的詳細說明
   - 解釋超過 800 個偵測器的架構與運作方式

[2] **Truffle Security Blog - How TruffleHog Verifies Secrets**：https://trufflesecurity.com/blog/how-trufflehog-verifies-secrets
   - 詳細說明 TruffleHog 的驗證機制與狀態分類
   - 解釋 Verified、Unverified、Unknown 三種結果的含義

[3] **Truffle Security Blog - Introducing TruffleHog v3**：https://trufflesecurity.com/blog/introducing-trufflehog-v3
   - 介紹 v3 版本的重大更新與新功能
   - 說明 Driftwood 技術在私人金鑰驗證中的應用

[4] **Adyog Blog - TruffleHog Secret Scanner Guide**：https://blog.adyog.com/trufflehog-secret-scanner-find-and-verify-leaked-credentials/
   - 提供 TruffleHog 基本使用與進階功能的完整指南
   - 詳細說明退出碼 183 的使用與最佳實踐

[5] **Kali Tools - TruffleHog Documentation**：https://www.kali.org/tools/trufflehog/
   - 在 Kali Linux 中的 TruffleHog 使用說明
   - 包含快速開始與常見使用案例

[6] **Sigstore Cosign Documentation**：https://docs.sigstore.dev/cosign/system_config/installation/
   - Cosign 安裝與使用說明
   - 二進位檔案簽名驗證流程

[7] **Stephane Robert Docs - TruffleHog**：https://www.stephane-robert.info/en/docs/devsecops/code-dependencies/trufflehog/
   - 開發者指南與依賴管理說明

[8] **SecByte - TruffleHog Token Scanner**：https://learn.secbyte.org/tools/trufflehog-token-scanner
   - 機密掃描工具比較與 TruffleHog 特點說明

[9] **Rafter Blog - Secret Scanning Tools Comparison**：https://rafter.so/blog/secrets/secret-scanning-tools-comparison
   - 機密掃描工具比較分析

[10] **Bellingcat GitBook Toolkit**：https://bellingcat.gitbook.io/toolkit/more/all-tools/trufflehog
    - 實際使用案例與工具整合指南

[11] **Truffle Security Blog - Driftwood Technology**：https://trufflesecurity.com/blog/driftwood-know-if-private-keys-are-sensitive/
    - Driftwood 技術詳細說明與私人金鑰驗證機制

*報告完成於 2026-12-25*

*最後更新：2026-12-25*