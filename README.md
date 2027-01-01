# FLIGHT DECK｜維也納測驗自製練習網站

這是一套根據個人測驗練習經驗所製作的**非官方** HTML 模擬器。與 SCHUHFRIED、航醫中心及航空公司無關，題目與模擬 PR 不代表正式常模。

## GitHub Pages 上線

1. 將本 ZIP 解壓縮。
2. 建立 GitHub repository，把 `index.html`、`games/`、`tools/`、`assets/` 等內容**一起放在 repository 根目錄**（不要多包一層 `flightdeck-github/`）。
3. GitHub → **Settings → Pages** → **Build and deployment → Deploy from a branch**，選取 `main` 和 `/ (root)`，儲存。
4. 網站通常位於 `https://<你的使用者名稱>.github.io/<repository 名稱>/`。部署實際完成時間取決於 GitHub。

所有遊戲都是靜態 HTML，不需要額外建立後端，不需要公開任何 API 金鑰。

## 最新遊戲與入口

| 網址路徑 | 目前版本 | 說明 |
|---|---|---|
| `games/circle.html` | V2.2 | 32 個大圓周圈圈、空白鍵、連續 **30 分鐘且不能暫停**；隨機 10–24s、25–58s、70–155s 不出跳格的間隔分布（練習參數），結束後顯示漏按、誤按、反應時間與自製指數模擬 PR。切換背景仍計時但成績標記中斷。 |
| `games/dt.html` | V4.1 | 2×5 圓燈、左右踏板、高低音，50%／30%／20%，自動調速。 |
| `games/smk.html` | V1 | 立披薩、風力擾動、雙手控制；PS4 雙軸的共用映射尚待整合。 |
| `games/signal.html` | V1 | 黑底 6×10 白點、隨機正方形識別。 |
| `games/numbers.html` | V5.1 | 六頁刪數字、左側每行至少一個刪除線；內含統一控制盤設定。英文背景題未完成。 |
| `games/numbers.html#settings` | V5.1 | 統一正版控制盤 → PS4／鍵盤設定。 |
| `tools/ps4-test.html` | V1 | PS4 搖桿接線／藍牙識別測試。 |

**圓圈圈控制**：`Enter` 開始，`Space` 偵測到跳格時作答。沒有暫停鍵，不能透過 `P`、`Esc`、切換分頁暫停。在瀏覽器背景節流時，畫面刺激可能無法準確顯示，因此標記測驗中斷，該場不顯示有效模擬 PR。

**PR 特別注意**：本專案沒有正版常模資料。`PR = floor(90 × exp(-0.30 × 漏按 - 0.16 × 誤按))` 是自訂練習曲線；零錯誤基礎 90，反應快可最多加 9 分。**請勿當作正式 PR、錄取或醫療適任判斷。**

## 共用控制盤狀態

控制盤設定的 localStorage 鍵為 `flightdeck_v5_physical_controls`。因 GitHub Pages 所有檔案在同一個網域、同一個 repo 路徑上，共用該設定；目前 `games/numbers.html` 直接接入，`games/dt.html` 讀取其中按鍵對應。其他模擬器舊版還沒完全整合，請勿誤以為都已接上 PS4。

## 後續更新

可只替換 `games/` 對應的單一檔案，不需要改首頁連結。`archive/` 保留此前的歷史 HTML 版本，避免覆蓋掉舊版。

備註：原版圖片參考素材未納入公開網站資產；首頁只使用本站自製的示意圖與預覽圖片。測試設備建議使用桌面版 Chrome 或 Edge。
