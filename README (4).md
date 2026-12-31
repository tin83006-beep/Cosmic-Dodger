# STAR DASH｜星際閃躲

一款使用原生 HTML、CSS、JavaScript 製作的簡單瀏覽器小遊戲。無需安裝套件，也不需要伺服器。

## 遊戲玩法

1. 按下「開始遊戲」開始挑戰。
2. 操控太空船左右移動，收集金色星星，每顆可獲得 **10 分**。
3. 避開紅色隕石；碰到隕石會失去一顆生命。
4. 一共有 **3 顆生命**，生命歸零時遊戲結束。
5. 撐得越久，分數越高；最高分會保存在目前瀏覽器中。

## 操作方式

- **電腦：** 使用 `←`、`→` 或 `A`、`D` 移動。
- **手機／平板：** 按住畫面下方的左右按鈕移動。
- **重新開始：** 遊戲結束後按「再玩一次」，也可在開始畫面按空白鍵。

## 如何遊玩

直接用瀏覽器開啟 `index.html` 即可。

## 發佈到 GitHub Pages

1. 在 GitHub 建立一個新的 Repository。
2. 將 `index.html` 上傳到 Repository 根目錄。
3. 將本檔案 `README.md` 也上傳到根目錄。
4. 進入 Repository 的 **Settings → Pages**。
5. 在 **Build and deployment** 選擇 **Deploy from a branch**。
6. Branch 選 `main`、資料夾選 `/(root)`，按 **Save**。
7. 等待 GitHub Pages 部署完成，網站網址通常會是：
   `https://你的GitHub帳號.github.io/Repository名稱/`

## 檔案

- `index.html`：完整遊戲，所有 HTML、CSS、JavaScript 都在同一個檔案。
- `README.md`：遊戲介紹、玩法及 GitHub Pages 發佈方式。

## 技術

HTML5 Canvas、CSS、原生 JavaScript。沒有外部套件或圖片依賴。
