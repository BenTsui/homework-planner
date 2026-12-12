每日作業進度表 v3 — GitHub Pages 更新方式

在原 homework-planner repository 的 main branch，覆蓋 index.html、sw.js、README.txt。
原 manifest.webmanifest、icon-192.png、icon-512.png 三個檔案保持不變。
Commit changes 後，確認 GitHub Pages 部署完成。iPad 從網頁或主畫面重新開啟；如果仍顯示舊版，完全關閉後重新開啟一次或重新整理 Safari 網頁。

v3 改動：取消家長模式與 PIN；科目及項目連動下拉選單、自由輸入及細節欄位；建立新的一天會清空所有作業及時間（有確認提示）；保留計時、排序、編輯、刪除、進度、完成鼓勵與離線使用。
首次更新會讀取舊版同一 localStorage key，轉換既有作業；手動建立新的一天才清空。新裝置從空清單開始。
清單日期在建立新的一天時更新，不會在午夜自動刪除作業。重置完成紀錄只清除時間與完成狀態，保留作業。
資料僅存在當前裝置，不跨裝置同步。請勿為了更新而先清除 Safari 網站資料，否則作業資料也會消失。
