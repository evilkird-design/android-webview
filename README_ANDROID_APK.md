# 龍膽護主 Android APK 自動打包

這個資料夾是 Android WebView 版，適合 Pixel 9 / Android 16 安裝測試。

## GitHub Actions 產生 APK
1. 到 GitHub 建立一個新 repository。
2. 上傳 `android-webview` 資料夾內的所有檔案到 repository 根目錄。
3. 打開 GitHub repository 的 **Actions** 分頁。
4. 選 **Build Android APK**。
5. 按 **Run workflow**。
6. 等待完成後，在頁面下方 **Artifacts** 下載 `dragon-guard-debug-apk`。
7. 解壓後得到 `app-debug.apk`，傳到 Pixel 9 安裝。

## 手機安裝提醒
第一次安裝 Debug APK 時，Pixel 9 可能會要求允許「安裝未知來源應用」。允許你使用的檔案管理器或瀏覽器即可。

## 後續修 Bug
把遊戲右上角「除錯」匯出的錯誤記錄貼給我，我會更新 `game.js` 或 Android 專案設定。更新後再次執行 GitHub Actions，就會得到新版 APK。
