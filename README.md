# 「沖繩冲一波」上傳 GitHub Pages

## 檔案

- `index.html`：Vue.js＋Tailwind CSS 單頁 App（CSS 已包含在檔案內）
- `下載.jpg`：頁首橫幅；以 250px 高度滿版裁切顯示
- `itinerary-images/`：Google 行程文件中的 5 張原始行程圖片
- `vendor/`：網站內建的 Vue 與 Tailwind 程式，避免外部服務或網路阻擋造成空白頁

## 上傳步驟

1. 登入 [GitHub](https://github.com)，右上角按 **＋ → New repository**。
2. Repository name 輸入 `okinawa-trip-app`，選 **Public**，再按 **Create repository**。
3. 在新儲存庫按 **Add file → Upload files**。
4. 將 `index.html`、`下載.jpg`、`itinerary-images` 及 `vendor` 資料夾一起拖入，按 **Commit changes**。
5. 進入 **Settings → Pages**。
6. 在 **Build and deployment** 中，Source 選 **Deploy from a branch**；Branch 選 `main`、資料夾選 `/ (root)`，按 **Save**。
7. 等候約 1–3 分鐘，網址會是 `https://你的GitHub帳號.github.io/okinawa-trip-app/`。

## 使用提醒

- 行程、購物照片及花費紀錄保存在目前裝置的瀏覽器中；更換手機或清除網站資料後不會同步。
- 天氣與匯率需連網；若服務暫時無法連線，畫面會顯示備援資料。
- 每張行程卡片會以地點名稱開啟 Google Maps 搜尋／導航。
- 虎航去程為 IT232，回程為 IT231。
- 行程圖片可能包含訂位號碼、QR Code 或姓名；分享網站前請確認網站的公開範圍。
