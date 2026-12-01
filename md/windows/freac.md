# fre:ac 安裝與使用技術報告

**日期**: 2026-12-01

**版本**: fre:ac v1.1.7 (截至 2023 年 3 月 5 日)

**平台**: Windows x86 (64 位元) / x86 (32 位元)

## 1. 軟體簡介

fre:ac 是一個**免費的音訊轉換器與 CD 刻錄程式**，支援多種流行音訊格式。它可以在各種格式之間自由轉換，包括 MP3、M4A/AAC、FLAC、WMA、Opus、Ogg Vorbis、Speex、Monkey's Audio (APE)、WavPack、WAV 等格式。

主要功能包括：

- **整合式 CD 刻錄器**：支援 CDDB/GNUdb 線上資料庫查詢，自動取得歌曲資訊
- **多格式轉換**：支援 20 種以上音訊格式的相互轉換
- **多核心優化**：內建的 MP3、M4A/AAC、Opus、Speex 編碼器支援多核心 CPU 加速
- **便攜式應用程式**：可安裝至 USB 隨身碟，隨插即用
- **跨平台支援**：支援 Windows、macOS、Linux、FreeBSD 和 Haiku
- **多語言介面**：支援 43 種語言，包括繁體中文

## 2. 系統需求

### 2.1 最低需求

- Windows 7 或更高版本（64 位元系統）
- 4GB RAM 或更高
- 500MB 可用硬碟空間
- 光碟機（如需 CD 刻錄功能）

### 2.2 建議需求

- Windows 10/11 64 位元系統
- 8GB RAM 或更高
- SSD 硬碟
- 多核心 CPU（加速轉換效能）

## 3. 下載與安裝步驟

### 3.1 下載方式

#### 方式一：Microsoft Store（推薦）

1. 開啟 Microsoft Store
2. 搜尋 "fre:ac Free Audio Converter"
3. 點擊 "獲取" 或 "安裝"
4. 等待安裝完成

**優點**：
- 自動更新功能
- 整合至 Windows 應用程式列
- 無需手動管理安裝檔案

**缺點**：
- 部分功能可能受限於商店版本

#### 方式二：官方網站下載（完整版）

1. 開啟瀏覽器，訪問 [https://www.freac.org/downloads-mainmenu-33](https://www.freac.org/downloads-mainmenu-33)

2. 依您的系統選擇下載版本：
   - **x86 (64 位元)**：`freac-1.1.7-windows-x64.exe`
   - **x86 (32 位元)**：`freac-1.1.7-windows`

3. 執行下載的安裝程式：
   ```
   freac-1.1.7-windows-x64.exe
   ```

4. 依照安裝畫面指示進行安裝：
   - 接受授權條款
   - 選擇安裝位置（預設：`C:\Program Files\fre:ac`）
   - 選擇是否建立桌面快捷方式
   - 選擇是否將檔案加入 Windows 搜尋

5. 等待安裝完成

6. 點擊 "完成" 結束安裝

### 3.2 便攜式安裝（Portable Installation）

若需將 fre:ac 安裝至 USB 隨身碟以便攜帶：

1. 下載安裝程式
2. 執行安裝程式
3. 選擇「便攜式安裝」或指定 USB 磁碟機作為安裝位置
4. 安裝完成後，fre:ac 的設定檔將儲存於 USB 磁碟機上

**優點**：
- 可在任何電腦上使用
- 設定檔自動儲存於 USB 隨身碟
- 無需安裝程式

## 4. 基本功能測試

### 4.1 啟動程式

1. 執行以下其中一種方式：
   - 點擊桌面快捷方式
   - 從 Windows 開始選單尋找 "fre:ac"
   - 執行 `freaccmd.exe`（命令列模式）

2. 確認主視窗正常開啟

3. 檢查介面語言（預設為英文，可透過設定更改）

### 4.2 測試音訊轉換

#### 步驟一：準備測試檔案

1. 準備一個 MP3 音訊檔案（例如：`test.mp3`）
2. 將檔案複製至測試資料夾（例如：`C:\Test\Audio\`）

#### 步驟二：執行轉換

1. 啟動 fre:ac 主程式
2. 點擊「新增」按鈕，選擇測試檔案 `test.mp3`
3. 在「編碼器」頁面設定輸出格式：
   - 選擇目標格式（如 FLAC、WAV、M4A 等）
   - 設定音質參數（位元率、取樣率等）
4. 點擊「開始編碼」按鈕
5. 觀察編碼進度
6. 等待編碼完成

#### 步驟三：驗證輸出檔案

1. 確認輸出檔案已產生
2. 檢查輸出檔案的大小是否符合預期
3. 使用其他音訊播放軟體開啟輸出檔案，確認可正常播放

### 4.3 測試 CD 刻錄功能

#### 步驟一：插入音訊 CD

1. 將音訊 CD 插入光碟機
2. 等待 fre:ac 自動偵測 CD 內容
3. 或手動點擊「新增音訊 CD 內容」按鈕

#### 步驟二：查詢 CD 資訊（可選）

1. 在 fre:ac 主視窗中，確認 CD 軌道資訊已正確顯示
2. 若資訊不完整，可點擊「查詢 CDDB」按鈕獲取線上資料庫資訊

#### 步驟三：設定刻錄選項

1. 選擇輸出格式（如 MP3、FLAC）
2. 設定輸出位元率與音質參數
3. 確認輸出檔案存放位置

#### 步驟四：開始刻錄

1. 點擊「開始刻錄」按鈕
2. 觀察刻錄進度
3. 等待刻錄完成

#### 步驟五：驗證刻錄結果

1. 確認輸出檔案已正確產生
2. 檢查檔案數量與軌道對應關係
3. 播放刻錄的音檔，確認音質與內容正確

## 5. 進階功能驗證

### 5.1 AccurateRip 驗證功能（v1.1.5+）

AccurateRip 是 CD 刻錄驗證技術，可將刻錄的音頻與使用者資料庫中的結果進行比對，確認刻錄的準確性。

#### 驗證步驟

1. 啟動 fre:ac
2. 插入音訊 CD
3. 在 CD 刻錄選項中，勾選「啟用 AccurateRip 驗證」
4. 開始刻錄
5. 觀察驗證結果：
   - **驗證成功**：顯示「AccurateRip 匹配成功」
   - **驗證失敗**：顯示警告訊息，提示刻錄可能有誤

### 5.2 DSP 處理器測試

fre:ac 支援多種數位訊號處理（DSP）功能，包括：

- **Dithering**：取樣率降低時的抖動處理
- **Volume Adjustment**：音量調整濾波器
- **Matrix Surround Decoder**：矩陣環繞解碼器

#### 測試步驟

1. 新增測試音檔至工作清單
2. 點擊「DSP」按鈕
3. 選擇要啟用的 DSP 處理器：
   - Dithering（開啟或關閉）
   - Volume Adjustment（設定調整量）
   - Matrix Surround Decoder（選擇解碼模式）
4. 執行轉換
5. 使用音訊分析軟體（如 Audacity）比較原始檔案與處理後檔案的差異

### 5.3 命令列模式（freaccmd）測試

fre:ac 支援命令列模式，適合自動化作業。

#### 基本用法範例

```batch
:: 基本轉換
freaccmd -i input.mp3 -o output.flac -f FLAC

:: 批量轉換
freaccmd -i "C:\Music\*.mp3" -o "C:\Encoded\" -f M4A

:: 查看版本
freaccmd --version

:: 查看完整說明
freaccmd --help
```

#### 自動化腳本範例

```batch
@echo off
:: 設定輸入與輸出目錄
set INPUT_DIR=C:\Music
set OUTPUT_DIR=C:\Encoded

:: 建立輸出目錄（若不存在）
if not exist "%OUTPUT_DIR%" mkdir "%OUTPUT_DIR%"

:: 批次轉換所有 MP3 檔案為 FLAC
freaccmd -i "%INPUT_DIR%\*.mp3" -o "%OUTPUT_DIR%\FLAC\" -f FLAC

:: 批次轉換所有 WAV 檔案為 M4A
freaccmd -i "%INPUT_DIR%\*.wav" -o "%OUTPUT_DIR%\M4A\" -f M4A

:: 輸出完成訊息
echo 轉換完成！
pause
```

## 6. 編碼器/解碼器安裝

fre:ac 支援多種編碼器與解碼器，部分需要手動安裝。

### 6.1 內建編碼器/解碼器（無需安裝）

以下編碼器/解碼器已內建於 fre:ac 分發包中：

- FLAC（Free Lossless Audio Codec）
- WavPack
- Monkey's Audio (APE)
- TAK
- Musepack
- Apple Lossless (ALAC)
- Shorten

### 6.2 手動安裝編碼器/解碼器

若需支援更多格式，可手動安裝編碼器/解碼器。

#### 安裝步驟（以 LAME MP3 編碼器為例）

1. **下載編碼器**
   - 訪問 [https://rarewares.org/mp3-lame-bundle.php](https://rarewares.org/mp3-lame-bundle.php)
   - 下載 LAME release ZIP 套件

2. **複製檔案至編碼器資料夾**
   - 開啟 fre:ac 安裝目錄
   - 找到 `codecs\cmdline` 子資料夾
   - 將 `lame.exe` 複製至 `codecs\cmdline\`
   - 若該資料夾不存在，請手動建立

3. **設定 fre:ac 使用新編碼器**
   - 開啟 fre:ac 主程式
   - 進入「偏好設定」->「編碼器」頁面
   - 選擇 MP3 編碼器為 LAME

#### 其他編碼器安裝清單

| 編碼器/解碼器 | 下載來源 | 檔案名稱 | 安裝路徑 |
|---------------|----------|----------|----------|
| Aften AC-3 | SourceForge | aften.exe | codecs/cmdline/ |
| DTS Coherent Acoustics | GitHub (filler56789/ffdcaenc-2) | ffdcaenc.exe | codecs/cmdline/ |
| FLACCL OpenCL | cue.tools | flaccl/ 資料夾 | codecs/cmdline/flaccl/ |
| Flake FLAC | SourceForge | flake.exe | codecs/cmdline/ |
| LAME MP3 | rarewares.org | lame.exe | codecs/cmdline/ |
| Musepack | musepack.net | mpcenc.exe, mpcdec.exe | codecs/cmdline/ |
| OptimFROG | losslessaudio.org | ofr.exe | codecs/cmdline/ |
| TAK Encoder | thbeck.de | takc.exe | codecs/cmdline/ |
| WavPack | wavpack.com | wavpack.exe, wvunpack.exe | codecs/cmdline/ |

**注意**：
- 部分編碼器需要獨立的 DLL 檔案（如 Helix DNA Producer）
- 安裝前請確認編碼器與您的 Windows 版本相容
- 部分編碼器需要註冊或授權（如 Helix DNA Producer）

## 7. 檔案名稱範本設定

fre:ac 支援靈活的檔案名稱範本，可根據元資料自動生成檔案名稱。

### 7.1 可用範本變數

| 變數 | 說明 |
|------|------|
| `<artist>` | 歌曲藝術家 |
| `<title>` | 歌曲標題 |
| `<album>` | 專輯標題 |
| `<disc>` | 光碟編號 |
| `<track>` | 歌曲編號 |
| `<genre>` | 音樂類型 |
| `<albumartist>` | 專輯藝術家 |
| `<composer>` | 作曲者 |
| `<conductor>` | 指揮 |
| `<year>` | 發行年份 |
| `<discid>` | CDDB/freedb 光碟 ID |
| `<currentdate>` | 目前日期（格式：yyyymmdd） |
| `<currenttime>` | 目前時間（格式：hhmm） |
| `<filetype>` | 輸出檔案類型 |
| `<filename>` | 輸入檔案名稱 |
| `<directory>` | 輸入檔案所在資料夾 |
| `<tempo>` | 速度 |
| `<initialkey>` | 初始音階 |

### 7.2 自訂編號格式

光碟編號與歌曲編號可自訂最小位數，格式為 `<disc(n)>` 或 `<track(n)>`：

- `n` 的範圍為 1 到 4
- 預設：<disc> 和 <track> 各為 2 位數
- 範例：`<track(3)>` 表示 3 位數（如 001、002、...）

### 7.3 實際範例

假設原始檔案為：
```
C:\Music\Favorites\Starsailor\Silence is Easy\01 - Music was Saved.flac
```

若輸出資料夾設為 `C:\Encoded\`，可設定範本為：
```
<directory+1(1)>\<artist> - <album>\<artist> - <album> - <track> - <title>
```

轉換後的檔案名稱為：
```
C:\Encoded\Favorites\Starsailor - Silence is Easy\Starsailor - Silence is Easy - 01 - Music was Saved.m4a
```

### 7.4 設定步驟

1. 開啟 fre:ac 主程式
2. 進入「偏好設定」->「編碼器」頁面
3. 找到「輸出檔案名稱範本」設定欄位
4. 輸入所需的範本
5. 點擊「套用」儲存設定

## 8. 便攜式使用設定

若需將 fre:ac 安裝至 USB 隨身碟並隨插即用，可設定自動調整輸出資料夾。

### 8.1 使用 `<installdrive>` 變數

```
<installdrive>\Music Files\
```

**說明**：
- 輸出檔案將儲存於 fre:ac 安裝磁碟機的 `Music Files` 資料夾
- 無論 USB 隨身碟的磁碟機字母為何，都能正確定位

### 8.2 使用 `<profile>` 變數

```
<profile>\Music\
```

**說明**：
- 輸出檔案將儲存於目前登入使用者的 `My Music` 資料夾
- 適合在不同電腦上使用時自動儲存至使用者個人資料夾

### 8.3 設定步驟

1. 開啟 fre:ac 主程式
2. 進入「偏好設定」->「輸出」頁面
3. 找到「輸出資料夾」設定欄位
4. 輸入包含變數的資料夾路徑
5. 確認下方顯示的「已解析」路徑正確

## 9. 從原始碼編譯（進階）

若需從原始碼編譯 fre:ac，需準備以下資源：

### 9.1 必要資源

1. **fre:ac Component Development Kit (CDK)**
   - 下載：[https://freac.org/](https://freac.org/)
   - 檔案：`freac-cdk-1.0.x-windows.zip`

2. **smooth Class Library**
   - 下載：[https://www.smooth-project.org/](https://www.smooth-project.org/)
   - 檔案：`smooth-0.9.x.tar.gz`（版本 0.9.10 或更高）

3. **fre:ac 原始碼**
   - Git 倉庫：[https://github.com/enzo1982/freac](https://github.com/enzo1982/freac)
   - 或：`freac-1.1.x.tar.gz` 套件

### 9.2 編譯步驟

1. **建立目錄結構**
   ```
   /cdk (包含 system 資料夾和 cdk.bat)
   /cdk/freac (從 freac-1.1.x.tar.gz 套件重命名)
   /cdk/smooth (從 smooth-0.9.x.tar.gz 套件重命名)
   ```

2. **執行 CDK**
   ```batch
   cd cdk
   cdk.bat
   ```

3. **編譯程式**
   ```batch
   make
   cd smooth
   make
   cd ..\freac
   make
   ```

### 9.3 需要的環境

- Microsoft Visual Studio（對應版本）
- Make.exe
- 編譯工具鏈

## 10. 問題排除

### 10.1 無法偵測 CD 內容

**原因**：光碟機驅動程式問題或 CD 損壞

**解決方案**：
1. 檢查光碟機驅動程式是否正常運作
2. 嘗試使用 CDDB 查詢功能
3. 若使用外部光碟機，檢查連線是否正常

### 10.2 轉換速度過慢

**原因**：未啟用多核心加速或 CPU 負載過高

**解決方案**：
1. 進入「偏好設定」->「編碼器」頁面
2. 確認已啟用「使用多核心加速」選項
3. 關閉其他占用 CPU 的程序

### 10.3 輸出檔案無法播放

**原因**：編碼設定錯誤或檔案損壞

**解決方案**：
1. 檢查輸出檔案是否正常（使用檔案總管或播放軟體）
2. 確認編碼器與解碼器相容
3. 嘗試使用不同的編碼設定重新轉換

### 10.4 AccurateRip 驗證失敗

**原因**：刻錄過程中有誤或 CD 本身有損傷

**解決方案**：
1. 重新刻錄 CD
2. 檢查光碟是否有刮傷或損壞
3. 使用不同光碟機測試

## 11. 技術支援與資源

### 11.1 官方資源

- **官方網站**: [https://www.freac.org/](https://www.freac.org/)
- **用戶手冊**: [https://www.freac.org/manual/](https://www.freac.org/manual/)
- **下載頁面**: [https://www.freac.org/downloads-mainmenu-33](https://www.freac.org/downloads-mainmenu-33)
- **GitHub 倉庫**: [https://github.com/enzo1982/freac](https://github.com/enzo1982/freac)

### 11.2 問題回報

- **GitHub Issue Tracker**: [https://github.com/enzo1982/freac/issues](https://github.com/enzo1982/freac/issues)
- **Email 支援**: [support@freac.org](mailto:support@freac.org)
- **Discussions 討論區**: [https://github.com/enzo1982/freac/discussions/](https://github.com/enzo1982/freac/discussions/)

### 11.3 社群資源

- **SourceForge 舊討論區**: [https://sourceforge.net/p/bonkenc/discussion/](https://sourceforge.net/p/bonkenc/discussion/)（供參考）

## 12. 結論

fre:ac 是一款功能完整、跨平台相容性佳的音訊轉換與 CD 刻錄軟體。其多核心優化、靈活的編碼器支援與便攜式使用模式，使其成為音訊處理工作的可靠選擇。

### 重點回顧

1. **安裝方式**：Microsoft Store 或官方下載
2. **基本功能**：音訊轉換、CD 刻錄、元資料管理
3. **進階功能**：AccurateRip 驗證、DSP 處理器、命令列自動化
4. **編碼器支援**：內建多種格式，可手動安裝額外編碼器
5. **跨平台**：支援 Windows、macOS、Linux、FreeBSD

### 建議

- 首次使用者可從 Microsoft Store 安裝，享受自動更新便利
- 進階使用者可下載完整版，獲得完整功能與更多編碼器選項
- 需要自動化作業時，善用命令列模式（freaccmd）

**報告編寫日期**: 2026-12-01  
**軟體版本**: fre:ac v1.1.7  
**報告語言**: 繁體中文（台灣技術用詞）
