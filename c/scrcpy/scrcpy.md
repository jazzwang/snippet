# scrcpy 技術報告

> **版本:** 5.0.1  
> **生成日期:** 2026-12-05  
> **來源:** https://github.com/Genymobile/scrcpy

## 1. 簡介

**scrcpy**（發音："scr**eeen c**o**py**"）是一款開源 Android 螢幕倒鏡應用程式，允許使用者透過 USB 或 TCP/IP 連線，將 Android 裝置的螢幕和音訊倒鏡至電腦，並使用鍵盤和滑鼠控制裝置。

### 主要特色

- **輕量級**: 原生顯示僅裝置螢幕
- **效能**: 30~120fps，取決於裝置
- **畫質**: 1920×1080 或更高解析度
- **低延遲**: 35~70ms
- **快速啟動**: 約 1 秒顯示第一張畫面
- **無侵入式**: 裝置上不需安裝任何應用程式
- **無帳戶、無廣告、不需網路**
- **完全免費**: 開源軟體

### 系統支援

- Windows
- macOS
- Linux

### 硬體需求

- Android 裝置至少需支援 API 21 (Android 5.0)
- 音訊轉發支援 API 30+ (Android 11+)
- 需在裝置上啟用 **USB 除錯模式**

## 2. 安裝步驟

根據作業系統不同，安裝方式有所差異。

### 2.1 Windows

#### 方法一：官方版本下載（推薦）

1. 前往 [官方發布頁面](https://github.com/Genymobile/scrcpy/releases/latest)
2. 根據系統架構下載對應版本：
   - **64 位元**: `scrcpy-win64-v5.0.1.zip`
   - **32 位元**: `scrcpy-win32-v5.0.1.zip`
   - **ARM 64 位元**: `scrcpy-winarm64-v5.0.1.zip`
3. 下載後解壓縮至任意目錄（例如 `C:\scrcpy`）

**SHA-256 驗證:**
- win64: `b12a2c4ee8be317422451fc7dcf8ee20a71b5ea7ef9ad73ddd825a25316227a5`
- win32: `0cb65ebf1bce892fa4d1502d699af0c7a1a7f24d7febcb9ef72894e3f23fc2ad`
- winarm64: `16c3fc2068df64946f670e3504b4752073ebae47a416a45b46e79a5ab19c689b`

#### 方法二：套件管理員

**使用 WinGet:**
```powershell
winget install --exact Genymobile.scrcpy
```

**使用 Chocolatey:**
```powershell
choco install scrcpy
# 如無 adb，另需安裝
choco install adb
```

**使用 Scoop:**
```powershell
scoop install scrcpy
# 如無 adb，另需安裝
scoop install adb
```

### 2.2 macOS

#### 方法一：官方版本下載

1. 前往 [官方發布頁面](https://github.com/Genymobile/scrcpy/releases/latest)
2. 根據 Mac 架構下載：
   - **Apple Silicon (aarch64)**: `scrcpy-macos-aarch64-v5.0.1.tar.gz`
   - **Intel (x86_64)**: `scrcpy-macos-x86_64-v5.0.1.tar.gz`
3. 下載後解壓縮至 `~/bin` 或加入 `PATH` 目錄

**SHA-256 驗證:**
- aarch64: `33611e51977a8289e2e124b220f727895181ef2eb9060e0987a4dc2db9cf0d6b`
- x86_64: `31a5467a9e907f162b093267cbbab1276b15c6e709c2ea8159566a8d165beb50`

#### 方法二：Homebrew（推薦）

```bash
# 安裝 scrcpy
brew install scrcpy

# 如需 adb（如未安裝）
brew install --cask android-platform-tools
```

#### 方法三：MacPorts

```bash
sudo port install scrcpy
```

### 2.3 Linux

#### 方法一：官方版本下載

1. 前往 [官方發布頁面](https://github.com/Genymobile/scrcpy/releases/latest)
2. 下載對應版本：
   - **x86_64**: `scrcpy-linux-x86_64-v5.0.1.tar.gz`
3. 解壓縮並執行：
   ```bash
   tar -xzf scrcpy-linux-x86_64-v5.0.1.tar.gz
   cd scrcpy-linux-x86_64-v5.0.1
   chmod +x scrcpy
   sudo mv scrcpy /usr/local/bin/
   ```

**SHA-256 驗證:**
- x86_64: `9f969d30cc574816077edecda65719c1c70b0aee1df1ba5fa00779ac07b8fd6e`

#### 方法二：套件管理員

**Arch Linux:**
```bash
pacman -S scrcpy
```

**Fedora:**
```bash
sudo dnf copr enable zeno/scrcpy
sudo dnf install scrcpy
```

#### 方法三：安裝腳本（最新開發版本）

1. 先安裝必要套件：
   ```bash
   # Debian/Ubuntu
   sudo apt install ffmpeg libsdl3-0 libusb-1.0-0 adb wget va-driver-all \
                    gcc git pkg-config meson ninja-build libsdl3-dev \
                    libavcodec-dev libavdevice-dev libavformat-dev libavutil-dev \
                    libswresample-dev libusb-1.0-0-dev libv4l-dev libdrm-dev
   ```

2. 克隆倉庫並執行安裝腳本：
   ```bash
   git clone https://github.com/Genymobile/scrcpy
   cd scrcpy
   ./install_release.sh
   ```

3. 如需更新：
   ```bash
   git pull
   ./install_release.sh
   ```

4. 卸載：
   ```bash
   sudo ninja -Cbuild-auto uninstall
   ```

## 3. 測試步驟

### 3.1 確認 adb 環境

在執行 scrcpy 前，必須確認 adb 工具已正確設定：

```bash
# 檢查 adb 是否存在
adb version

# 檢查 adb 是否可從 PATH 呼叫
which adb          # Linux/macOS
where adb          # Windows CMD
adb --version      # Windows PowerShell
```

### 3.2 連接 Android 裝置

#### 3.2.1 啟用 USB 除錯模式

在 Android 裝置上：
1. 進入「設定」→「關於手機」
2. 連續點擊「版本號碼」7 次，啟用開發者選項
3. 進入「設定」→「開發者選項」
4. 開啟「USB 除錯模式」

#### 3.2.2 USB 連線測試

1. 使用 USB 線連接裝置到電腦
2. 執行：
   ```bash
   adb devices
   ```

3. **預期結果**: 應看到裝置序列號及狀態 `device`
   ```
   List of devices attached
   0123456789abcdef    device
   ```

4. 如果顯示 `unauthorized`，需在裝置上點擊授權彈出視窗

### 3.3 基本功能測試

#### 3.3.1 啟動 scrcpy

```bash
# 基本啟動
scrcpy

# 或帶參數啟動（停用音訊，記錄到檔案）
scrcpy --no-audio --record=file.mkv
```

#### 3.3.2 驗證倒鏡畫面

1. 啟動後應看到 Android 裝置螢幕即時倒鏡
2. 使用滑鼠點擊裝置畫面，應能觸發點擊事件
3. 使用鍵盤輸入文字，應能輸入到裝置
4. 按滑鼠右鍵應觸發 BACK 鍵
5. 按滑鼠中鍵應觸發 HOME 鍵

#### 3.3.3 檢查效能指標

```bash
# 啟動 scrcpy 並顯示 FPS
scrcpy --show-fps
```

**預期結果:**
- FPS: 應顯示 30~120fps（取決於裝置）
- 延遲: 應在 35~70ms 範圍內
- 解析度: 預設為裝置原始解析度（通常 ≥1920×1080）

#### 3.3.4 測試音訊轉發（Android 11+）

```bash
# 啟用音訊倒鏡
scrcpy --audio
```

**預期結果:**
- 裝置音訊應透過電腦喇叭播放
- 音量可透過系統音訊設定調整

## 4. 驗證步驟

### 4.1 版本驗證

確認 scrcpy 版本：

```bash
scrcpy --version
# 或
scrcpy --help | head -n 1
```

**預期輸出:**
```
scrcpy version v5.0.1
```

### 4.2 選項驗證

確認 scrcpy 支援主要選項：

```bash
# 檢查所有可用選項
scrcpy --help

# 檢查進階選項
scrcpy --help --long
```

**關鍵選項驗證項目:**

| 選項 | 功能 | 驗證方法 |
|------|------|----------|
| `-m`, `--max-size` | 限制最大解析度 | `scrcpy -m1920` |
| `-f`, `--max-fps` | 限制最大幀率 | `scrcpy --max-fps=60` |
| `-K`, `--keyboard=uhid` | 鍵盤模擬模式 | `scrcpy -K` |
| `-G`, `--gamepad=uhid` | 遊戲手把支援 | `scrcpy -G` |
| `--record` | 螢幕錄影 | `scrcpy --record=output.mkv` |
| `--new-display` | 新增虛擬顯示 | `scrcpy --new-display=1920x1080` |
| `--otg` | OTG 模式（不需 USB 除錯） | `scrcpy --otg` |
| `--prefer-text` | 優先文字傳輸 | `scrcpy --prefer-text` |

### 4.3 完整功能測試清單

#### 4.3.1 螢幕倒鏡

- [ ] 畫面清晰，無明顯延遲
- [ ] 解析度高於 1920×1080
- [ ] 幀率穩定在 30fps 以上

#### 4.3.2 輸入控制

- [ ] 滑鼠移動正常
- [ ] 滑鼠左鍵點擊有效
- [ ] 滑鼠右鍵觸發 BACK 鍵
- [ ] 滑鼠中鍵觸發 HOME 鍵
- [ ] 鍵盤輸入文字正常
- [ ] 物理鍵盤模擬（如啟用）正常

#### 4.3.3 音訊功能

- [ ] 音訊倒鏡正常（Android 11+）
- [ ] 音量控制正常

#### 4.3.4 錄影功能

- [ ] 錄影檔案可正常播放
- [ ] 檔案包含音訊（如啟用）

#### 4.3.5 無線連線（可選）

```bash
# 將裝置設定為無線模式
adb tcpip 5555

# 透過網路連線
adb connect <IP 地址>:5555
scrcpy -e
```

### 4.4 效能測試

測試不同設定下的效能：

```bash
# 測試 60fps 設定
scrcpy --max-fps=60

# 測試 1080p 解析度
scrcpy --max-size=1920

# 測試 H.265 編碼（較高品質）
scrcpy --video-codec=h265

# 測試完整效能
scrcpy --show-fps --max-fps=120
```

**效能指標參考:**
- 延遲: < 70ms
- 幀率: > 30fps
- 啟動時間: < 1 秒

## 5. 常見問題排查

### 5.1 adb 相關問題

#### 問題：找不到 adb

**解決方案:**
```bash
# Windows: 確認 adb.exe 在 PATH 中
# scrcpy 釋放的 adb 應在解壓縮目錄內

# Linux/macOS: 安裝 Android SDK Platform Tools
sudo apt install android-tools-adb  # Debian/Ubuntu
brew install android-platform-tools  # macOS
```

#### 問題：裝置未偵測到

**檢查步驟:**
1. 確認 USB 除錯模式已啟用
2. 執行 `adb devices` 確認裝置連線
3. Windows 用戶可能需要安裝 USB 驅動
4. 嘗試更換 USB 線或 USB 埠

#### 問題：裝置未授權

**解決方案:**
1. 連接裝置後，應有彈出視窗要求授權
2. 在裝置上點擊「允許」
3. 如彈出視窗未出現，參考 [Stack Overflow](https://stackoverflow.com/questions/23081263/adb-android-device-unauthorized)

### 5.2 控制問題

#### 問題：滑鼠鍵盤無反應

**解決方案:**
1. 在裝置開發者選項中啟用「USB 除錯（安全設定）」
2. 重新啟動裝置
3. 嘗試 `--keyboard=uhid` 或 `--gamepad=uhid`

#### 問題：特殊字元無法輸入

**解決方案:**
```bash
# 使用物理鍵盤模擬模式
scrcpy --keyboard=uhid
```

### 5.3 Linux Wayland 問題

**解決方案:**
```bash
# 設定 SDL 使用 Wayland
export SDL_VIDEODRIVER=wayland
scrcpy
```

### 5.4 多個裝置連線

**解決方案:**
```bash
# 指定特定裝置
scrcpy -s <序列號>        # USB 裝置
scrcpy -d                 # 單一 USB 裝置
scrcpy -e                 # 單一 TCP/IP 裝置
```

## 6. 進階功能

### 6.1 螢幕錄影

```bash
# 基本錄影
scrcpy --record=output.mkv

# 包含音訊的錄影
scrcpy --record=output.mkv --audio

# 高品質錄影（H.265）
scrcpy --video-codec=h265 --max-size=1920 --record=output.mkv
```

### 6.2 虛擬顯示

```bash
# 在獨立顯示器上啟動
scrcpy --new-display=1920x1080 --start-app=org.videolan.vlc

# 保持螢幕常亮
scrcpy --new-display -x --keep-active --start-app=org.videolan.vlc
```

### 6.3 相機倒鏡

```bash
# 倒鏡前相機
scrcpy --video-source=camera --camera-size=1920x1080

# 倒鏡後相機
scrcpy --video-source=camera --camera-size=1920x1080 --camera-facing=back
```

### 6.4 作為網路攝影機（Linux）

```bash
# 將裝置前鏡頭作為 V4L2 裝置
scrcpy --video-source=camera --camera-size=1920x1080 --camera-facing=front --v4l2-sink=/dev/video2 --no-playback
```

### 6.5 OTG 模式

```bash
# 不需 USB 除錯即可控制裝置
scrcpy --otg
```

## 7. 快捷鍵參考

| 快捷鍵 | 功能 |
|--------|------|
| `Alt` + `F` | 全螢幕模式切換 |
| 滑鼠右鍵 | BACK 鍵 |
| 滑鼠中鍵 | HOME 鍵 |
| `Ctrl` + `Q` | 退出 scrcpy |
| `Shift` + `M` | 最小化視窗 |

## 8. 參考資源

### 官方文件
- [GitHub 倉庫](https://github.com/Genymobile/scrcpy)
- [官方發布頁面](https://github.com/Genymobile/scrcpy/releases)
- [使用文檔](https://github.com/Genymobile/scrcpy/tree/main/doc)

### 社群資源
- [FAQ](https://github.com/Genymobile/scrcpy/blob/main/FAQ.md)
- [Reddit 討論區](https://www.reddit.com/r/scrcpy)
- [GitHub Issues](https://github.com/Genymobile/scrcpy/issues)

## 9. 授權

scrcpy 採用 Apache License 2.0 授權，版權屬於：
- 2018 Genymobile
- 2018-2026 Romain Vimont

*報告結束*
