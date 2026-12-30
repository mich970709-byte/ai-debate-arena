# 記憶翻牌大挑戰

一個使用 HTML、CSS、JavaScript 製作的單檔網頁小遊戲，不需要安裝套件，也不需要資料庫或 API。

## 遊戲玩法

1. 選擇難度：簡單（6 組）、普通（8 組）或困難（10 組）。
2. 按下「開始／重新開始」。
3. 點擊卡片翻開圖案，每次可以翻開兩張。
4. 如果兩張圖案相同，就會配對成功並保留翻開狀態。
5. 如果圖案不同，卡片會在短暫顯示後自動蓋回去。
6. 找出全部配對即可獲勝。畫面會顯示翻牌次數與完成時間。

## 檔案

- `index.html`：完整遊戲，包含 HTML、CSS 和 JavaScript。
- `README.md`：遊戲介紹與玩法說明。

## 如何在電腦執行

直接用瀏覽器開啟 `index.html` 即可。

## 如何使用 GitHub Pages

1. 建立一個 GitHub Repository。
2. 將 `index.html` 和 `README.md` 上傳到 Repository 根目錄。
3. 進入 Repository 的 **Settings**。
4. 左側選擇 **Pages**。
5. 在 **Build and deployment** 的 **Source** 選擇 `Deploy from a branch`。
6. Branch 選擇 `main`，資料夾選擇 `/ (root)`，按 **Save**。
7. 等待部署完成，GitHub Pages 會顯示網站網址。

## 技術

- HTML：網頁內容與卡片結構
- CSS：遊戲介面與響應式排版
- JavaScript：洗牌、翻牌、配對、計時與難度設定
