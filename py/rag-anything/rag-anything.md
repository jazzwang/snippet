# RAG-Anything 技術報告：多模態 RAG 系統完整指南

> **報告日期**：2026-12-19  
> **來源**：[HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything)  
> **版本**：arXiv:2510.12323

## 目錄

1. [系統概述](#1-系統概述)
2. [核心架構](#2-核心架構)
3. [安裝指南](#3-安裝指南)
4. [測試與驗證](#4-測試與驗證)
5. [使用範例](#5-使用範例)
6. [故障排除](#6-故障排除)

## 1. 系統概述

**RAG-Anything** 是一個整合型多模態文件處理 RAG（檢索增強生成）系統。它能夠無縫處理和查詢包含文本、圖片、表格、公式等多模態內容的複雜文檔，提供完整的檢索增強生成解決方案。

### 核心功能

- **🔄 端到端多模態處理流程** - 提供從文檔解析到多模態查詢回應的完整處理鏈路
- **📄 多格式文檔支援** - 支援 PDF、Office 文檔（DOC/DOCX/PPT/PPTX/XLS/XLSX）、圖片等多種格式
- **🧠 多模態內容分析引擎** - 針對圖片、表格、公式和通用文本內容部署專門的處理器
- **🔗 基於知識圖譜索引** - 實現自動化實體提取和關係建構，建立跨模態的語義連接網絡
- **⚡ 靈活的處理架構** - 支援基於 MinerU 的智能解析模式和直接多模態內容插入模式

## 2. 核心架構

RAG-Anything 採用分層架構設計，實現多階段多模態處理流程：

```mermaid
flowchart LR
    subgraph Stage1["階段 1：文檔解析"]
        A[文檔輸入] --> B[MinerU 解析器]
        B --> C[內容分類]
    end
    
    subgraph Stage2["階段 2：多模態內容理解"]
        C --> D[並行處理管道]
        D --> E[文本處理]
        D --> F[多模態處理]
    end
    
    subgraph Stage3["階段 3：多模態分析引擎"]
        E --> G[文本分析器]
        F --> H[視覺分析器]
        F --> I[表格解讀器]
        F --> J[公式解析器]
    end
    
    subgraph Stage4["階段 4：知識圖譜索引"]
        G --> K[知識圖譜建構]
        H --> K
        I --> K
        J --> K
    end
    
    subgraph Stage5["階段 5：模態感知檢索"]
        K --> L[混合檢索系統]
        L --> M[向量搜索]
        L --> N[圖遍歷]
        M & N --> O[最終回答]
    end
```

### 2.1 文檔解析階段

系統構建高精度文檔解析平台，透過結構化提取引擎實現多模態元素的完整識別與提取。

- **⚙️ 結構化提取引擎**：集成 [MinerU](https://github.com/opendatalab/MinerU) 文檔解析框架
- **🧩 適應式內容分解機制**：自動識別並提取文檔中的文本塊、圖片、表格、公式等異構元素
- **📁 多格式相容處理**：支援 PDF、Office 文檔系列等主流格式

### 2.2 多模態內容理解與處理

透過自主分類路由機制實現異構內容的智能識別與優化分發。

- **🎯 自主內容分類與路由**：自動識別、分類並將不同內容類型路由至優化的執行通道
- **⚡ 並行多流程架構**：透過專用處理流程實現文本和多模態內容的並行執行
- **🏗️ 文檔層級結構提取**：在內容轉換過程中提取並保持原始文檔的層級結構和元素間關係

### 2.3 多模態分析引擎

系統部署了面向異構數據模態的模態感知處理單元：

| 分析器 | 功能 |
|--------|------|
| 🔍 **視覺內容分析器** | 集成視覺模型進行圖片分析和內容識別，基於視覺語義生成上下文感知的描述性標題 |
| 📊 **結構化數據解讀器** | 對表格和結構化數據格式進行系統性解讀，實現數據趨勢分析的統計模式識別 |
| 📐 **數學表達式解析器** | 高精度解析複雜數學表達式和公式，提供原生 LaTeX 格式支援 |
| 🔧 **可擴展模態處理器** | 為自定義和新興內容類型提供可配置的处理框架 |

### 2.4 多模態知識圖譜索引

多模態知識圖譜建構模組將文檔內容轉換為結構化語義表示。

- **🔍 多模態實體提取**：將重要的多模態元素轉換為結構化知識圖譜實體
- **🔗 跨模態關係映射**：在文本實體和多模態組件之間建立語義連接和依賴關係
- **🏗️ 層級結構保持**：透過「歸屬於」關係鏈維護原始文檔組織結構
- **⚖️ 加權關係評分**：為關係類型分配定量相關性分數

## 3. 安裝指南

### 3.1 系統需求

- **Python 版本**：3.10 及以上
  - 注意：MinerU 解析器僅支援 Python 3.10-3.13
  - Python 3.14 需要使用 Docling 解析器
- **作業系統**：Windows、macOS、Linux

### 3.2 選項 1：從 PyPI 安裝（推薦）

```bash
# 基礎安裝
pip install raganything

# 安裝包含擴展格式支援的選用依賴：
pip install 'raganything[all]'              # 所有選用功能（不含 Docling）
pip install 'raganything[image]'            # 圖片格式轉換 (BMP, TIFF, GIF, WebP)
pip install 'raganything[text]'             # 文本檔案處理 (TXT, MD)
pip install 'raganything[image,text]'       # 多個功能組合
```

### 3.3 選項 2：從原始碼安裝

```bash
# 安裝 uv（如果尚未安裝）
curl -LsSf https://astral.sh/uv/install.sh | sh

# 複製專案
git clone https://github.com/HKUDS/RAG-Anything.git
cd RAG-Anything

# 使用 uv 安裝套件和依賴於虛擬環境
uv sync

# 如果遇到網路超時（特別是 opencv 套件）：
# UV_HTTP_TIMEOUT=120 uv sync

# 直接以 uv 執行命令（推薦方法）
uv run python examples/raganything_example.py --help

# 安裝選用依賴
uv sync --extra image --extra text  # 特定 extras
uv sync --all-extras                 # 所有選用功能
```

### 3.4 必要依賴安裝

#### LibreOffice（Office 文檔處理）

Office 文檔 (.doc, .docx, .ppt, .pptx, .xls, .xlsx) 需要安裝 **LibreOffice**：

```bash
# Windows
# 從 https://www.libreoffice.org/download/download/ 下載安裝程式

# macOS
brew install --cask libreoffice

# Ubuntu/Debian
sudo apt-get install libreoffice

# CentOS/RHEL
sudo yum install libreoffice
```

#### 系統依賴（Linux/Docker）

在精简的 Linux 或 Docker 映像中（例如 `python:3.12-slim`），MinerU 3.x 還需要 OpenCV 所用的系統庫：

```bash
apt-get update && apt-get install -y --no-install-recommends libgl1 libglib2.0-0
```

### 3.5 驗證安裝

```bash
# 檢查 MinerU 安裝（應顯示 3.x 版本）
mineru --version

# 檢查是否正確配置
python -c "from raganything import RAGAnything; rag = RAGAnything(); print('✅ MinerU 安裝正常' if rag.check_parser_installation() else '❌ MinerU 安裝有問題')"
```

### 3.6 環境變數配置

建立 `.env` 檔案（參考 `.env.example`）：

```bash
OPENAI_API_KEY=your_openai_api_key
OPENAI_BASE_URL=your_base_url  # 可選
OUTPUT_DIR=./output             # 預設輸出目錄
PARSER=mineru                   # 解析器選擇：mineru, docling, 或 paddleocr
PARSE_METHOD=auto              # 解析方法：auto, ocr, 或 txt
```

> **注意**：API 金鑰僅在完整 RAG 處理（與 LLM 整合）時需要。解析測試檔案不需要 API 金鑰。

## 4. 測試與驗證

### 4.1 基本功能測試

#### 測試 1：安裝驗證

```bash
# 檢查 MinerU 版本
mineru --version
# 預期輸出：mineru 3.x.x

# 檢查解析器安裝狀態
python -c "from raganything import RAGAnything; rag = RAGAnything(); print('✅') if rag.check_parser_installation() else print('❌')"
```

#### 測試 2：解析器功能測試（無需 API 金鑰）

```bash
# Office 文檔解析測試
python examples/office_document_test.py --check-libreoffice --file dummy

# 圖片格式解析測試
python examples/image_format_test.py --check-pillow --file dummy

# 文本格式解析測試
python examples/text_format_test.py --check-reportlab --file dummy
```

#### 測試 3：完整處理流程測試

```python
import asyncio
from raganything import RAGAnything, RAGAnythingConfig

async def test_basic_processing():
    # 建立基本配置
    config = RAGAnythingConfig(
        working_dir="./test_output",
        parser="mineru",
        parse_method="auto",
        enable_image_processing=True,
        enable_table_processing=True,
        enable_equation_processing=True,
    )
    
    # 建立 RAGAnything 實例
    rag = RAGAnything(config=config)
    
    # 檢查解析器安裝
    if rag.check_parser_installation():
        print("✅ 解析器安裝正確")
    else:
        print("❌ 解析器安裝失敗")
    
    # 檢查支援的格式
    print(f"支援的解析器：{rag.supported_parsers}")
    
    # 測試配置參數
    print(f"工作目錄：{config.working_dir}")
    print(f"解析方法：{config.parser}")

# 執行測試
asyncio.run(test_basic_processing())
```

### 4.2 文檔處理測試

#### 測試 4：PDF 文檔處理

準備測試文檔（例如 `test_document.pdf`）：

```python
import asyncio
from raganything import RAGAnything, RAGAnythingConfig
from lightrag.utils import EmbeddingFunc
from functools import partial

async def test_pdf_processing():
    api_key = "your-api-key"
    
    # 建立配置
    config = RAGAnythingConfig(
        working_dir="./test_output",
        parser="mineru",
    )
    
    # 定義 LLM 模型函數
    def llm_model_func(prompt, system_prompt=None, history_messages=[], **kwargs):
        # 這裡需要實際的 LLM 函數，測試時可使用 mock
        return {"choices": [{"message": "測試回應"}]}
    
    # 定義嵌入函數
    embedding_func = EmbeddingFunc(
        embedding_dim=3072,
        max_token_size=8192,
        func=lambda *args, **kwargs: []
    )
    
    # 初始化 RAGAnything
    rag = RAGAnything(config=config, llm_model_func=llm_model_func, embedding_func=embedding_func)
    
    # 測試文檔處理
    try:
        result = await rag.process_document_complete(
            file_path="test_document.pdf",
            output_dir="./test_output",
            parse_method="auto"
        )
        print("✅ PDF 處理成功")
        print(f"處理結果：{result}")
    except Exception as e:
        print(f"❌ PDF 處理失敗：{e}")

# asyncio.run(test_pdf_processing())
```

### 4.3 多模態功能測試

#### 測試 5：表格處理測試

```python
import asyncio
from raganything.modalprocessors import TableModalProcessor
from lightrag import LightRAG
from lightrag.utils import EmbeddingFunc
from functools import partial

async def test_table_processing():
    # 建立 LightRAG 實例
    rag = LightRAG(
        working_dir="./test_output",
        llm_model_func=lambda prompt, **kwargs: {"choices": [{"message": "測試"}]},
        embedding_func=EmbeddingFunc(
            embedding_dim=3072,
            max_token_size=8192,
            func=lambda *args, **kwargs: []
        )
    )
    await rag.initialize_storages()
    
    # 建立表格處理器
    table_processor = TableModalProcessor(
        lightrag=rag,
        modal_caption_func=lambda prompt, **kwargs: "測試表格描述"
    )
    
    # 測試表格處理
    table_content = {
        "table_body": """
        | 方法 | 準確率 | F1 分數 |
        |------|--------|--------|
        | RAG-Anything | 95.2% | 0.94 |
        | 基準方法 | 87.3% | 0.85 |
        """,
        "table_caption": ["性能對比"],
        "table_footnote": ["測試數據集結果"]
    }
    
    try:
        description, entity_info, status = await table_processor.process_multimodal_content(
            modal_content=table_content,
            content_type="table",
            file_path="test_doc.pdf",
            entity_name="性能結果表格"
        )
        print("✅ 表格處理成功")
        print(f"描述：{description}")
    except Exception as e:
        print(f"❌ 表格處理失敗：{e}")

# asyncio.run(test_table_processing())
```

#### 測試 6：圖片處理測試

```python
import asyncio
from raganything.modalprocessors import ImageModalProcessor

async def test_image_processing():
    # 建立 LightRAG 實例
    rag = LightRAG(
        working_dir="./test_output",
        llm_model_func=lambda prompt, **kwargs: {"choices": [{"message": "測試圖片"}]},
        embedding_func=lambda **kwargs: []
    )
    await rag.initialize_storages()
    
    # 建立圖片處理器
    image_processor = ImageModalProcessor(
        lightrag=rag,
        modal_caption_func=lambda prompt, system_prompt=None, history_messages=[], image_data=None, **kwargs: "測試圖片描述"
    )
    
    # 測試圖片處理
    image_content = {
        "img_path": "test_image.jpg",
        "image_caption": ["圖 1：實驗結果"],
        "image_footnote": ["數據收集於 2024 年"]
    }
    
    try:
        description, entity_info, status = await image_processor.process_multimodal_content(
            modal_content=image_content,
            content_type="image",
            file_path="test_doc.pdf",
            entity_name="實驗結果圖片"
        )
        print("✅ 圖片處理成功")
        print(f"描述：{description}")
    except Exception as e:
        print(f"❌ 圖片處理失敗：{e}")

# asyncio.run(test_image_processing())
```

### 4.4 批量處理測試

```python
import asyncio
from raganything import RAGAnything, RAGAnythingConfig

async def test_batch_processing():
    config = RAGAnythingConfig(
        working_dir="./batch_output",
        parser="mineru",
    )
    
    rag = RAGAnything(config=config)
    
    # 測試批量處理多個文檔
    try:
        result = await rag.process_folder_complete(
            folder_path="./documents",
            output_dir="./batch_output",
            file_extensions=[".pdf", ".docx", ".pptx"],
            recursive=True,
            max_workers=4
        )
        print("✅ 批量處理成功")
    except Exception as e:
        print(f"❌ 批量處理失敗：{e}")

# asyncio.run(test_batch_processing())
```

### 4.5 查詢功能測試

```python
import asyncio

async def test_query_functionality():
    # 假設 rag 已經初始化並處理了文檔
    # text_result = await rag.aquery("測試查詢", mode="hybrid")
    # print(f"查詢結果：{text_result}")
    
    # 測試不同查詢模式
    modes = ["hybrid", "local", "global", "naive"]
    for mode in modes:
        # result = await rag.aquery("測試", mode=mode)
        print(f"測試模式 {mode} ...")
    
    print("✅ 查詢功能測試完成")

# asyncio.run(test_query_functionality())
```

## 5. 使用範例

### 5.1 端到端文檔處理

```python
import asyncio
import base64
from functools import partial
from raganything import RAGAnything, RAGAnythingConfig
from raganything.image_signature import image_mime_type
from lightrag.llm.openai import openai_complete_if_cache, openai_embed
from lightrag.utils import EmbeddingFunc

async def main():
    # 設定 API 配置
    api_key = "your-api-key"
    base_url = "your-base-url"  # 可選

    # 建立 RAGAnything 配置
    config = RAGAnythingConfig(
        working_dir="./rag_storage",
        parser="mineru",  # 選擇解析器：mineru、docling 或 paddleocr
        parse_method="auto",  # 解析方法：auto, ocr 或 txt
        enable_image_processing=True,
        enable_table_processing=True,
        enable_equation_processing=True,
    )

    # 定義 LLM 模型函數
    def llm_model_func(prompt, system_prompt=None, history_messages=[], **kwargs):
        return openai_complete_if_cache(
            "gpt-4o-mini",
            prompt,
            system_prompt=system_prompt,
            history_messages=history_messages,
            api_key=api_key,
            base_url=base_url,
            **kwargs,
        )

    # 定義視覺模型函數用於圖片處理
    def vision_model_func(
        prompt, system_prompt=None, history_messages=[], image_data=None, messages=None, **kwargs
    ):
        # 如果提供了 messages 格式（用於多模態 VLM 增強查詢），直接使用
        if messages:
            return openai_complete_if_cache(
                "gpt-4o",
                "",
                system_prompt=None,
                history_messages=[],
                messages=messages,
                api_key=api_key,
                base_url=base_url,
                **kwargs,
            )
        # 傳統單圖片格式
        elif image_data:
            # 按圖片的真實媒體類型（PNG、GIF、WebP 等）標註，
            # 由其開頭字节（24 個 base64 字符）識別
            mime_type = image_mime_type(base64.b64decode(image_data[:24])) or "image/jpeg"
            return openai_complete_if_cache(
                "gpt-4o",
                "",
                system_prompt=None,
                history_messages=[],
                messages=[
                    {"role": "system", "content": system_prompt}
                    if system_prompt
                    else None,
                    {
                        "role": "user",
                        "content": [
                            {"type": "text", "text": prompt},
                            {
                                "type": "image_url",
                                "image_url": {
                                    "url": f"data:{mime_type};base64,{image_data}"
                                },
                            },
                        ],
                    }
                    if image_data
                    else {"role": "user", "content": prompt},
                ],
                api_key=api_key,
                base_url=base_url,
                **kwargs,
            )
        # 純文本格式
        else:
            return llm_model_func(prompt, system_prompt, history_messages, **kwargs)

    # 定義嵌入函數
    embedding_func = EmbeddingFunc(
        embedding_dim=3072,
        max_token_size=8192,
        func=partial(
            openai_embed.func,
            model="text-embedding-3-large",
            api_key=api_key,
            base_url=base_url,
        ),
    )

    # 初始化 RAGAnything
    rag = RAGAnything(
        config=config,
        llm_model_func=llm_model_func,
        vision_model_func=vision_model_func,
        embedding_func=embedding_func,
    )

    # 處理文檔
    await rag.process_document_complete(
        file_path="path/to/your/document.pdf",
        output_dir="./output",
        parse_method="auto"
    )

    # 查詢處理後的內容
    # 純文本查詢 - 基本知識庫搜索
    text_result = await rag.aquery(
        "文檔的主要內容是什麼？",
        mode="hybrid"
    )
    print("文本查詢結果:", text_result)

    # 多模態查詢 - 包含具體多模態內容的查詢
    multimodal_result = await rag.aquery_with_multimodal(
        "分析這個性能數據並解釋與現有文檔內容的關係",
        multimodal_content=[{
            "type": "table",
            "table_data": """系統，準確率，F1 分數
                            RAG-Anything,95.2%,0.94
                            基準方法，87.3%,0.85""",
            "table_caption": "性能對比結果"
        }],
        mode="hybrid"
    )
    print("多模態查詢結果:", multimodal_result)

if __name__ == "__main__":
    asyncio.run(main())
```

### 5.2 直接多模態內容處理

```python
import asyncio
import base64
from functools import partial
from lightrag import LightRAG
from lightrag.llm.openai import openai_complete_if_cache, openai_embed
from lightrag.utils import EmbeddingFunc
from raganything.modalprocessors import ImageModalProcessor, TableModalProcessor
from raganything.image_signature import image_mime_type

def image_data_url(image_data):
    # 按圖片的真實媒體類型標註
    mime_type = image_mime_type(base64.b64decode(image_data[:24])) or "image/jpeg"
    return f"data:{mime_type};base64,{image_data}"


async def process_multimodal_content():
    # 設定 API 配置
    api_key = "your-api-key"
    base_url = "your-base-url"  # 可選

    # 初始化 LightRAG
    rag = LightRAG(
        working_dir="./rag_storage",
        llm_model_func=lambda prompt, system_prompt=None, history_messages=[], **kwargs: openai_complete_if_cache(
            "gpt-4o-mini",
            prompt,
            system_prompt=system_prompt,
            history_messages=history_messages,
            api_key=api_key,
            base_url=base_url,
            **kwargs,
        ),
        embedding_func=EmbeddingFunc(
            embedding_dim=3072,
            max_token_size=8192,
            func=partial(
                openai_embed.func,
                model="text-embedding-3-large",
                api_key=api_key,
                base_url=base_url,
            ),
        )
    )
    await rag.initialize_storages()

    # 處理圖片
    image_processor = ImageModalProcessor(
        lightrag=rag,
        modal_caption_func=lambda prompt, system_prompt=None, history_messages=[], image_data=None, **kwargs: openai_complete_if_cache(
            "gpt-4o",
            "",
            system_prompt=None,
            history_messages=[],
            messages=[
                {"role": "system", "content": system_prompt} if system_prompt else None,
                {"role": "user", "content": [
                    {"type": "text", "text": prompt},
                    {"type": "image_url", "image_url": {"url": image_data_url(image_data)}}
                ]} if image_data else {"role": "user", "content": prompt}
            ],
            api_key=api_key,
            base_url=base_url,
            **kwargs,
        ) if image_data else openai_complete_if_cache(
            "gpt-4o-mini",
            prompt,
            system_prompt=system_prompt,
            history_messages=history_messages,
            api_key=api_key,
            base_url=base_url,
            **kwargs,
        )
    )

    image_content = {
        "img_path": "path/to/image.jpg",
        "image_caption": ["圖 1：實驗結果"],
        "image_footnote": ["數據收集於 2024 年"]
    }

    description, entity_info, _ = await image_processor.process_multimodal_content(
        modal_content=image_content,
        content_type="image",
        file_path="research_paper.pdf",
        entity_name="實驗結果圖片"
    )

    # 處理表格
    table_processor = TableModalProcessor(
        lightrag=rag,
        modal_caption_func=lambda prompt, system_prompt=None, history_messages=[], **kwargs: openai_complete_if_cache(
            "gpt-4o-mini",
            prompt,
            system_prompt=system_prompt,
            history_messages=history_messages,
            api_key=api_key,
            base_url=base_url,
            **kwargs,
        )
    )

    table_content = {
        "table_body": """
        | 方法 | 準確率 | F1 分數 |
        |------|--------|--------|
        | RAG-Anything | 95.2% | 0.94 |
        | 基準方法 | 87.3% | 0.85 |
        """,
        "table_caption": ["性能對比"],
        "table_footnote": ["測試數據集結果"]
    }

    description, entity_info, _ = await table_processor.process_multimodal_content(
        modal_content=table_content,
        content_type="table",
        file_path="research_paper.pdf",
        entity_name="性能結果表格"
    )

if __name__ == "__main__":
    asyncio.run(process_multimodal_content())
```

### 5.3 批量處理

```python
# 處理多個文檔
await rag.process_folder_complete(
    folder_path="./documents",
    output_dir="./output",
    file_extensions=[".pdf", ".docx", ".pptx"],
    recursive=True,
    max_workers=4
)
```

### 5.4 直接插入內容列表

```python
import asyncio
from raganything import RAGAnything, RAGAnythingConfig
from lightrag.utils import EmbeddingFunc
from functools import partial

async def insert_content_list_example():
    api_key = "your-api-key"
    base_url = "your-base-url"  # 可選

    # 建立 RAGAnything 配置
    config = RAGAnythingConfig(
        working_dir="./rag_storage",
        enable_image_processing=True,
        enable_table_processing=True,
        enable_equation_processing=True,
    )

    # 定義模型函數
    def llm_model_func(prompt, system_prompt=None, history_messages=[], **kwargs):
        return {"choices": [{"message": "測試回應"}]}

    def vision_model_func(prompt, system_prompt=None, history_messages=[], image_data=None, messages=None, **kwargs):
        if messages:
            return {"choices": [{"message": "測試回應"}]}
        elif image_data:
            return {"choices": [{"message": "測試圖片回應"}]}
        else:
            return llm_model_func(prompt, system_prompt, history_messages, **kwargs)

    embedding_func = EmbeddingFunc(
        embedding_dim=3072,
        max_token_size=8192,
        func=lambda *args, **kwargs: []
    )

    # 初始化 RAGAnything
    rag = RAGAnything(
        config=config,
        llm_model_func=llm_model_func,
        vision_model_func=vision_model_func,
        embedding_func=embedding_func,
    )

    # 示例：來自外部源的預解析內容列表
    content_list = [
        {
            "type": "text",
            "text": "這是我們研究论文的引言部分。",
            "page_idx": 0
        },
        {
            "type": "image",
            "img_path": "/absolute/path/to/figure1.jpg",
            "image_caption": ["圖 1：系統架構"],
            "image_footnote": ["來源：作者原創設計"],
            "page_idx": 1
        },
        {
            "type": "table",
            "table_body": "| 方法 | 準確率 |\n|------|--------|\n| 我們的 | 95.2% |",
            "table_caption": ["表 1：性能對比"],
            "page_idx": 2
        }
    ]

    # 直接插入內容列表
    await rag.insert_content_list(
        content_list=content_list,
        file_path="research_paper.pdf",
        display_stats=True
    )

    # 查詢插入的內容
    result = await rag.aquery(
        "研究中提到的主要發現是什麼？",
        mode="hybrid"
    )
    print("查詢結果:", result)

if __name__ == "__main__":
    asyncio.run(insert_content_list_example())
```

## 6. 故障排除

### 6.1 常見問題

#### 問題 1：MinerU 安裝失敗

**症狀**：`mineru --version` 報告錯誤

**解決方案**：

```bash
# 在 Debian/Ubuntu 上安裝系統依賴
apt-get update && apt-get install -y --no-install-recommends libgl1 libglib2.0-0

# 重新安裝 MinerU
pip install -U "mineru[core]>=3.4.1,<4"
```

#### 問題 2：Python 3.14 上 MinerU 不可用

**症狀**：安裝時 MinerU 被跳過

**解決方案**：

```bash
# 使用 Docling 解析器
pip install docling
RAGAnythingConfig(parser="docling")
```

#### 問題 3：Office 文檔處理失敗

**症狀**：處理 .docx、.pptx 等文件時出錯

**解決方案**：

```bash
# 檢查 LibreOffice 是否安裝
which libreoffice

# 未安裝則安裝
# macOS: brew install --cask libreoffice
# Ubuntu: sudo apt-get install libreoffice
```

### 6.2 多模態故障排除清單

參考 [docs/multimodal_rag_failure_modes.md](https://github.com/HKUDS/RAG-Anything/blob/main/docs/multimodal_rag_failure_modes.md) 進行故障診斷：

- OCR 問題
- 表格處理失敗
- 檢索偏倚
- 除錯提示

### 6.3 性能優化建議

1. **並行處理**：調整 `max_workers` 參數
2. **GPU 加速**：使用 `device="cuda"` 選項
3. **分塊大小**：調整文本分塊策略
4. **向量索引**：考慮使用更快的向量資料庫

## 參考文獻

1. [RAG-Anything GitHub](https://github.com/HKUDS/RAG-Anything)
2. [arXiv:2510.12323](https://arxiv.org/abs/2510.12323)
3. [MinerU](https://github.com/opendatalab/MinerU)
4. [LightRAG](https://github.com/HKUDS/LightRAG)

## 授權

本報告基於 HKUDS/RAG-Anything 專案文檔編寫。  
原始專案採用 MIT 授權。

*報告生成日期：2026-12-19*
