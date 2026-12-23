# 水豚君溫泉點心大作戰 🦫🍊

療癒系日式溫泉主題接物小遊戲。接住橘子與草莓、避開炸彈，挑戰最高分！

## 線上遊玩

部署到 GitHub Pages 後即可透過網站網址遊玩。

## 本機預覽

1. 下載或 Clone 此專案。
2. 使用瀏覽器開啟 `index.html`。

也可以在專案資料夾啟動簡易本機伺服器：

```bash
python -m http.server 8000
```

再開啟 <http://localhost:8000>。

## 操作方式

- **鍵盤：** ← / → 或 A / D 移動水豚。
- **滑鼠／觸控：** 在遊戲畫布上移動。
- **手機：** 使用畫面下方的左右控制按鈕。
- **暫停：** 遊戲開始後，點擊狀態列的暫停按鈕。
- **全螢幕：** 點擊右上方全螢幕按鈕。

## GitHub Pages 部署

1. 在 GitHub 建立一個新的 Repository。
2. 將本資料夾中的檔案上傳至 Repository 根目錄。
3. 開啟 Repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 中選擇 **Deploy from a branch**。
5. Branch 選擇 `main`，資料夾選擇 `/(root)`，按下 **Save**。
6. 等待部署完成，GitHub Pages 會提供網站網址。

## 專案結構

```text
capybara-onsen-github/
├── index.html
├── README.md
└── .gitignore
```

## 技術

- HTML5
- CSS
- JavaScript
- Canvas API
- Tailwind CSS CDN
- Google Fonts

> 本專案使用 Tailwind CSS CDN 與 Google Fonts，首次載入時需要網路連線。
