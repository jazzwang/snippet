# scrcpy 檔案傳輸功能說明

## 摘要
scrcpy 支援檔案傳輸功能，但僅支援 **PC → Android** 方向的拖放推送，不支援拖放回傳（Android → PC）。

## 功能支援表

| 功能 | 支援度 | 說明 |
|------|--------|------|
| **拖放檔案 (PC → Android)** | ✅ | 預設 `/sdcard/Download/` |
| **ADB Push (PC → Android)** | ✅ | 可獨立於 scrcpy 使用 |
| **ADB Pull (Android → PC)** | ✅ | 唯一拉回檔案方式 |
| **拖放回傳檔案 (Android → PC)** | ❌ | scrcpy 無此功能 |
| **APK 自動安裝** | ✅ | 拖放 .apk 自動執行 install |
| **自訂目標目錄** | ✅ | `--push-target` 參數 |

## scrcpy 拖放功能

### 基本用法
```bash
# 啟動 scrcpy，直接拖放檔案到 /sdcard/Download/
scrcpy

# 自訂目標目錄
scrcpy --push-target=/sdcard/Movies/
```

### 功能特性
- **GUI 直觀**：直接拖放檔案即可
- **自動媒體掃描**：拖放後自動觸發媒體掃描，檔案立即出現在媒體應用程式中
- **APK 自動安裝**：拖放 `.apk` 檔案時自動執行 `adb install`
- **預設目錄**：`/sdcard/Download/`（可透過 `--push-target` 自訂）

## ADB 檔案傳輸命令

### 推送到設備 (PC → Android)
```bash
# 單個檔案
adb push "C:\Users\Name\photo.jpg" /sdcard/Download/
adb push "C:\Users\Name\file.zip" /sdcard/Downloads/ -z  # 壓縮傳輸

# 批次傳輸整個目錄
adb push "C:\Users\Name\Backup" /sdcard/Backup/
```

### 拉回檔案 (Android → PC)
```bash
# 單個檔案
adb pull /sdcard/Download/document.pdf .
adb pull /sdcard/DCIM/Camera/VID_2024.mp4 "C:\Videos\"

# 完整目錄
adb pull /sdcard/Download/ "C:\Downloads\Android"
```

## scrcpy 拖放 vs adb push 技術關係

**scrcpy 拖放功能內部調用 `adb push`**

- 兩者本質上是相同的底層操作
- scrcpy 提供 GUI 介面和自動媒體掃描
- APK 拖放會額外執行 `adb install`

| 特性 | adb push/pull | scrcpy 拖放 |
|------|---------------|-------------|
| 檔案來源 → 目的地 | PC → Android | PC → Android |
| Android → PC | ✅ `adb pull` | ❌ 不支援 |
| GUI 操作 | ❌ 需命令列 | ✅ 直接拖放 |
| 預設目標目錄 | 需手動指定 | `/sdcard/Download/` |
| 可自訂目標目錄 | ✅ 可指定任何路徑 | ✅ `--push-target` |
| APK 自動安裝 | ❌ 需 `adb install` | ✅ 自動執行 |
| 媒體掃描 | ❌ 需手動 | ✅ 自動觸發 |
| 壓縮傳輸 | ✅ `-z` 參數 | ❌ 不支援 |
| 腳本自動化 | ✅ 適合 | ❌ 不適合 |

## 使用情境建議

| 使用方式 | 推薦情境 |
|----------|----------|
| **scrcpy 拖放** | 單個小檔案、測試 APK、需要即時顯示 |
| **adb push/pull** | 大量檔案、目錄傳輸、腳本自動化、大檔案壓縮 |

## 重要限制

1. **無鍵盤快捷方式** - 官方未提供快速切換推送/拉取的熱鍵
2. **無法拖放回傳** - scrcpy 只支援 PC → Android 的拖放
3. **無壓縮傳輸** - scrcpy 拖放不自動壓縮大檔案

## 版本資訊

- **scrcpy 版本**：5.0.1 (Scoop 安裝)
- **參數驗證**：`scrcpy --help` 確認支援 `--push-target`

## 參考資源

- [scrcpy 官方文件：檔案拖放](https://github.com/Genymobile/scrcpy/blob/master/doc/control.md#file-drop)
- [scrcpy 官方文件：--push-target](https://github.com/Genymobile/scrcpy/blob/master/app/scrcpy.1)
- [GitHub Issue #5585 - 檔案傳輸問題](https://github.com/Genymobile/scrcpy/issues/5585)
