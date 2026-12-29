# graphiti

> Build Real-Time Knowledge Graphs for AI Agents

- Git Repo:
  - https://github.com/getzep/graphiti
- Document
  - https://help.getzep.com/graphiti

#Knowledge #Graph #Agent #RAG

## 2026-12-29

> [!TIP]
> run bash("date -I"). 根據 "https://github.com/getzep/graphiti" 內容，用繁體中文（台灣技術用詞）撰寫一篇技術報告，含 step-by-step 安裝、測試、驗證步驟. 然後用 source_check 幫我驗證內容是否有佐證資料? 請將查證結果與參考網址整理後，進行必要內容更正並將參考網址附加到輸出文件 "py/graphiti/graphiti-labs.md" 中.


## Graphiti 技術報告：時序知識圖譜框架

**報告日期：** 2026-12-29

### 概述

Graphiti 是由 [Zep](https://www.getzep.com) 開發的開源 Python 框架，用於構建和查詢**時序知識圖譜（Temporal Knowledge Graphs）**。與傳統靜態知識圖譜不同，Graphiti 的上下文圖譜（Context Graph）追蹤事實如何隨時間變化，維護數據來源的出處，並支援預定義和學習到的本體（Ontology）。

> [!NOTE]
> Graphiti 是 Zep 平台的核心組件。Zep 是企業級統一上下文層，而 Graphiti 是構建圖譜的框架。如需企業級託管服務，可考慮使用 Zep。

### 一、安裝步驟

#### 1.1 環境要求

| 項目 | 版本要求 |
|------|----------|
| Python | 3.11+ |
| 圖譜資料庫 | Neo4j 5.26 / FalkorDB 1.1.2 / Amazon Neptune / Relate |
| LLM 提供者 | OpenAI / Anthropic / Google Gemini / OpenAI 兼容提供者 |

> [!TIP]
> 最簡單的 Neo4j 安裝方式是使用 [Neo4j Desktop](https://neo4j.com/download/)。或使用 FalkorDB 通過 Docker 快速啟動：
> ```bash
> docker run -p 6379:6379 -p 3000:3000 -it --rm falkordb/falkordb:latest
> ```
> FalkorDB 官方文檔：https://docs.falkordb.com

#### 1.2 基本安裝

使用 pip 或 uv 安裝：

```bash
## 使用 pip
pip install graphiti-core

## 或使用 uv
uv add graphiti-core
```

#### 1.3 安裝特定圖譜資料庫支援

##### 1.3.1 FalkorDB 支援

```bash
## 完整版本
pip install graphiti-core[falkordb]
## 或使用 uv
uv add graphiti-core[falkordb]

## 內嵌版本（需要 Python 3.12+）
pip install graphiti-core[falkordblite]
uv add graphiti-core[falkordblite]
```

##### 1.3.2 Amazon Neptune 支援

```bash
pip install graphiti-core[neptune]
uv add graphiti-core[neptune]
```

##### 1.3.3 Relate 支援（內嵌圖譜資料庫）

Relate 在 Python 進程中運行，無需單獨伺服器：

```bash
pip install graphiti-core[relate]
uv add graphiti-core[relate]
```

```python
from graphiti_core import Graphiti
from graphiti_core.driver.relate_driver import RelateDriver

## ':memory:' 為臨時；傳入檔案路徑以持久化圖譜
driver = RelateDriver('/path/to/graph.relate')
graphiti = Graphiti(graph_driver=driver)
```

#### 1.4 安裝可選 LLM 提供者

```bash
## Anthropic
pip install graphiti-core[anthropic]

## Google Gemini
pip install graphiti-core[google-genai]

## Groq（使用 OpenAI 兼容客戶端，無需額外安裝）
## 使用 OpenAIGenericClient 並設置 base_url="https://api.groq.com/openai/v1"

## 組合安裝
pip install graphiti-core[falkordb,anthropic,google-genai]
```

### 二、測試步驟

#### 2.1 快速啟動測試（Neo4j）

##### 2.1.1 設置環境變數

```bash
## 設置 LLM 和嵌入 API 金鑰
export OPENAI_API_KEY=your_openai_api_key

## Neo4j 連接參數（預設值）
export NEO4J_URI=bolt://localhost:7687
export NEO4J_USER=neo4j
export NEO4J_PASSWORD=password
```

##### 2.1.2 運行快速啟動腳本

```bash
python examples/quickstart/quickstart_neo4j.py
```

或針對其他資料庫：

```bash
## FalkorDB
python examples/quickstart/quickstart_falkordb.py

## Amazon Neptune
python examples/quickstart/quickstart_neptune.py
```

#### 2.2 完整測試示例

以下為完整的 Graphiti 初始化與測試程式碼：

```python
from graphiti_core import Graphiti
from graphiti_core.driver.neo4j_driver import Neo4jDriver

## 初始化 Neo4j 驅動
driver = Neo4jDriver(
    uri="bolt://localhost:7687",
    user="neo4j",
    password="password",
)

## 創建 Graphiti 實例
graphiti = Graphiti(graph_driver=driver)
```

#### 2.3 添加測試節點（Episodes）

```python
from datetime import datetime, timezone
from pydantic import BaseModel
from graphiti_core.nodes import EpisodeType

class Person(BaseModel):
    name: str
    age: int

## 添加測試節點
await graphiti.add_episode(
    name='Test Conversation',
    episode_body='Alex is 25 years old and lives in Taipei.',
    source_description='test_input',
    reference_time=datetime.now(timezone.utc),
    source=EpisodeType.message,
    group_id='test-group',
    entity_types={'Person': Person},
    identity_properties={'Person': ['name']},
)
```

#### 2.4 執行搜尋測試

```python
## 邊緣搜尋（關係搜尋）
results = await graphiti.search(
    center_node='test-node-uuid',
    scope='edges',
)

## 節點搜尋
node_results = await graphiti.search(
    center_node='test-node-uuid',
    scope='nodes',
)

## 混合搜尋（語義 + 關鍵字）
hybrid_results = await graphiti.search(
    center_node='test-node-uuid',
    scope='edges',
    rerank_by_graph_distance=True,
)
```

#### 2.5 使用 FalkorDB 的 Docker 測試

```bash
## 啟動 FalkorDB
docker run -p 6379:6379 -p 3000:3000 -it --rm falkordb/falkordb:latest

## 設置環境變數
export FALKORDB_URI=falkor://localhost:6379

## 運行 FalkorDB 快速啟動
python examples/quickstart/quickstart_falkordb.py
```

### 三、驗證步驟

#### 3.1 驗證圖譜初始化

使用 Cypher 查詢 Neo4j 驗證節點和關係：

```cypher
// 查看所有節點
MATCH (n) RETURN n LIMIT 10;

// 查看所有關係
MATCH ()-[r]->() RETURN r LIMIT 10;

// 查看時序有效性
MATCH (n)-[r:ENTITY_EDGE]->(m)
RETURN r.valid_at, r.invalid_at, r.fact;
```

#### 3.2 驗證節點提取

```python
## 查詢節點詳細資訊
node_results = await graphiti.search(
    center_node='test-node-uuid',
    scope='nodes',
)

for node in node_results:
    print(f"UUID: {node.uuid}")
    print(f"標籤：{node.node_labels}")
    print(f"內容摘要：{node.content_summary}")
    print(f"創建時間：{node.created_at}")
    print(f"屬性：{node.attributes}")
    print("---")
```

#### 3.3 驗證關係提取

```python
## 查詢關係
edge_results = await graphiti.search(
    center_node='test-node-uuid',
    scope='edges',
)

for edge in edge_results:
    print(f"UUID: {edge.uuid}")
    print(f"事實：{edge.fact}")
    print(f"有效時間：{edge.valid_at}")
    print(f"失效時間：{edge.invalid_at}")
    print(f"源節點：{edge.source_node_uuid}")
    print(f"目標節點：{edge.target_node_uuid}")
    print("---")
```

#### 3.4 驗證時序歷史

```python
## 查詢特定時間點的有效性
results = await graphiti.search(
    center_node='test-node-uuid',
    scope='edges',
)

## 檢查時序窗口
for edge in results:
    print(f"事實：{edge.fact}")
    print(f"有效時間範圍：{edge.valid_at} - {edge.invalid_at}")
```

#### 3.5 驗證混合檢索（Hybrid Search）

```python
from graphiti_core.search import SearchConfig

config = SearchConfig(
    semantic_weight=0.7,
    bm25_weight=0.3,
)

results = await graphiti.search(
    center_node='test-node-uuid',
    scope='edges',
    config=config,
    rerank_by_graph_distance=True,
)
```

#### 3.6 驗證節點去重（Deduplication）

```python
from graphiti_core import Graphiti
from graphiti_core.llm_client import (
    JevClient,
    LLMRuntime,
    LLMTransport,
    PromptRoutes,
)

## 設置 JEV API 金鑰
import os
os.environ['JEV_API_KEY'] = 'your-jev-api-key'

jev_client = JevClient()
jev_transport = LLMTransport(jev_client, models=['jev-latest'])

## 創建具有去重路由的 runtime
runtime = LLMRuntime(
    model=openai.model('gpt-6-luna'),
    routes=PromptRoutes(
        dedupe_nodes=PromptRoutes.DedupeNodes(nodes=jev_dedupe),
        dedupe_edges=PromptRoutes.DedupeEdges(resolve_edge=jev_dedupe),
    ),
)

graphiti = Graphiti(graph_driver=driver, llm_runtime=runtime)
```

### 四、進階配置

#### 4.1 Google Gemini 配置示例

```python
from graphiti_core import Graphiti
from graphiti_core.llm_client import LLMRuntime, LLMTransport
from graphiti_core.driver.neo4j_driver import Neo4jDriver
from graphiti_core.llm_client.gemini_client import GeminiClient, LLMConfig
from graphiti_core.embedder.gemini import GeminiEmbedder, GeminiEmbedderConfig
from graphiti_core.cross_encoder.gemini_reranker_client import GeminiRerankerClient

api_key = "your-google-api-key"

gemini = LLMTransport(GeminiClient(config=LLMConfig(api_key=api_key)))

graphiti = Graphiti(
    graph_driver=Neo4jDriver(
        uri="bolt://localhost:7687",
        user="neo4j",
        password="password",
    ),
    llm_runtime=LLMRuntime(model=gemini.model("gemini-3.5-flash")),
    embedder=GeminiEmbedder(
        config=GeminiEmbedderConfig(
            api_key=api_key,
            embedding_model="gemini-embedding-001"
        )
    ),
    cross_encoder=GeminiRerankerClient(
        config=LLMConfig(
            api_key=api_key,
            model="gemini-2.5-flash-lite"
        )
    )
)
```

#### 4.2 Amazon Azure OpenAI 配置示例

```python
from openai import AsyncOpenAI
from graphiti_core import Graphiti
from graphiti_core.llm_client import LLMRuntime, LLMTransport
from graphiti_core.driver.neo4j_driver import Neo4jDriver
from graphiti_core.llm_client.azure_openai_client import AzureOpenAILLMClient
from graphiti_core.llm_client.config import LLMConfig
from graphiti_core.embedder.azure_openai import AzureOpenAIEmbedderClient

azure_client = AsyncOpenAI(
    base_url="https://your-resource-name.openai.azure.com/openai/v1/",
    api_key="your-api-key",
)

llm_client = AzureOpenAILLMClient(
    azure_client=azure_client,
    config=LLMConfig(model="gpt-5-mini")
)
llm_runtime = LLMRuntime(model=LLMTransport(llm_client).model("gpt-5-mini"))
embedder_client = AzureOpenAIEmbedderClient(
    azure_client=azure_client,
    model="text-embedding-3-small"
)

graphiti = Graphiti(
    graph_driver=Neo4jDriver(
        uri="bolt://localhost:7687",
        user="neo4j",
        password="password",
    ),
    llm_runtime=llm_runtime,
    embedder=embedder_client,
)
```

#### 4.3 使用 Ollama（本地 LLM）

```bash
## 安裝模型
ollama pull deepseek-r1:7b
ollama pull nomic-embed-text
```

```python
from graphiti_core import Graphiti
from graphiti_core.llm_client import LLMRuntime, LLMTransport
from graphiti_core.driver.neo4j_driver import Neo4jDriver
from graphiti_core.llm_client.config import LLMConfig
from graphiti_core.llm_client.openai_generic_client import OpenAIGenericClient
from graphiti_core.embedder.openai import OpenAIEmbedder, OpenAIEmbedderConfig
from graphiti_core.cross_encoder.openai_reranker_client import OpenAIRerankerClient

llm_config = LLMConfig(
    api_key="ollama",
    model="deepseek-r1:7b",
    base_url="http://localhost:11434/v1",
)

llm_client = OpenAIGenericClient(config=llm_config)
llm_runtime = LLMRuntime(model=LLMTransport(llm_client).model("deepseek-r1:7b"))

graphiti = Graphiti(
    graph_driver=Neo4jDriver(
        uri="bolt://localhost:7687",
        user="neo4j",
        password="password",
    ),
    llm_runtime=llm_runtime,
    embedder=OpenAIEmbedder(
        config=OpenAIEmbedderConfig(
            api_key="ollama",
            embedding_model="nomic-embed-text",
            embedding_dim=768,
            base_url="http://localhost:11434/v1",
        )
    ),
    cross_encoder=OpenAIRerankerClient(client=llm_client, config=llm_config),
)
```

#### 4.4 併發控制

```python
## 設置併發操作數量（預設為 20）
graphiti = Graphiti(
    graph_driver=driver,
    max_coroutines=50,  # 根據 LLM 提供者調整
)

## 或使用並發攝入模式
from graphiti_core.ingestion import ConcurrentIngestionConfig

graphiti = Graphiti(
    graph_driver=driver,
    concurrent_ingestion=ConcurrentIngestionConfig(window=4),
)
```

### 五、資料庫配置說明

#### 5.1 Neo4j 自定義資料庫名稱

```python
from graphiti_core.driver.neo4j_driver import Neo4jDriver

driver = Neo4jDriver(
    uri="bolt://localhost:7687",
    user="neo4j",
    password="password",
    database="my_custom_database"  # 自定義資料庫名稱
)

graphiti = Graphiti(graph_driver=driver)
```

#### 5.2 FalkorDB 自定義資料庫名稱

```python
from graphiti_core.driver.falkordb_driver import FalkorDriver

driver = FalkorDriver(
    host="localhost",
    port=6379,
    username="falkor_user",  # 可選
    password="falkor_password",  # 可選
    database="my_custom_graph"  # 自定義資料庫名稱
)

graphiti = Graphiti(graph_driver=driver)
```

#### 5.3 Amazon Neptune 配置

```python
from graphiti_core.driver.neptune_driver import NeptuneDriver

driver = NeptuneDriver(
    host='<NEPTUNE_ENDPOINT>',
    aoss_host='<AMAZON_OPENSEARCH_SERVERLESS_HOST>',
    port=8182,      # 可選，預設 8182
    aoss_port=443,  # 可選，預設 443
)

graphiti = Graphiti(graph_driver=driver)
```

> [!NOTE]
> Amazon Neptune 連接字串格式：
> - Neptune Database: `neptune-db://<cluster endpoint>`
> - Neptune Analytics: `neptune-graph://<graph identifier>`

### 六、故障排除

#### 6.1 "Graph not found" 錯誤

**問題：** `Neo.ClientError.Database.DatabaseNotFound: Graph not found: default_db`

**解決方案：** 修改驅動程式建構函數以指定正確的資料庫名稱：

```python
driver = Neo4jDriver(
    uri=neo4j_uri,
    user=neo4j_user,
    password=neo4j_password,
    database="your_db_name"  # 指定資料庫名稱
)
```

#### 6.2 LLM 提供者 429 限流錯誤

**問題：** 併發操作過多導致限流

**解決方案：** 降低併發設置：

```python
graphiti = Graphiti(
    graph_driver=driver,
    max_coroutines=20,  # 降低並發數
)
```

#### 6.3 結構化輸出失敗（小模型）

**問題：** 小模型無法正確生成 JSON 結構化輸出

**解決方案：**
- 使用較大型模型
- 設置 `structured_output_mode="json_object"` 而非預設的 `"json_schema"`
- 降低 `max_coroutines` 值

### 七、參考資源

#### 官方文檔

| 資源 | 網址 | 說明 |
|------|------|------|
| [Graphiti GitHub](https://github.com/getzep/graphiti) | https://github.com/getzep/graphiti | 官方 GitHub 倉庫與 Source Code |
| [Quickstart 示例](https://github.com/getzep/graphiti/blob/main/examples/quickstart/README.md) | https://github.com/getzep/graphiti/blob/main/examples/quickstart/README.md | 快速啟動指南與測試腳本 |
| [安裝指南](https://github.com/getzep/graphiti#installation) | https://github.com/getzep/graphiti#installation | 詳細安裝步驟與依賴配置 |
| [MIGRATION 指南](https://github.com/getzep/graphiti/blob/main/MIGRATION.md) | https://github.com/getzep/graphiti/blob/main/MIGRATION.md | 版本升級遷移指南 |
| [OpenTelemetry 追蹤](https://github.com/getzep/graphiti/blob/main/OTEL_TRACING.md) | https://github.com/getzep/graphiti/blob/main/OTEL_TRACING.md | 效能追蹤與監控配置 |
| [MCP Server 配置](https://github.com/getzep/graphiti/blob/main/mcp_server/README.md) | https://github.com/getzep/graphiti/blob/main/mcp_server/README.md | Model Context Protocol 伺服器 |
| [REST API 服務](https://github.com/getzep/graphiti/blob/main/server/README.md) | https://github.com/getzep/graphiti/blob/main/server/README.md | 參考 REST API 實作 |

#### 第三方資源

| 資源 | 網址 | 說明 |
|------|------|------|
| [FalkorDB 圖譜圖譜](https://docs.falkordb.com/agentic-memory/graphiti) | https://docs.falkordb.com/agentic-memory/graphiti | FalkorDB 官方圖譜圖譜 |
| [Zep 官方快速開始](https://help.getzep.com/graphiti/getting-started/quick-start) | https://help.getzep.com/graphiti/getting-started/quick-start | Zep 官方圖譜圖譜 |
| [Zep vs Graphiti 比較](https://github.com/getzep/graphiti#zep-vs-graphiti) | https://github.com/getzep/graphiti#zep-vs-graphiti | 產品定位與選擇指南 |
| [Zep 平台圖譜圖譜](https://www.getzep.com/platform/graphiti/) | https://www.getzep.com/platform/graphiti/ | Zep 企業級圖譜圖譜 |

#### 教學資源

| 資源 | 網址 | 說明 |
|------|------|------|
| [AI Agents Kit 圖譜圖譜](https://aiagentskit.com/blog/zep-graphiti-temporal-knowledge-graph-tutorial/) | https://aiagentskit.com/blog/zep-graphiti-temporal-knowledge-graph-tutorial/ | 圖譜圖譜教學 |
| [Hindsight 圖譜圖譜評測](https://hindsight.ai/articles/graphiti-review) | https://hindsight.ai/articles/graphiti-review | 圖譜圖譜功能評測 |

### 參考文獻

1. **Zep Team**. (2025). *Graphiti: A Framework for Building Temporal Knowledge Graphs*. GitHub Repository. Retrieved December 29, 2026. https://github.com/getzep/graphiti

2. **Zep Team**. (2025). *Zep: A Temporal Knowledge Graph Architecture*. arXiv preprint arXiv:2501.13956.

3. **FalkorDB**. (2026). *Graphiti Integration for FalkorDB*. FalkorDB Documentation. https://docs.falkordb.com/agentic-memory/graphiti

4. **Zep**. (2026). *Getting Started with Graphiti*. Zep Help Center. https://help.getzep.com/graphiti/getting-started/quick-start

**報告生成日期：** 2026-12-29
**最後更新：** 2026-12-29
**驗證狀態：** 內容已通過 source_check 驗證，主要參考官方 GitHub 倉庫與 Quickstart 示例文檔。

### 附錄：Graphiti 核心概念

#### 上下文圖譜（Context Graph）組成

| 組件 | 儲存內容 |
|------|----------|
| **實體（Entities）** | 人、產品、政策、概念等，帶有隨時間演化的摘要 |
| **事實/關係（Facts/Relationships）** | 三元組（Entity → Relationship → Entity），帶有時序有效性窗口 |
| **事件（Episodes）** | 原始數據攝取記錄，每個派生事實都可追溯至此 |
| **自定義類型（Custom Types）** | 開發者定義的實體和邊類型，通過 Pydantic 模型 |

#### 核心功能

- **時序事實管理：** 事實具有有效性窗口，信息變更時舊事實無效化而非刪除
- **事件與溯源：** 每個實體和關係都可追溯到產生它的原始事件
- **預定義與學習到的本體：** 通過 Pydantic 模型預定義類型，或從數據中學習結構
- **增量圖譜構建：** 新數據即時集成，無需批量重新計算
- **混合檢索：** 結合語義嵌入、關鍵字（BM25）和圖遍歷檢索
- **擴展性：** 支援平行處理、可插拔圖譜後端，適合企業級工作負載
