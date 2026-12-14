# QVAC 技術報告

**生成時間**: 2026-12-13  
**來源**: [tetherto/qvac](https://github.com/tetherto/qvac)

## 1. 產品概述

**QVAC** (Quantum Vector AI Computing) 是一套本地化 AI 運算框架，允許用戶在 Linux、macOS、Windows、Android 和 iOS 平台上運行開源 AI 模型，無需依賴雲端服務或第三方 API。

### 核心特性

- **本地優先 (Local-first)**：在消費級硬體上優化推論，支援離線運行
- **隱私與控制**：數據本地化，無需上傳至雲端
- **跨平台統一 SDK**：JavaScript/TypeScript 或 Python 單一程式碼庫
- **全方位 AI 能力**：涵蓋文字生成、嵌入向量、RAG、微調、多模態、圖像生成、音訊處理、語音識別、文字轉語音等
- **對等網路 (P2P)**：透過分散式模型註冊表，直接從對等節點下載 AI 模型

### 提供的套件

| 套件名稱 | 用途 |
|---------|------|
| `@qvac/sdk` | JavaScript/TypeScript SDK |
| `tetherto-qvac-sdk` | Python SDK |
| `@qvac/cli` | CLI 工具及 HTTP Server |

## 2. 安裝步驟

### 2.1 環境預設

根據平台選擇對應的安裝方式：

- **JavaScript/TypeScript**: Node.js 18+
- **Python**: Python 3.8+
- **HTTP Server**: Node.js 18+

### 2.2 JavaScript/TypeScript SDK 安裝

#### 步驟 1: 建立專案目錄

```bash
mkdir qvac-examples
cd qvac-examples
npm init -y && npm pkg set type=module
```

#### 步驟 2: 安裝 SDK

```bash
npm i @qvac/sdk
```

#### 步驟 3: 建立設定檔案 `qvac.config.json`

```json
{
  "loggerConsoleOutput": true,
  "loggerLevel": "info"
}
```

此設定啟用客戶端和伺服器日誌輸出，方便除錯。

#### 步驟 4: 驗證安裝

```bash
node -e "import('@qvac/sdk').then(m => console.log('SDK 已安裝:', m))"
```

### 2.3 Python SDK 安裝

#### 步驟 1: 建立虛擬環境

```bash
mkdir qvac-examples-py
cd qvac-examples-py
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
.venv\Scripts\activate      # Windows
```

#### 步驟 2: 安裝套件

```bash
pip install tetherto-qvac-sdk \
  -f https://github.com/tetherto/qvac/releases/expanded_assets/sdk-v<version>
```

**注意**: 替換 `<version>` 為實際的版本號（例如 `sdk-v0.17.0`）。Python SDK 為自包含套件，包含 QVAC worker 和 Bare runtime，無需 Node.js。

#### 步驟 3: 驗證安裝

```bash
python -c "from tetherto.qvac_sdk import Client; print('Python SDK 已安裝')"
```

### 2.4 CLI 工具及 HTTP Server 安裝

#### 全局安裝 CLI

```bash
npm install -g @qvac/cli
```

此命令同時會安裝 `@qvac/sdk` 作為依存套件。

#### 驗證 CLI 安裝

```bash
qvac --version
```

## 3. 測試步驟

### 3.1 JavaScript/TypeScript SDK 測試

#### 步驟 1: 建立測試檔案 `quickstart.js`

```javascript
import { loadModel, LLAMA_3_2_1B_INST_Q4_0, completion, unloadModel } from '@qvac/sdk';

const modelId = await loadModel({
  modelSrc: LLAMA_3_2_1B_INST_Q4_0,
  onProgress: (p) => {
    const mb = (n) => (n / 1e6).toFixed(1);
    const line = `▸ Downloading ${p.percentage.toFixed(0)}% (${mb(p.downloaded)}/${mb(p.total)} MB)`;
    process.stderr.write(process.stderr.isTTY ? `\r${line}` : `${line}\n`);
    if (p.percentage >= 100) process.stderr.write('\n');
  },
});

const history = [{ role: 'user', content: 'Explain quantum computing in one sentence' }];
const result = completion({ modelId, history, stream: true });
for await (const token of result.tokenStream) {
  process.stdout.write(token);
}

await unloadModel({ modelId });
```

#### 步驟 2: 執行測試

```bash
QVAC_CONFIG_PATH=./qvac.config.json node quickstart.js
```

#### 預期結果

1. **模型下載**: 首次運行會自動下載指定的模型檔案
2. **推論輸出**: 模型回應會以串流方式逐字元輸出至終端
3. **記憶體釋放**: 程式結束時自動釋放模型資源

#### 測試檢查清單

- [ ] 模型成功下載
- [ ] 串流回應正常輸出
- [ ] 記憶體釋放無洩漏
- [ ] 日誌輸出符合預期

### 3.2 Python SDK 測試

#### 步驟 1: 建立測試檔案 `quickstart.py`

```python
import asyncio
import sys

from tetherto.qvac_sdk import Client, completion, load_model, unload_model
from tetherto.qvac_sdk.models import LLAMA_3_2_1B_INST_Q4_0


def print_progress(p):
    line = f"▸ Downloading {p.percentage:.0f}% ({p.downloaded / 1e6:.1f}/{p.total / 1e6:.1f} MB)"
    print(line, end="\r" if sys.stderr.isatty() else "\n", file=sys.stderr)
    if p.percentage >= 100:
        print(file=sys.stderr)


async def main():
    async with Client() as client:
        t = client.transport
        try:
            model_id = await load_model(
                t, model_src=LLAMA_3_2_1B_INST_Q4_0, on_progress=print_progress
            )
            run = completion(
                t,
                model_id=model_id,
                history=[
                    {"role": "user", "content": "Explain quantum computing in one sentence"},
                ],
            )
            async for event in run.events:
                if event.type == "contentDelta":
                    sys.stdout.write(event.text)
                    sys.stdout.flush()
            print()
            await unload_model(t, model_id)
        except Exception as error:
            print(f"✖ {error}", file=sys.stderr)
            return 1
    return 0


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

#### 步驟 2: 執行測試

```bash
python quickstart.py
```

#### 預期結果

同 JavaScript 版本，模型下載後輸出串流回應。

### 3.3 HTTP Server 測試

#### 步驟 1: 建立伺服器設定 `qvac.config.json`

```json
{
  "serve": {
    "models": {
      "my-llm": {
        "model": "QWEN3_600M_INST_Q4",
        "default": true,
        "config": { "ctx_size": 8192 }
      }
    }
  }
}
```

#### 步驟 2: 啟動伺服器

```bash
qvac serve openai
```

預設綁定至 `127.0.0.1:11435`，模型首次啟動時會自動下載並載入記憶體。

#### 步驟 3: 使用 curl 測試

```bash
curl http://localhost:11435/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "my-llm",
    "messages": [{"role": "user", "content": "Explain quantum computing in one sentence"}]
  }'
```

#### 步驟 4: 測試串流模式

```bash
curl http://localhost:11435/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "my-llm",
    "messages": [{"role": "user", "content": "Explain quantum computing in one sentence"}],
    "stream": true
  }'
```

#### 預期結果

1. **JSON 回應**: 返回包含模型回答的單一 JSON 物件
2. **串流模式**: 以 Server-Sent Events (SSE) 格式返回逐字元輸出
3. **模型預載**: 模型在首次啟動時已預載入記憶體

## 4. 驗證步驟

### 4.1 SDK 功能驗證

#### JavaScript/TypeScript 驗證項目

```javascript
import { loadModel, completion, unloadModel } from '@qvac/sdk';

// 驗證 1: 模型載入
try {
  const modelId = await loadModel({
    modelSrc: 'QWEN3_600M_INST_Q4',
  });
  console.log('✓ 模型載入成功:', modelId);
} catch (error) {
  console.error('✖ 模型載入失敗:', error.message);
  process.exit(1);
}

// 驗證 2: 基本推論
try {
  const result = await completion({
    modelId,
    history: [{ role: 'user', content: 'Hello, how are you?' }],
  });
  console.log('✓ 推論成功:', result.text);
} catch (error) {
  console.error('✖ 推論失敗:', error.message);
  process.exit(1);
}

// 驗證 3: 模型釋放
await unloadModel({ modelId });
console.log('✓ 模型釋放成功');
```

#### Python 驗證項目

```python
from tetherto.qvac_sdk import Client, load_model, completion, unload_model
from tetherto.qvac_sdk.models import QWEN3_600M_INST_Q4

async def verify():
    async with Client() as client:
        t = client.transport
        model_id = await load_model(t, model_src=QWEN3_600M_INST_Q4)
        print('✓ 模型載入成功:', model_id)
        
        result = await completion(t, model_id=model_id, history=[
            {"role": "user", "content": "Hello, how are you?"}
        ])
        print('✓ 推論成功:', result.text)
        
        await unload_model(t, model_id)
        print('✓ 模型釋放成功')

asyncio.run(verify())
```

### 4.2 HTTP Server 驗證

#### 驗證項目 1: 基本 API 請求

```bash
# 檢查 API 可用性
curl -X GET http://localhost:11435/v1/models

# 預期回應格式
{
  "object": "list",
  "data": [
    {
      "id": "my-llm",
      "object": "model",
      "created": 1234567890,
      "owned_by": "qvac"
    }
  ]
}
```

#### 驗證項目 2: 聊天完成 API

```bash
curl http://localhost:11435/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "my-llm",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "What is machine learning?"}
    ]
  }' | jq

# 預期回應
{
  "id": "chat-cm-xxx",
  "object": "chat.completion",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Machine learning is a subset of artificial intelligence..."
      },
      "finish_reason": "stop"
    }
  ]
}
```

#### 驗證項目 3: 串流模式

```bash
curl http://localhost:11435/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "my-llm",
    "messages": [{"role": "user", "content": "What is AI?"}],
    "stream": true
  }' | head -20
```

#### 驗證項目 4: 使用 OpenAI 相容工具測試

可測試的 OpenAI 相容工具：
- **OpenCode**: GitHub 上的 AI 開發助手
- **OpenClaw**: 程式碼生成工具

設定步驟：
1. 開啟工具的模型提供者設定
2. 新增 OpenAI 相容提供者
3. 基本 URL: `http://localhost:11435/v1`
4. API Key: 任意字串（例如 `sk-xxx`）
5. 模型名稱: `my-llm`

### 4.3 跨平台驗證

#### 不同平台的驗證項目

| 平台 | SDK | HTTP Server |
|-----|-----|------------|
| Linux | ✓ | ✓ |
| macOS | ✓ | ✓ |
| Windows | ✓ | ✓ |
| Android | ✓ | - |
| iOS | ✓ | - |

**注意**: 移動設備（Android/iOS）僅支援 SDK，不支援 HTTP Server。

### 4.4 效能測試

#### JavaScript 效能測試

```javascript
import { loadModel, completion, unloadModel } from '@qvac/sdk';

const modelId = await loadModel({
  modelSrc: 'LLAMA_3_2_1B_INST_Q4_0',
});

const prompts = [
  'Explain quantum computing in one sentence.',
  'What is machine learning?',
  'Write a short story about AI.',
];

const times = [];
for (const prompt of prompts) {
  const startTime = Date.now();
  const result = await completion({
    modelId,
    history: [{ role: 'user', content: prompt }],
  });
  const endTime = Date.now();
  times.push(endTime - startTime);
  console.log(`Prompt: ${prompt}`);
  console.log(`Response: ${result.text}`);
  console.log(`Time: ${endTime - startTime}ms`);
}

await unloadModel({ modelId });
console.log(`Average time: ${times.reduce((a, b) => a + b, 0) / times.length}ms`);
```

#### Python 效能測試

```python
from tetherto.qvac_sdk import Client, load_model, completion, unload_model
from tetherto.qvac_sdk.models import LLAMA_3_2_1B_INST_Q4_0
import asyncio
import time

async def performance_test():
    async with Client() as client:
        t = client.transport
        model_id = await load_model(t, model_src=LLAMA_3_2_1B_INST_Q4_0)
        
        prompts = [
            'Explain quantum computing in one sentence.',
            'What is machine learning?',
            'Write a short story about AI.',
        ]
        
        times = []
        for prompt in prompts:
            start = time.time()
            result = await completion(t, model_id=model_id, history=[
                {"role": "user", "content": prompt}
            ])
            end = time.time()
            times.append(end - start)
            print(f"Prompt: {prompt}")
            print(f"Response: {result.text}")
            print(f"Time: {(end - start)*1000:.0f}ms")
        
        await unload_model(t, model_id)
        print(f"Average time: {sum(times)/len(times)*1000:.0f}ms")

asyncio.run(performance_test())
```

#### 預期效能指標

- **模型載入時間**: 取決於模型大小和網路速度
- **推論延遲**: 約 100-500ms（視模型大小而定）
- **吞吐量**: 約 1-10 tokens/second（取決於硬體）

## 5. 常見問題與解決方案

### 5.1 模型下載失敗

**問題**: 模型無法下載或下載過慢

**解決方案**:
1. 檢查網路連線
2. 確認防火牆設定允許連接
3. 檢查 QVAC P2P 對等節點是否可用
4. 手動指定模型來源（如有支援）

### 5.2 記憶體洩漏

**問題**: 多次載入/釋放模型後記憶體未正確釋放

**解決方案**:
1. 確保調用 `unloadModel()` 或 `unload_model()`
2. 檢查是否有未完成的推論請求
3. 使用 try-finally 確保資源釋放

### 5.3 串流回應異常

**問題**: 串流回應斷開或不完整

**解決方案**:
1. 檢查網路連線穩定性
2. 確認 HTTP Server 未中斷
3. 增加推論 timeout 設定

### 5.4 Python SDK 版本相容性

**問題**: pip 安裝失敗或模組找不到

**解決方案**:
1. 確認 Python 版本符合需求（3.8+）
2. 使用正確的版本號：`sdk-v<version>`
3. 手動指定 release URL

## 6. 參考資源

- **官方文件**: https://docs.qvac.tether.io
- **範例專案**: https://github.com/tetherto/qvac-examples/
- **Release 頁面**: https://github.com/tetherto/qvac/releases
- **Discord 社群**: https://discord.com/invite/tetherdev
- **Keet 房間**: https://docs.qvac.tether.io/keet/
- **部落格**: https://qvac.tether.io/blog/
- **模型研究**: https://huggingface.co/qvac

## 7. 總結

QVAC 提供了一套完整的本地化 AI 運算解決方案，涵蓋：

1. **多平台支援**: Linux、macOS、Windows、Android、iOS
2. **語言選擇**: JavaScript/TypeScript 或 Python
3. **全方位 AI 能力**: 文字生成、嵌入向量、RAG、微調、多模態等
4. **OpenAI 相容 API**: 可與現有工具無縫整合
5. **P2P 分散式架構**: 去中心化模型分發

技術報告涵蓋了從安裝、測試到驗證的完整流程，並提供了常見問題解決方案，可作為 QVAC 開發與運作的參考指南。

**版本**: 1.0  
**最後更新**: 2026-12-13
