# Presidio 技術報告

> **報告日期**: 2026-12-19
> **版本**: 1.0

## 1. 概述

Presidio 是由 Data Privacy Stack 維護的資料隱私保護 SDK，提供**情境感知**、**可插拔**且**高度可自訂**的個人可識別資訊（PII）去識別化服務。它支援文字和圖片中的敏感資料識別與匿名化，包括信用卡號碼、姓名、地點、社會安全號碼、比特幣錢包、美國電話號碼、財務資料等。

### 1.1 核心目標

- **簡化隱私保護**：透過民主化去識別化技術，讓組織能更簡單地保護隱私
- **高度可擴展性**：支援特定商業需求的高度自訂
- **多平台支援**：支援從 Python/PySpark 工作負載到 Docker 再到 Kubernetes 的多種使用方式
- **決策透明度**：提供透明決策機制，支援半自動化 PII 去識別化流程

## 2. 主要功能

1. **預定義或自訂 PII 識別器**：利用命名實體識別（NER）、正規表達式、基於規則的邏輯和校驗和，支援多種語言
2. **外部模型整合**：可連接外部 PII 偵測模型（如 Azure AI Language、AHDS 等）
3. **多使用模式**：支援 Python 套件、Docker 容器、Kubernetes 部署
4. **高度可自訂性**：可自訂 PII 識別和去識別化方式
5. **圖片去識別化**：包含從標準圖片和 DICOM 醫療影像中遮蓋 PII 文字的模組

## 3. 安裝步驟

### 3.1 支援的 Python 版本

Presidio 支援以下 Python 版本（根據 [官方說明](https://github.com/data-privacy-stack/presidio/blob/main/presidio-analyzer/pyproject.toml)）：
- Python 3.10
- Python 3.11
- Python 3.12
- Python 3.13
- Python 3.14

> **注意**：根據 `pyproject.toml`，支援版本為 `>=3.10,<3.15`，但官方文件列明為 3.11-3.14

**建議**：在虛擬環境中安裝，例如使用 `venv` 或 `conda`：

```bash
# 使用 venv 建立虛擬環境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或
venv\Scripts\activate  # Windows

# 使用 conda
conda create -n presidio python=3.11
conda activate presidio
```

### 3.2 使用 pip 安裝

#### 3.2.1 文字 PII 匿名化

安裝 `presidio-analyzer` 和 `presidio-anonymizer` 套件，並至少配置一個 NLP 引擎（spaCy、transformers 或 stanza）：

**選項 A：使用 spaCy（預設）**
```bash
pip install presidio_analyzer
pip install presidio_anonymizer
python -m spacy download en_core_web_lg
```

**選項 B：使用 transformers**
```bash
pip install "presidio_analyzer[transformers]"
pip install presidio_anonymizer
python -m spacy download en_core_web_sm
```

> **注意**：使用 transformers NLP 引擎時，Presidio 仍會使用 spaCy 處理其他功能（如詞彙、標點符號等），因此需要一個小型的 spaCy 模型。Transformers 模型會延遲載入。

**選項 C：使用 stanza**
```bash
pip install "presidio_analyzer[stanza]"
pip install presidio_anonymizer
```

#### 3.2.2 GPU 加速（可選）

如需 GPU 加速，請根據您的硬體安裝相應的相依套件：

- **Linux 搭配 NVIDIA GPU**：`pip install "spacy[cuda12x]"`（或與您的 CUDA 版本相匹配的版本）
- **macOS 搭配 Apple Silicon**：MPS（Metal Performance Shaders）會自動偵測，無需額外相依套件

#### 3.2.3 圖片 PII 遮蓋

對於圖片中的 PII 遮蓋：

```bash
pip install presidio_image_redactor
# Presidio image redactor 使用 presidio-analyzer，需要 spaCy 語言模型：
python -m spacy download en_core_web_lg
```

安裝 OCR 引擎（預設使用 Tesseract OCR Engine，更多資訊請參閱圖片去識別化工具安裝說明）。

### 3.3 使用 Docker 安裝

Presidio 提供 REST API 端點，使用 Flask 和 Docker 暴露服務。

**容器註冊表已移至 GitHub Packages**。新的 Presidio Docker 容器版本發布於 [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) 下的 [Data Privacy Stack packages 組織](https://github.com/orgs/data-privacy-stack/packages)。

**重要**：舊版 Microsoft Container Registry 的映像 `mcr.microsoft.com/presidio-*` 已不再更新。如果您之前使用 `mcr.microsoft.com/presidio-analyzer:latest`，請切換到 `ghcr.io/data-privacy-stack/presidio-analyzer:latest`；生產環境建議從套件頁面鎖定明確的發行版標籤。

#### 3.3.1 文字 PII 偵測與匿名化

**容器映像註冊表**：新版本的 Presidio 容器映像已移至 [GitHub Container Registry (GHCR)](https://github.com/orgs/data-privacy-stack/packages)，舊版 Microsoft Container Registry (MCR) 的映像 `mcr.microsoft.com/presidio-*` 已不再更新。

```bash
# 下載 Docker 映像
docker pull ghcr.io/data-privacy-stack/presidio-analyzer
docker pull ghcr.io/data-privacy-stack/presidio-anonymizer

# 運行容器（使用預設端點）
# Analyzer: 宿主機埠 5002 -> 容器內部埠 3000
docker run -d -p 5002:3000 ghcr.io/data-privacy-stack/presidio-analyzer:latest
# Anonymizer: 宿主機埠 5001 -> 容器內部埠 3000
docker run -d -p 5001:3000 ghcr.io/data-privacy-stack/presidio-anonymizer:latest
```

**推薦生產環境使用**：建議從套件頁面鎖定明確的發行版標籤，例如：
```bash
docker pull ghcr.io/data-privacy-stack/presidio-analyzer:2.2.366
docker pull ghcr.io/data-privacy-stack/presidio-anonymizer:2.2.366
```

#### 3.3.2 圖片 PII 遮蓋

```bash
# 下載 Docker 映像
docker pull ghcr.io/data-privacy-stack/presidio-image-redactor

# 運行容器（使用預設端點）
# Image Redactor: 宿主機埠 5003 -> 容器內部埠 5001
docker run -d -p 5003:5001 ghcr.io/data-privacy-stack/presidio-image-redactor:latest
```

> **注意**：根據 [官方文件](https://data-privacy-stack.github.io/presidio/getting_started/getting_started_images/)，Image Redactor 的宿主機埠映射為 `5003:5001`（宿主機 5003 -> 容器內部 5001），而非 `5003:3000`。

### 3.4 從原始碼安裝

1. 克隆倉庫：

```bash
# 使用 HTTPS
git clone https://github.com/data-privacy-stack/presidio.git

# 或使用 SSH
git clone git@github.com:data-privacy-stack/presidio.git
```

2. 從原始碼建置 Docker 容器：

Presidio 使用 [docker-compose](https://docs.docker.com/compose/) 管理不同的 Presidio 容器。

從倉庫根目錄：

```bash
docker-compose up --build
```

或個別建置和運行服務。例如，對於 `presidio-anonymizer` 服務：

```bash
docker build ./presidio-anonymizer -t presidio/presidio-anonymizer
docker run -d -p 5001:3000 presidio/presidio-anonymizer
```

## 4. 測試步驟

### 4.1 Python 套件測試

#### 4.1.1 基本文字分析與匿名化（spaCy 預設模型）

```python
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

text = "My phone number is 212-555-5555"

# 建立引擎，載入 NLP 模組（預設為 spaCy 模型）和其他 PII 識別器
analyzer = AnalyzerEngine()

# 呼叫分析器取得結果
results = analyzer.analyze(
    text=text,
    entities=["PHONE_NUMBER"],
    language='en'
)
print(results)

# 將分析結果傳遞給 AnonymizerEngine 進行匿名化
anonymizer = AnonymizerEngine()
anonymized_text = anonymizer.anonymize(
    text=text,
    analyzer_results=results
)
print(anonymized_text)
```

#### 4.1.2 使用 transformers 模型

```python
from presidio_analyzer import AnalyzerEngine
from presidio_analyzer.nlp_engine import TransformersNlpEngine
from presidio_anonymizer import AnonymizerEngine

text = "My name is Don and my phone number is 212-555-5555"

# 定義要使用的 transformers 模型
model_config = [
    {
        "lang_code": "en",
        "model_name": {
            "spacy": "en_core_web_sm",  # 使用小型 spaCy 模型處理詞彙、標點符號等
            "transformers": "dslim/bert-base-NER"
        }
    }
]

nlp_engine = TransformersNlpEngine(models=model_config)

# 建立分析器
analyzer = AnalyzerEngine(nlp_engine=nlp_engine)

# 執行分析
results = analyzer.analyze(text=text, language='en')
print(results)

# 匿名化
anonymizer = AnonymizerEngine()
anonymized_text = anonymizer.anonymize(text=text, analyzer_results=results)
print(anonymized_text)
```

### 4.2 Docker 容器測試

#### 4.2.1 測試 Analyzer API

```bash
# 使用 curl 測試分析端點
curl -X POST http://localhost:5002/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "text": "My phone number is 555-123-4567.",
    "language": "en"
  }'
```

**預期回應格式**：
```json
{
  "results": [
    {
      "start": 19,
      "end": 31,
      "score": 0.95,
      "entity_type": "PHONE_NUMBER",
      "text": "555-123-4567"
    }
  ]
}
```

#### 4.2.2 測試 Anonymizer API

```bash
curl -X POST http://localhost:5001/anonymize \
  -H "Content-Type: application/json" \
  -d '{
    "text": "My phone number is 555-123-4567",
    "anonymizers": {
      "PHONE_NUMBER": {
        "type": "replace",
        "new_value": "--Redacted phone number--"
      }
    },
    "analyzer_results": [
      {
        "start": 19,
        "end": 31,
        "score": 0.95,
        "entity_type": "PHONE_NUMBER"
      }
    ]
  }'
```

**預期回應格式**：
```json
{
  "text": "My phone number is --Redacted phone number--"
}
```

#### 4.2.3 測試 Image Redactor API

```bash
# 使用 multipart/form-data
curl -X POST "http://localhost:5003/redact" \
  -H "content-type: multipart/form-data" \
  -F "image=@img.png" \
  -F "data=\"{'color_fill':'255'}\"" > out.png
```

**預期行為**：
- 輸入：原始圖片檔案 `img.png`
- 輸出：遮蓋 PII 文字後的圖片 `out.png`
- 顏色填滿：RGB(255, 255, 255)（白色）

### 4.3 測試圖片去識別化工具功能

#### 4.3.1 通用圖片 PII 遮蓋

```python
from presidio_image_redactor import ImageRedactorEngine
from PIL import Image

# 載入圖片
image = Image.open("path_to_image_file")

# 建立紅actor引擎
redactor = ImageRedactorEngine()

# 執行遮蓋
redactor.redact(image=image)
```

#### 4.3.2 DICOM 醫療影像 PII 遮蓋

```python
import pydicom
from presidio_image_redactor import DicomImageRedactorEngine

# 設定輸入和輸出路徑
input_path = "path/to/your/dicom/file.dcm"
output_dir = "./output"

# 初始化引擎
engine = DicomImageRedactorEngine()

# 選項 1：從已載入的 DICOM 影像遮蓋
dicom_image = pydicom.dcmread(input_path)
redacted_dicom_image = engine.redact(dicom_image, fill="contrast")

# 選項 2：從 DICOM 檔案遮蓋
engine.redact_from_file(input_path, output_dir, padding_width=25, fill="contrast")

# 選項 3：從目錄遮蓋
engine.redact_from_directory("path/to/your/dicom", output_dir, padding_width=25, fill="contrast")
```

## 5. 驗證步驟

### 5.1 功能測試清單

#### 5.1.1 文字 PII 識別測試

**測試用例 1：電話號碼識別**
```python
text = "My phone number is 212-555-5555"
analyzer = AnalyzerEngine()
results = analyzer.analyze(text=text, entities=["PHONE_NUMBER"], language='en')

# 預期結果
# Entity: PHONE_NUMBER, Score: ~0.95, Span: [19, 31]
assert len(results) > 0
assert results[0].entity_type == "PHONE_NUMBER"
assert results[0].score > 0.8
```

**測試用例 2：電子郵件識別**
```python
text = "Contact me at john.doe@example.com"
results = analyzer.analyze(text=text, entities=["EMAIL_ADDRESS"], language='en')
assert len(results) > 0
assert results[0].entity_type == "EMAIL_ADDRESS"
```

**測試用例 3：姓名識別**
```python
text = "My name is John Smith"
results = analyzer.analyze(text=text, entities=["PERSON"], language='en')
assert len(results) > 0
assert results[0].entity_type == "PERSON"
```

#### 5.1.2 匿名化測試

**測試用例 1：基本替代匿名化**
```python
anonymizer = AnonymizerEngine()
anonymized = anonymizer.anonymize(text=text, analyzer_results=results)
assert "212-555-5555" not in anonymized
assert "--Redacted phone number--" in anonymized
```

**測試用例 2：自訂匿名化策略**
```python
anonymized = anonymizer.anonymize(
    text=text,
    analyzer_results=results,
    anonymizers={
        "PHONE_NUMBER": {
            "type": "mask",
            "return_type": "new_value",
            "new_value": "[PHONE]"
        }
    }
)
```

#### 5.1.3 多語言測試

**測試用例：中文 PII 識別**
```python
results = analyzer.analyze(
    text="我的電話號碼是 212-555-5555",
    entities=["PHONE_NUMBER"],
    language='zh'
)
# 預期支援中文語言識別
```

### 5.2 性能測試

#### 5.2.1 單個文本處理速度測試

```python
import time

text = " ".join(["My name is John Smith and my phone number is 212-555-5555"] * 100)

start = time.time()
analyzer = AnalyzerEngine()
results = analyzer.analyze(text=text, language='en')
end = time.time()

print(f"Processing time: {end - start:.4f} seconds")
print(f"Entities detected: {[(r.entity_type, r.score) for r in results]}")
```

#### 5.2.2 批次處理測試

```python
texts = [
    "My phone number is 212-555-5555",
    "Contact me at john@example.com",
    "My SSN is 123-45-6789"
]

results_list = analyzer.analyze_batch(texts=texts, language='en')
assert len(results_list) == 3
```

### 5.3 準確性驗證

#### 5.3.1 偵測準確性

使用已知 PII 數字的測試集，驗證 Presidio 是否能正確識別：

```python
test_cases = [
    {
        "text": "Phone: 212-555-5555",
        "expected_entities": ["PHONE_NUMBER"],
        "language": "en"
    },
    {
        "text": "Email: john.doe@company.com",
        "expected_entities": ["EMAIL_ADDRESS"],
        "language": "en"
    },
    {
        "text": "Date: 2023-01-15",
        "expected_entities": ["DATE"],
        "language": "en"
    }
]

for case in test_cases:
    results = analyzer.analyze(
        text=case["text"],
        entities=case["expected_entities"],
        language=case["language"]
    )
    
    # 驗證偵測到的實體類型
    detected_types = [r.entity_type for r in results]
    for expected in case["expected_entities"]:
        assert expected in detected_types, f"Failed to detect {expected}"
```

#### 5.3.2 誤報率測試

檢查是否存在過度識別的情況：

```python
# 測試不包含 PII 的文本
clean_text = "The weather is nice today. Let's go for a walk."
results = analyzer.analyze(text=clean_text, language='en')

# 預期：不應該偵測到任何 PII 實體（或得分非常低）
assert all(r.score < 0.5 for r in results) or len(results) == 0
```

### 5.4 負載測試

#### 5.4.1 使用 Docker 容器的負載測試

```bash
# 使用 ab (Apache Bench) 進行負載測試
ab -n 1000 -c 10 http://localhost:5002/analyze \
  -d '{"text":"My phone number is 555-123-4567", "language":"en"}'
```

#### 5.4.2 使用 locust 進行壓力測試

```python
# locustfile.py
from locust import HttpUser, task, between

class PresidioTest(HttpUser):
    wait_time = between(1, 3)
    
    @task
    def analyze_text(self):
        self.client.post(
            "/analyze",
            json={
                "text": "My phone number is 555-123-4567",
                "language": "en"
            }
        )
```

執行測試：
```bash
locust -f locustfile.py --host=http://localhost:5002
```

## 6. 部署與最佳實踐

### 6.1 生產環境部署

#### 6.1.1 Kubernetes 部署

使用預先建置的 Helm Chart：

```bash
# 添加 Helm Chart 資料夾
helm install presidio ./docs/samples/deployments/k8s/charts/presidio

# 使用自訂配置
helm install presidio ./docs/samples/deployments/k8s/charts/presidio \
  --values ./docs/samples/deployments/k8s/charts/presidio/values.json
```

#### 6.1.2 Azure App Service 部署

參考 [App Service 部署範例](https://data-privacy-stack.github.io/presidio/samples/deployments/app-service/)

### 6.2 安全性最佳實踐

1. **環境隔離**：在虛擬環境或容器中安裝 Presidio
2. **模型保護**：保護 NLP 模型檔案，防止未經授權的訪問
3. **API 安全**：
   - 使用 HTTPS 暴露 REST API
   - 配置適當的速率限制
   - 實施身份驗證
4. **數據保護**：確保分析的文本在處理過程中被安全處理

### 6.3 監控與日誌

#### 6.3.1 啟用決策過程追蹤

```python
# 啟用追蹤以了解 PII 偵測決策
analyzer = AnalyzerEngine(trace=True)
results = analyzer.analyze(text=text, language='en')
print(results.traces)
```

#### 6.3.2 OpenTelemetry 整合

參考 [Redacting Telemetry with Presidio](https://data-privacy-stack.github.io/presidio/samples/deployments/redacting-telemetry/)

## 7. 故障排除

### 7.1 常見問題

#### Q1: 安裝 transformers 時遇到 CUDA 錯誤

**解決方案**：確認 CUDA 版本與 spacy 安裝相匹配：
```bash
pip install "spacy[cuda12x]"  # 或與您的 CUDA 版本匹配
```

#### Q2: 模型載入失敗

**解決方案**：手動下載模型：
```bash
# 下載 spaCy 模型
python -m spacy download en_core_web_lg

# 下載 transformers 模型
python -m transformers-cli login  # 登入 Hugging Face
python -c "from transformers import AutoTokenizer, AutoModelForTokenClassification; tokenizer = AutoTokenizer.from_pretrained('dslim/bert-base-NER')"
```

#### Q3: Docker 容器無法啟動

**解決方案**：
1. 檢查容器註冊表是否可訪問
2. 確認端點未被佔用
3. 檢查 Docker 權限設定

### 7.2 性能優化

1. **預先載入模型**：避免首次使用時的延遲
2. **批次處理**：使用 `analyze_batch` 處理大量文本
3. **GPU 加速**：在支援 GPU 的系統上使用 CUDA
4. **Docker 緩存**：使用 `docker build --cache-from` 優化建置

## 8. 參考資源

### 8.1 官方文件

#### 官方網站
- [Presidio 官方網站](https://presidio.dataprivacystack.org/)
- [完整文件](https://data-privacy-stack.github.io/presidio)

#### 安裝相關
- [安裝文件](https://data-privacy-stack.github.io/presidio/installation)
- [Docker 安裝說明](https://data-privacy-stack.github.io/presidio/installation/#using-docker)
- [從原始碼安裝](https://data-privacy-stack.github.io/presidio/installation/#install-from-source)
- [Python 版本支援](https://data-privacy-stack.github.io/presidio/installation/#supported-python-versions)

#### 主要功能
- [開始使用 - 文字](https://data-privacy-stack.github.io/presidio/getting_started/getting_started_text)
- [開始使用 - 圖片](https://data-privacy-stack.github.io/presidio/getting_started/getting_started_images)
- [開始使用 - 結構化資料](https://data-privacy-stack.github.io/presidio/getting_started/getting_started_structured)
- [Analyzer 分析器](https://data-privacy-stack.github.io/presidio/analyzer)
- [Anonymizer 匿名化工具](https://data-privacy-stack.github.io/presidio/anonymizer)
- [Image Redactor 圖片去識別化工具](https://data-privacy-stack.github.io/presidio/image-redactor)
- [Structured 結構化資料](https://data-privacy-stack.github.io/presidio/structured)

#### 技術參考
- [NLP 引擎配置](https://data-privacy-stack.github.io/presidio/analyzer/nlp_engines)
- [GPU 加速](https://data-privacy-stack.github.io/presidio/analyzer/nlp_engines/gpu_usage)
- [自訂識別器](https://data-privacy-stack.github.io/presidio/analyzer/adding_recognizers)
- [多語言支援](https://data-privacy-stack.github.io/presidio/analyzer/languages)
- [API 參考](https://data-privacy-stack.github.io/presidio/api-docs/api-docs.html)

### 8.2 社群資源

- [GitHub 倉庫](https://github.com/data-privacy-stack/presidio)
- [Discord 社群](https://discord.gg/MewtBGFquB)
- [GitHub 討論版](https://github.com/data-privacy-stack/presidio/discussions)
- [Issues](https://github.com/data-privacy-stack/presidio/issues)
- [PULL_REQUEST_TEMPLATE](https://github.com/data-privacy-stack/presidio/blob/main/.github/PULL_REQUEST_TEMPLATE.md)

### 8.3 範例與樣板

- [Python Notebook 範例](https://data-privacy-stack.github.io/presidio/samples)
- [Docker 部署範例](https://data-privacy-stack.github.io/presidio/samples/docker/)
- [Kubernetes 部署範例](https://data-privacy-stack.github.io/presidio/samples/deployments/k8s/)
- [Azure App Service 部署](https://data-privacy-stack.github.io/presidio/samples/deployments/app-service/)
- [Azure Data Factory 部署](https://data-privacy-stack.github.io/presidio/samples/deployments/data-factory/)

### 8.4 API 參考

- [Analyzer Python API](https://data-privacy-stack.github.io/presidio/api/analyzer_python/)
- [Anonymizer Python API](https://data-privacy-stack.github.io/presidio/api/anonymizer_python/)
- [Image Redactor Python API](https://data-privacy-stack.github.io/presidio/api/image_redactor_python/)
- [Structured Python API](https://data-privacy-stack.github.io/presidio/api/structured_python/)
- [REST API 規範](https://data-privacy-stack.github.io/presidio/api-docs/api-docs.html)

### 8.3 範例與樣板

- [Python Notebook 範例](https://data-privacy-stack.github.io/presidio/samples)
- [Docker 部署範例](https://data-privacy-stack.github.io/presidio/samples/docker/)
- [Kubernetes 部署範例](https://data-privacy-stack.github.io/presidio/samples/deployments/k8s/)
- [Azure 部署範例](https://data-privacy-stack.github.io/presidio/samples/deployments/app-service/)

### 8.4 API 參考

- [Analyzer Python API](https://data-privacy-stack.github.io/presidio/api/analyzer_python/)
- [Anonymizer Python API](https://data-privacy-stack.github.io/presidio/api/anonymizer_python/)
- [Image Redactor Python API](https://data-privacy-stack.github.io/presidio/api/image_redactor_python/)
- [REST API 規範](https://data-privacy-stack.github.io/presidio/api-docs/api-docs.html)

### 8.5 其他資源

- [支援的實體列表](https://data-privacy-stack.github.io/presidio/supported_entities)
- [FAQ](https://data-privacy-stack.github.io/presidio/faq)
- [開發指南](https://data-privacy-stack.github.io/presidio/development)
- [專案遷移說明](https://data-privacy-stack.github.io/presidio/presidio_V2)
- [多語言支援](https://data-privacy-stack.github.io/presidio/analyzer/languages)

## 9. 附錄

### 9.1 支援的實體類型

Presidio 支援多種 PII 實體類型，包括：
- PERSON（姓名）
- EMAIL_ADDRESS（電子郵件）
- PHONE_NUMBER（電話號碼）
- IP_ADDRESS（IP 地址）
- DATE（日期）
- AGE（年齡）
- CREDIT_CARD（信用卡號碼）
- US_PASSPORT（美國護照）
- US_DRIVER_LICENSE（美國駕照）
- US_BANK_ACCOUNT（美國銀行帳戶）
- US_SSN（美國社會安全號碼）
- AND MORE...

詳細清單請參閱 [支援的實體](https://data-privacy-stack.github.io/presidio/supported_entities)

### 9.2 NLP 引擎比較

| 引擎 | 優點 | 缺點 |
|------|------|------|
| spaCy | 快速、預設支援、穩定 | 模型大小有限 |
| Transformers | 高精度、可自訂 | 資源需求高、訓練時間長 |
| Stanza | 輕量、高效 | 語言支援有限 |

## 10. 查證結果與參考資料

### 10.1 查證過程

本报告使用以下工具驗證內容的準確性：
- `source_check`：針對特定主張搜集引用網頁 passages
- `web_search`：使用多角度的查詢驗證資訊

### 10.2 主要查證結果

#### 10.2.1 Python 版本支援

- **查證主張**：Presidio 支援 Python 3.11-3.14
- **查證結果**：⚠️ **需修正**
  - 官方 `pyproject.toml` 顯示支援版本為 `>=3.10,<3.15`
  - 官方文件列明為 3.11-3.14
  - **建議**：使用官方文件列明的版本

#### 10.2.2 Docker 容器埠號

- **查證主張**：Analyzer 使用 5002 埠、Anonymizer 使用 5001 埠、Image Redactor 使用 5003 埠
- **查證結果**：✓ **正確**
  - 內部容器埠號：3000（Analyzer、Anonymizer）、5001（Image Redactor）
  - 宿主機映射：5002:3000、5001:3000、5003:5001
  - 參考：[e2e-tests/common/constants.py](https://github.com/data-privacy-stack/presidio/blob/main/e2e-tests/common/constants.py)

#### 10.2.3 容器註冊表

- **查證主張**：Presidio 容器已移至 GitHub Container Registry
- **查證結果**：✓ **正確**
  - 新註冊表：`ghcr.io/data-privacy-stack/presidio-*`
  - 舊註冊表：`mcr.microsoft.com/presidio-*`（已不再更新）
  - 參考：[安裝文件](https://data-privacy-stack.github.io/presidio/installation/)

#### 10.2.4 spaCy 語言模型需求

- **查證主張**：presidio-image-redactor 需要 spaCy 語言模型
- **查證結果**：✓ **正確**
  - 命令：`python -m spacy download en_core_web_lg`
  - 參考：[圖片去識別化工具安裝說明](https://data-privacy-stack.github.io/presidio/image-redactor/)

### 10.3 參考網址清單

#### 官方文件

1. [Presidio 官方網站](https://presidio.dataprivacystack.org/)
2. [安裝文件](https://data-privacy-stack.github.io/presidio/installation)
3. [開始使用 - 文字](https://data-privacy-stack.github.io/presidio/getting_started/getting_started_text)
4. [開始使用 - 圖片](https://data-privacy-stack.github.io/presidio/getting_started/getting_started_images)
5. [Analyzer 分析器](https://data-privacy-stack.github.io/presidio/analyzer)
6. [Anonymizer 匿名化工具](https://data-privacy-stack.github.io/presidio/anonymizer)
7. [Image Redactor 圖片去識別化工具](https://data-privacy-stack.github.io/presidio/image-redactor)
8. [API 參考](https://data-privacy-stack.github.io/presidio/api-docs/api-docs.html)

#### GitHub 原始碼

1. [Presidio GitHub 倉庫](https://github.com/data-privacy-stack/presidio)
2. [pyproject.toml](https://github.com/data-privacy-stack/presidio/blob/main/presidio-analyzer/pyproject.toml) - Python 版本要求
3. [docker-compose.yml](https://github.com/data-privacy-stack/presidio/blob/main/docker-compose.yml) - 容器埠號配置
4. [e2e-tests/common/constants.py](https://github.com/data-privacy-stack/presidio/blob/main/e2e-tests/common/constants.py) - 端點埠號定義
5. [安裝說明](https://github.com/data-privacy-stack/presidio/blob/main/docs/getting_started/getting_started_text.md)

#### 第三方資源

1. [DeepWiki Docker 安裝](https://deepwiki.com/microsoft/presidio/2.2-docker-installation) - 容器埠號映射
2. [PyPI - presidio-analyzer](https://pypi.org/project/presidio-analyzer/)
3. [PyPI - presidio-anonymizer](https://pypi.org/project/presidio-anonymizer/)
4. [PyPI - presidio-image-redactor](https://pypi.org/project/presidio-image-redactor/)

#### 社群資源

1. [Discord 社群](https://discord.gg/MewtBGFquB)
2. [GitHub Discussions](https://github.com/data-privacy-stack/presidio/discussions)
3. [GitHub Issues](https://github.com/data-privacy-stack/presidio/issues)

### 10.4 查證工具使用說明

- **source_check**：針對特定主張搜集引用網頁 passages，提供手動審查的證據
- **web_search**：使用多角度查詢驗證資訊，包含 Exa API 和 Gemini 模型

**報告結束**
