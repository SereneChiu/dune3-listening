# 沙丘3 聽力特訓

為 2026/12/16《沙丘：第三部》台灣首映準備的 21 天英語聽力練習頁（11/26–12/16）。

## 功能

- **每日任務**：21 天清單，打勾記錄進度
- **字卡**：沙丘專有名詞與劇情常用字，可播放發音
- **聽寫跟讀**：20 句練習句，對答案時標出漏掉的字，可跟讀 3 次
- **小測驗**：看字選意思／聽音選字
- **精聽筆記**：照 4 步驟精聽電影片段並記錄
- **角色表**：主要角色的英文名、中文名與演員
- **雲端同步**：把進度與筆記存到自己的 Google Drive

整個網站只有一個檔案 `index.html`，不需要另外建置。

## 部署到 GitHub Pages

Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main`、資料夾選 `/ (root)`。
網址會是 `https://<帳號>.github.io/<repo 名稱>/`。

## 設定 Google Drive 同步（只需做一次）

1. 到 [Google Cloud Console](https://console.cloud.google.com/) 建立一個專案。
2. 「API 和服務 → 程式庫」，啟用 **Google Drive API**。
3. 「OAuth 同意畫面」選「外部」，把自己的 Gmail 加進「測試使用者」。
4. 「憑證 → 建立憑證 → OAuth 用戶端 ID」，類型選「網頁應用程式」。
5. 「已授權的 JavaScript 來源」填 `https://<帳號>.github.io`（不用加 repo 路徑）。
6. 複製用戶端 ID，在頁面「雲端同步」分頁貼上並儲存；也可以直接填進 `index.html` 裡的 `CFG_CLIENT_ID`。

頁面使用 `drive.file` 權限，只能讀寫它自己建立的 `dune3-listening-progress.json`，看不到 Drive 裡的其他檔案。
同步規則：比較雲端與本機的最後更新時間，較新的一方蓋過另一方。
