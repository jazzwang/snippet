---
title: "Cohere Transcribe 2：開源權重語音識別模型"
source: "https://cohere.com/blog/transcribe-2"
author:
  - "[[Cohere 團隊]]"
published: 2026-12-07
created: 2026-12-09
description: "截至 2026 年 12 月，Cohere Transcribe 2 是任何開源權重模型中英語詞錯誤率（WER）最低的模型。現在還提供 4.5 億參數的 Nano 模型和詞級時間戳。"
tags:
  - "剪報"
---
關鍵重點

- **開源權重語音辨識（ASR）的新里程碑：** Transcribe 2 是 Open ASR Leaderboard 上最精確的開源權重模型，其優勢延伸至多樣化的真實世界語音條件。
- **認識 Transcribe 2 Nano：** 這是一個 4.5 億參數的選項，將快速、準確的語音轉錄帶到邊緣運算。
- **推理吞吐量大幅提升：** 兩個模型都為離線處理設定了新的帕累托前沿，並在 vLLM 上實現了最佳的服務吞吐量。
- **新的內建功能：** 詞級時間戳、自動語言偵測以及逐字版或整潔版轉錄現在都原生支援，而且就像您要求的那樣。
- **隨您部署、隨您使用：** 以 Apache 2.0 授權發布，權重已上傳至 Hugging Face，具備廣泛的首日生態相容性。North 和 Compass 用戶皆可取得。透過 Cohere API 和 Model Vault 進行管理式推理。
- **即插即用於您的速記應用：** 可在您喜愛的語音速記應用中使用 Transcribe 2，包括 Superwhisper、Handy、Spokenly 等。

自動語音辨識（ASR）的下一個前沿領域是真實世界條件下的準確性——即人們以各種語言、口音和在可變的聲學環境下說話。

今天，我們發布了 **[Cohere Transcribe](https://cohere.com/transcribe) 2 和 Transcribe 2 Nano**，這兩個開源權重模型為轉錄準確性和效率樹立了新標準。

- **Transcribe 2** 在英語和多語基準測試中實現了所有開源模型最低的詞錯誤率（WER），包括遠場音訊、長格式轉錄、帶口音的英語和語碼轉換的評估。它也提供了業界最佳的詞級時間戳準確度。
- **Transcribe 2 Nano** 在僅為原模型四分之一大小的情況下，達到了與原始 Transcribe 相同的準確度，經常與領先的專有 API 匹敵或超越它們。

兩個模型都提供了顯著的吞吐量提升，並推出了我們社群和企業合作夥伴要求的幾項新功能：業界最佳的詞級時間戳、自動語言偵測以及可配置的逐字版和整潔版轉錄模式。

兩個模型均採用 Apache 2.0 授權，提供靈活性，可在設備端、您自己的雲端環境或 Model Vault 中運行，或透過 OpenRouter 以每音訊秒 $0.000025（Transcribe 2）和 $0.00000833（Transcribe 2 Nano）的價格運行。

您可以在我們的 [Hugging Face Space](https://huggingface.co/spaces/CohereLabs/cohere-transcribe-2.0) 上嘗試 Transcribe 2 處理您自己的音訊，或 [下載權重](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) 自行運行。

 

## 快照

| 模型 ID | **cohere-transcribe-2.0**<br>**cohere-transcribe-2.0-nano** |
| --- | --- |
| 模型大小 | 2B（Transcribe 2）<br>450M（Transcribe 2 Nano） |
| 模型架構 | 基於 conformer 的編解碼器。新的 FastConformer 變體（+RoPE、RMSNorm、SwiGLU）搭配 GQA 解碼器 |
| 輸入 | 音波波形 → log-Mel 光譜圖 |
| 輸出 | 轉錄文本；時間戳 |
| 訓練目標 | 輸出 token 上的監督交叉熵；時間戳預測使用 Bayes Risk CTC；從頭訓練 |
| 語言 | 基於 14 種語言訓練：<br>- **歐洲語言：** 英語、法語、德語、義大利語、西班牙語、葡萄牙語、希臘語、荷蘭語、波蘭語<br>- **亞太語言：** 中文（國語）、日語、韓語、越南語<br>- **MENA 語言：** 阿拉伯語 |
| 自動語言偵測 | 支援 |
| 逐字版/整潔版模式 | 支援 |
| 授權 | Apache 2.0 |

## 效能

Transcribe 2 目前在 Hugging Face Open ASR Leaderboard 上，於英語和多語評估軌道上，是所有開源權重模型中排名最高的。在七個公開英語數據集上，Transcribe 2 實現了 4.39% 的 WER——相比原始 Cohere Transcribe（2026 年 3 月）降低了 1.87 個百分點，相比 OpenAI Whisper large-v3 等開源重量級模型降低了 3.45 個百分點。在六種歐洲語言上，它實現了 2.55% 的 WER，甚至超越了 MAI-Transcribe-2。

Transcribe 2 Nano 在英語上也超越了包括 ElevenLabs Scribe v3 和 Mistral Voxtral Mini Transcribe 3 在內的多項商業 API，WER 為 5.22%。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/ed2f75b4818e78c8666de2efb078d3a993831560-3140x1804.png?auto=format&fit=max&q=80&w=1600)

**圖 1. [Hugging Face Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)** 英語（7 個數據集平均值）。截至出版時數據正確。詞錯誤率（%），數值越低越好。

> #### "Transcribe 2 在轉錄能力上是一大飛躍。能力、準確度和速度的提升，使其成為我所見過最令人印象深刻的模型發布之一。"
> 
> — Neil Chudleigh，Superwhisper 創辦人

| 模型 | 平均 | PT | IT | NL | ES | DE | FR |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ElevenLabs Scribe v3 | 2.45 | 2.96 | 2.38 | 2.56 | 1.81 | 1.99 | 3.00 |
| Cohere Transcribe 2 | 2.55 | 2.57 | 2.56 | 2.97 | 1.86 | 2.07 | 3.28 |
| Mistral Voxtral Mini Transcribe 3 | 2.61 | 2.71 | 2.99 | 3.16 | 1.83 | 1.88 | 3.10 |
| Microsoft MAI-Transcribe-2 | 2.79 | 2.92 | 2.59 | 3.14 | 2.22 | 2.42 | 3.42 |
| Cohere Transcribe (2026 年 3 月) | 3.62 | 3.91 | 3.20 | 4.67 | 2.59 | 3.18 | 4.18 |
| NVIDIA Nemotron 3.5 Transcribe | 3.65 | 4.22 | 3.89 | 4.29 | 2.45 | 3.07 | 3.97 |
| Cohere Transcribe 2 Nano | 3.77 | 3.83 | 3.69 | 4.09 | 2.66 | 3.42 | 4.92 |
| OpenAI Whisper large-v3 | 4.50 | 4.21 | 4.68 | 5.03 | 2.92 | 4.02 | 6.15 |
| Alibaba Qwen3-ASR-1.7B | 4.98 | 4.67 | 5.77 | 6.88 | 3.21 | 4.04 | 5.34 |

圖 2. **多語轉錄準確度。** Hugging Face Open ASR Leaderboard 針對六種歐洲語言。詞錯誤率（%），數值越低越好。

在 FLEURS 基準測試中，Transcribe 2 在 14 種語言上的平均 WER 為 2.99%——比 OpenAI Whisper large-v3 和 NVIDIA Nemotron 3.5 Transcribe 低 40% 以上，僅比 Microsoft MAI-Transcribe-2 和 ElevenLabs Scribe v3 低 0.3 個百分點。

針對阿拉伯語——由於許多地區方言而成為最難轉錄的語言之一——Transcribe 2 和 Nano 在 Open Universal Arabic ASR Leaderboard 上分別得分 19.96% 和 22.29%，都超越了 Cohere Transcribe Arabic（該模型在 7 月發布時曾位居榜首）。對於阿拉伯語用戶而言，這意味著您不再需要專屬模型即可獲得優質效能。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/7c8bdc9e7089dc0a3754c51c98b37228c4941ad2-3140x1684.png?auto=format&fit=max&q=80&w=1600)

**圖 3. 多語轉錄準確度。** [FLEURS](https://huggingface.co/datasets/google/fleurs) 是 Google 開發的公開多語語音基準測試，包含 102 種語言的平行語音錄音，每種語言約 12 小時語音。圖中顯示結果為 14 個評估語言的平均詞錯誤率（WER %）；數值越低越好。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/60ee6ee9401d0af1e8ffa35f8460aea24add4fc0-3140x1684.png?auto=format&fit=max&q=80&w=1600)

**圖 4. 阿拉伯語轉錄準確度。** [Open Universal Arabic ASR Leaderboard](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard) 評估在六個公開測試集上的表現，涵蓋現代標準阿拉伯語和地區方言，包括埃及、海灣、黎凡特和馬格里布阿拉伯語，跨越多種語音領域和錄音條件。AI71 的 Sirocco-ASR-v1 是基於 Cohere Transcribe Arabic 的細化衍生模型。平均詞錯誤率（WER %），數值越低越好。

> "Transcribe 2 在阿拉伯語語音的多樣性上展現出令人印象深刻的準確度，從沙特方言到現代標準阿拉伯語……其魯棒性使其成為阿拉伯語語音應用的理想基礎。我們很興奮要在其上建立下一個阿拉伯語點音符號模型。"
> 
> Omar Najar，NAMAA（現代阿拉伯語 NLP 與 AI 促進網絡）創辦人

> "在我們的基準測試中，沒有其他開源權重模型能像 Transcribe 2 一樣準確地轉錄德語、法語、西班牙語、義大利語、葡萄牙語和荷蘭語。這就是為什麼 TypeWhisper 現在推薦它在這些語言的本地速記中使用。"
> 
> Marco Hillger，TypeWhisper 創辦人

> "Cohere Transcribe 2 是我們測試過最準確的開源模型。在 10 種語言的真實語音備忘錄上，它犯錯的次數約為其他開源模型的三分之一，而且非常接近最好的封閉模型。"
> 
> Vojtech Rinik，Whisper Memos 創辦人

> "在我們的測試中，Transcribe 2 是非英語類別中遙遙領先的模型。在英語上，它是最佳的開源權重模型，與大型專有音訊模型競爭非常激烈。"
> 
> Harras Mansoor，Lemon AI 工程師

### 受人類評估者青睞

除了 WER 報告外，我們還對領先的開源權重和商業模型進行了面對面的人類評估。評估者在所有開源權重比較中都偏好 Transcribe 2，在幾項專有模型中也更受青睞，包括 Voxtral Mini Transcribe 3 和 Gemini 3.5 Transcribe。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/05a0a87c041a4b26c8c8d7a02970b50897ba6e2f-3140x1804.png?auto=format&fit=max&q=80&w=1600)

**圖 5. 針對開源權重和商業模型的人類評估。** 人類評分員在成對比較中偏好 Cohere Transcribe 2 英語轉錄而非其他模型的比率。50% 表示無偏好；高於 50% 的值表示偏好 Transcribe 2。

## 對聲學和語言多樣性具有魯棒性

真實世界的語音很少像乾淨的基準音訊那樣。Transcribe 2 被設計為在具有挑戰性的聲學、長錄音、多樣化口音和語碼切換的對話中保持準確。

### 嘈雜和遠場音訊

在 CHiME-6（使用遠端麥克風錄製的自然多講者對話）基準上，Transcribe 2 超越了我們評估的所有模型，包括商業 API。其 13.26% 的 WER 比 ElevenLabs Scribe v3 低 38%，比 OpenAI Whisper large-v3 低 35%。在 Voices-in-the-Wild-Bench 上，Transcribe 2 和 Transcribe 2 Nano 都優於 NVIDIA Nemotron 3.5 Transcribe 和 OpenAI Whisper large-v3。

| 模型 | CHiME-6 | URGENT 2024 | Voices-in-the-Wild-Bench |
| --- | --- | --- | --- |
| Cohere Transcribe 2 | 13.26 | 6.76 | 4.86 |
| Mistral Voxtral Mini Transcribe 3 | 14.21 | 10.59 | 5.49 |
| Alibaba Qwen3-ASR-1.7B | 14.67 | 9.93 | 7.58 |
| Cohere Transcribe 2 Nano | 14.92 | 8.70 | 5.57 |
| Microsoft MAI-Transcribe-2 | 15.47 | 6.64 | 3.44 |
| Cohere Transcribe (2026 年 3 月) | 15.67 | 9.50 | 7.61 |
| NVIDIA Nemotron 3.5 Transcribe | 17.43 | 10.94 | 7.27 |
| OpenAI Whisper large-v3 | 20.29 | 13.73 | 8.99 |
| ElevenLabs Scribe v3 | 21.50 | 9.18 | 4.73 |

**  
圖 6. 嘈雜和遠場轉錄魯棒性。** [URGENT 2024](https://urgent-challenge.github.io/urgent2024/) 評估受雜訊、混響、剪貼和頻寬限制惡化的語音。[CHiME-6](https://www.chimechallenge.org/datasets/chime6) 評估使用遠端麥克風在家庭環境中錄製的自然多講者對話。[Voices-in-the-Wild-Bench](https://huggingface.co/datasets/zhifeixie/Voices-in-the-Wild-Bench) 評估在八種聲學條件下的英語轉錄，包括背景雜訊、遠場語音、失真有聲、回音和音訊斷點。詞錯誤率（WER %），數值越低越好。

Transcribe 2 在 Far-Field ASR Leaderboard 上名列前茅，該排行榜評估在距講者有一定距離處捕捉的音訊上的語音識別。Transcribe 2 比下一競爭對手 Ishiki Labs 的 Ishiki-ASR-1.0 領先 2.21 個百分點，相比今年早些時候首次亮相並領先排行榜的 Cohere Transcribe（2026 年 3 月）改善了近 7 個百分點。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/b18fd36c7c79a4c140e22c88345d1fa294057c68-3140x1444.png?auto=format&fit=max&q=80&w=1600)

**圖 7. 遠場轉錄魯棒性。** [FFASR Leaderboard](https://huggingface.co/spaces/treble-technologies/ffasr)（由 Treble Technologies 與 Hugging Face 合作）。Ishiki-ASR-1.0 是一個 133.1 億參數的集成語音識別模型，在單一架構中整合了多個開源權重模型，包括 Cohere Transcribe。詞錯誤率（WER %），數值越低越好。

### 長格式轉錄

Transcribe 2 和 Transcribe 2 Nano 在我們評估的六個長格式英語數據集上領先開源權重模型，WER 分別為 7.77% 和 8.20%。兩者都優於 NVIDIA Nemotron 3.5 Transcribe，錯誤數分別少 9% 和 4%，因此在商業和客戶服務中常見的延長錄音中，準確度依然可靠。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/400313d1360b03c28fe7dd2947d7cf5d77770c8b-3140x1444.png?auto=format&fit=max&q=80&w=1600)

**圖 8. 長格式轉錄準確度。** 六個長格式英語數據集的平均詞錯誤率（WER %）：[Earnings-21](https://huggingface.co/datasets/Revai/earnings21) 和 [Earnings-22](https://huggingface.co/datasets/distil-whisper/earnings22)（財報電話會議）、[CORAAL](https://oraal.github.io/coraal)（社會語言學訪談）、[AppTek Call-Center Dialogues](https://huggingface.co/datasets/apptek-com/apptek_callcenter_dialogues)（多口音客戶服務電話）、[Rev16](https://huggingface.co/datasets/distil-whisper/rev16)（網誌節目）和 [TED-LIUM 3](https://arxiv.org/abs/1805.04699)（TED 演講）。數值越低越好。

### 口音與語碼轉換

當語音帶口音或在句子中間切換語言（語碼轉換）時，Transcribe 2 依然保持準確。它在 EdAcc（數十種口音的對話英語）基準上取得最低錯誤率，並在 Monsoon en-IN（對話式印度英語）上優於我們評估的所有商業 API。Transcribe 2 Nano 在這兩個基準上都超越了 ElevenLabs Scribe v3，並在 Monsoon en-IN 上超越了 Microsoft MAI-Transcribe-2。在語碼轉換方面（在多國企業環境中很常見），Transcribe 2 是領先的開源權重模型，差距顯著：它在 SwitchLingua 上比 NVIDIA Nemotron 3.5 Transcribe 少犯 64% 的錯誤，在 CS-FLEURS 上僅次於 Microsoft MAI-Transcribe-2。

<table><thead><tr><th></th><th colspan="2">口音</th><th colspan="2">語碼轉換</th></tr><tr><th>模型</th><th>EdAcc</th><th>Monsoon en-IN</th><th>CS-FLEURS</th><th>SwitchLingua</th></tr></thead><tbody><tr><th>Cohere Transcribe 2</th><td>11.99</td><td>2.81</td><td>21.16</td><td>7.05</td></tr><tr><th>Microsoft MAI-Transcribe-2</th><td>12.17</td><td>3.00</td><td>18.96</td><td>5.31</td></tr><tr><th>Cohere Transcribe 2 Nano</th><td>12.84</td><td>2.95</td><td>23.91</td><td>14.91</td></tr><tr><th>ElevenLabs Scribe v3</th><td>12.99</td><td>3.25</td><td>21.31</td><td>5.50</td></tr><tr><th>Alibaba Qwen3-ASR-1.7B</th><td>13.22</td><td>3.50</td><td>34.86</td><td>18.57</td></tr><tr><th>NVIDIA Nemotron 3.5 Transcribe</th><td>13.39</td><td>3.63</td><td>29.75</td><td>19.77</td></tr><tr><th>Cohere Transcribe (2026 年 3 月)</th><td>14.15</td><td>3.44</td><td>24.35</td><td>17.17</td></tr><tr><th>Mistral Voxtral Mini Transcribe 3</th><td>14.70</td><td>3.31</td><td>28.68</td><td>8.94</td></tr><tr><th>OpenAI Whisper large-v3</th><td>18.03</td><td>3.95</td><td>28.28</td><td>36.63</td></tr></tbody></table>

**  
圖 9. 口音和語碼轉換魯棒性。** [EdAcc](https://huggingface.co/datasets/edinburghcstr/edacc)（帶地區口音的對話英語）和 [Monsoon en-IN](https://huggingface.co/datasets/VoiceArena/MonsoonASR-Open-ASR-leaderboard-en-IN)（超過 1,400 名講者的對話式印度英語）。[CS-FLEURS](https://huggingface.co/datasets/byan/cs-fleurs)（九種語言的語碼切換句子，人聲讀取和合成）和 [SwitchLingua](https://huggingface.co/datasets/Shelton1013/SwitchLingua_audio)（人聲錄音，混合英語和八種語言）。詞錯誤率（%），數值越低越好。

### 吞吐量與效率

Transcribe 2 Nano 將領先的準確度帶到資源受限的設備和對計算敏感的配置中。它是我們評估的六個基準中五個上低於 10 億參數的最準確開源權重模型，在所有六個基準上都優於更大的 NVIDIA Parakeet TDT 0.6B v3 和 Alibaba Qwen3-ASR-0.6B，從英語轉錄和口音到長格式和嘈雜音訊。在僅 4.5 億參數的情況下，它還在英語上超越了兩項商業 API：ElevenLabs Scribe v3 和 Mistral Voxtral Mini Transcribe 3。

| 模型 | Open ASR Leaderboard（英語） | EdAcc | Monsoon en-IN | 長格式 | CHiME-6 | Voices-in-the-Wild-Bench |
| --- | --- | --- | --- | --- | --- | --- |
| Cohere Transcribe 2 Nano (0.45B) | 5.22 | 12.84 | 2.95 | 8.20 | 14.92 | 5.57 |
| Reson8 Rumble-2-Flash (0.5B) | 6.08 | 14.03 | 3.56 | 8.90 | 14.52 | 7.53 |
| NVIDIA Parakeet TDT 0.6B v3 | 6.38 | 14.13 | 3.96 | 10.13 | 16.37 | 8.77 |
| Alibaba Qwen3-ASR-0.6B | 6.60 | 14.37 | 4.23 | 9.69 | 15.37 | 9.67 |
| IBM Granite Speech 5.0 470M TurboCTC | 6.84 | 17.19 | 4.75 | 9.76 | 17.38 | 9.56 |

**  
圖 10. Transcribe 2 Nano 與低於 10 億參數的開源權重模型比較。** [Hugging Face Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) 英語（7 個數據集平均值）、[EdAcc](https://huggingface.co/datasets/edinburghcstr/edacc)（帶地區口音的對話英語）、[Monsoon en-IN](https://huggingface.co/datasets/VoiceArena/MonsoonASR-Open-ASR-leaderboard-en-IN)（對話式印度英語）、長格式英語（6 個數據集平均值，同圖 7）、[CHiME-6](https://www.chimechallenge.org/datasets/chime6)（使用遠端麥克風錄製的多講者對話）和 [Voices-in-the-Wild-Bench](https://huggingface.co/datasets/zhifeixie/Voices-in-the-Wild-Bench)（八種聲學條件下的英語）。Transcribe 2 Nano 以逐字版模式運行，搭配自動語言偵測（language=auto）；Reson8 Rumble-2-Flash 在 5 分鐘區塊上運行。詞錯誤率（%），數值越低越好。

> "過去幾天，我在 Handy 上使用 Nano 變體，非常印象深刻。它在我的 Mac 上即開即用，對於日常速記，我認為它基本上完美。"
> 
> CJ Pais，Handy 創辦人

> "Cohere Transcribe 2 修正了人們在真實世界速記中要求的準確問題——強勁的多語言準確度、自動語言偵測，以及內建的整潔版與逐字版輸出，全部基於 Apache 2.0 授權。在測試中讓我們最驚訝的是 Transcribe 2 Nano：在 4.5 億參數下達到這個準確度水平，為日常筆記本電腦開啟了快速、高準確度轉錄的大门，無需昂貴的設置。"
> 
> Gabriel Stein，OpenWhispr 共同創辦人

### 批次離線吞吐量

Transcribe 2 和 Transcribe 2 Nano 為開源權重語音識別設定了新的帕累托前沿：我們測試的沒有任何開源模型同時比它們更快且更準確。Transcribe 2 維持最低的英語 WER，運行速度超過真實時間的 8,700 倍，比下一最準確模型（Ishiki Labs 的 Ishiki-ASR-1.0）快 30 倍以上。Nano 超過真實時間的 20,000 倍，比 NVIDIA Parakeet TDT 0.6B v3 快 40% 以上，且錯誤少 20%。這意味著可以在更少的 GPU 上處理大量音訊檔案庫，而不犧牲準確度。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/d5521797f7c825f25b60b7c080e9a3f158b55193-3140x2044.png?auto=format&fit=max&q=80&w=1600)

**圖 11. 開源權重語音識別模型的準確度與吞吐量。** RTFx 為每秒處理時間所轉錄的音訊秒數（對數刻度），對比英語詞錯誤率（7 個數據集平均值，[Hugging Face Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)）。Cohere Transcribe 2、Transcribe 2 Nano 和 NVIDIA Parakeet TDT 0.6B v3 使用 [Fast-GPU-ASR](https://github.com/SoundsGoodAI/fast-gpu-asr) 進行評估，這是一個設計用於加速轉錄吞吐量的 GPU 優化推理引擎。結果在 NVIDIA H200 GPU 上測量。向左上方延伸表示更好。

### 服務吞吐量

對於需要處理多個並發請求的線上服務，我們在 [vLLM](https://github.com/vllm-project/vllm)（最廣泛使用的開源推理伺服器）中實現並優化了 `cohere-transcribe-2.0` 架構。

在此，我們成功將 vLLM 在長音訊上的吞吐量提升了 2.5 倍，且沒有準確度損失。Transcribe 2 Nano 在單一 H100 GPU 上以 8,120 倍真實時間運行，Transcribe 2 以 4,310 倍運行，領先我們測試的所有其他模型。Transcribe 2 比 OpenAI Whisper large-v3-turbo（3,479 倍）更快，比 NVIDIA Nemotron 3.5 Transcribe（FP8 下為 880 倍）快近五倍，比上一代 Cohere Transcribe（2026 年 3 月）在大致相同參數數量上快 1.56 倍。對於客戶而言，這意味著可以在更少的 GPU 上服務更多用戶，且每小時音訊成本更低。

我們還將強制對齊的詞級時間戳帶到了 vLLM（見下文），vLLM 原本對時間戳沒有原生支援。啟用時間戳使 Transcribe 2 的吞吐量僅降低 8%，Nano 降低 20%，且仍然比沒有時間戳的次佳開源模型高效數倍。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/11638e830e0c08093addca625307621b5ea93229-3140x1444.png?auto=format&fit=max&q=80&w=1600)

**圖 12. 使用 vLLM 的服務吞吐量。** RTFx 為每秒處理時間所轉錄的音訊秒數。Cohere Transcribe 2 和 Transcribe 2 Nano 運行在 Cohere 官方 vLLM Docker 映像；其他模型運行在上游 vLLM 0.33 上。在單一 NVIDIA H100 GPU 上使用長格式音訊測量。數值越高越好。

## 新功能

### 時間戳

詞級時間戳是我們最受請求的功能之一，現在已內建於 Transcribe 2 和 Transcribe 2 Nano。兩個模型在公開的 FA-Bench 排行榜上都優於其他所有系統，無論開源權重或商業模型，針對強制對齊和帶有時間戳的 ASR。

時間戳使音訊和影片可搜尋。[Cohere Compass](http://www.cohere.com/compass) 中的 [Video Intelligence](http://www.cohere.com/blog/video-intelligence-preview) 現在讓團隊可以索引影片檔案庫，並直接跳轉到關鍵時刻。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/b7df2eca963e76a8b47a14e31d143187b0cb25c9-3140x1804.png?auto=format&fit=max&q=80&w=1600)

**圖 13. 強制對齊時間戳準確度。** 每個系統都獲得參考轉錄，並為每個詞返回開始和結束時間。在 [FA-Bench](https://www.olewave.com/en/leaderboard/fa-bench)（由 Olewave 提供）上，20 毫秒容差內的平均詞時間戳 F1，跨越四個測試條件：[TIMIT](https://catalog.ldc.upenn.edu/LDC93S1) 和 [Buckeye](https://buckeyecorpus.osu.edu/)，各自在乾淨和嘈雜音訊中。排行榜名次為系統在公開 FA-Bench 排行榜上的當前位置。

![](https://cdn.sanity.io/images/rjtqmwfu/web3-prod/a75b4e4f6eebb20aac422ad62cf14fc65b430f2c-3140x1804.png?auto=format&fit=max&q=80&w=1600)

**圖 14. 帶有時間戳的 ASR 準確度。** 每個系統都轉錄音訊並返回其自己的詞時間戳，沒有參考轉錄。在 [FA-Bench](https://www.olewave.com/en/leaderboard/fa-bench) 上，20 毫秒容差內的平均詞時間戳 F1，跨越相同的四個測試條件。排行榜名次為系統在公開 FA-Bench ASR 帶時間戳排行榜上的當前位置。

 

**圖 15. Video Intelligence。** Compass 使用 Transcribe 將錄製的會議轉為可搜尋的決策記錄，僅返回同意的時刻，這樣任何人都可以與源進行核對。

### 自動語言偵測

Transcribe 2 可自動識別語音語言，因此用戶無需提前指定。啟用語言偵測在我們測試的多語基準上，WER 變化不超過 0.37 個百分點，實現了更簡單的模型部署，而不會犧牲準確度。

| 基準測試 | 指定語言 ID | 未指定 | 變化 % |
| --- | --- | --- | --- |
| Hugging Face Open ASR Leaderboard（英語） | 4.40 | 4.38 | +0.02% |
| FLEURS（平均值） | 2.99 | 2.99 | 0.00% |
| 西班牙語 | 2.06 | 2.06 | 0.00% |
| 法語 | 2.72 | 2.73 | +0.01% |
| 中文 | 6.83 | 6.84 | +0.01% |
| SwitchLingua | 7.42 | 7.05 | -0.37% |
| 長格式 | 7.75 | 7.77 | +0.02% |
| Open Universal Arabic ASR Leaderboard | 20.93 | 20.80 | -0.13% |

**  
圖 16. 有無啟用自動語言偵測的轉錄準確度。** Cohere Transcribe 2 的詞錯誤率（%），比較請求中指定語言與未指定的情況。[FLEURS](https://huggingface.co/datasets/google/fleurs) 反映 Cohere Transcribe 2 支援的 14 種語言的平均值。SwitchLingua 為八種與英語配對語言的平均值。長格式為圖 7 中指定的六個數據集的平均值。較低的 WER 更好。

> "整潔版模式是 Cohere Transcribe 2 看起來成為今日英語速記最佳本地模型的主要原因之一。它將是 Spokenly 的預設離線選擇。"
> 
> Vadim Ahmerov，Spokenly 創辦人

## 開始使用

Transcribe 2 和 Transcribe 2 Nano 今天即可用於本地設備端和企業級雲端部署，以及 North 和 Compass 客戶。

**嘗試這些模型。** 在我們的互動式 [Hugging Face Space](https://huggingface.co/spaces/CohereLabs/cohere-transcribe-2.0) 上免費體驗這兩個模型。

**在您自己的基礎設施上部署。** 從 [Hugging Face](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) 下載開源權重，並遵循我們的 Transformers 快速入門指南。

**使用我們的 API 進行開發。** 使用免費的限制速率試用的 [API 金鑰](https://vault.cohere.com/) 開始，或配置專用的 Model Vault 以處理安全生產工作負載。使用下方的程式碼區塊生成第一段轉錄：

```bash
curl https://api.cohere.com/v2/audio/transcriptions \
  -H "Authorization: Bearer $CO_API_KEY" \
  -F model=cohere-transcribe-2.0 \
  -F language=auto \
  -F response_format=verbose_json \
  -F 'timestamp_granularities[]=word' \
  -F file=@your-audio.wav
```

您也可以透過 [OpenRouter](https://www.openrouter.ai/cohere/transcribe-2) 訪問這些模型，價格為每音訊秒 $0.000025（Transcribe 2）或 $0.00000833（Transcribe 2 Nano）。

**在您的喜愛應用中使用 Transcribe。** Transcribe 2 也收錄在熱門語音速記應用中。[查看支援的應用完整列表](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)。

### 深入了解並與我們合作

您可以 [下載技術報告](http://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07) 以獲取詳細的基準結果和方法論，或訪問我們的 [文件](https://docs.cohere.com/docs/transcribe) 以獲取實施和部署指南。

我們將於 2026 年 12 月 14 日在 Twitch 上舉辦現場問答活動，與我們的多模態團隊一起，涵蓋模型訓練、部署以及 Cohere 音訊未來的發展。[通知您活動](https://www.twitch.tv/cohere_ai)。

### 貢獻者

*Julian Mack, Ekagra Ranjan, Shaun Cassini, Bharat Venkitesh, Dhruti Joshi, Lawrence Rogers, Timothy Ang, Pierre Richemond, 和 Acyr Locatelli。*
