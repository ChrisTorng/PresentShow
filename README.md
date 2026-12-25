# PresentShow

![操作畫面](docs/project-preview.webp)

純前端聚會投影工具，支援繁體中文主控台、YAML／JSON 設定、歌詞、獨立投影視窗、動畫背景與媒體播放，並以 Cloudflare WebSocket 同步主領手機。

[正式網站](https://present-show.christorng.idv.tw/) · [完整範例](https://present-show.christorng.idv.tw/?config=examples/sample.yml) · [主領介面](https://present-show.christorng.idv.tw/src/leader/singer.html)

## 使用

1. 開啟網站，選取範例、本機 YAML／JSON 或輸入設定網址。
2. 按「開啟投影視窗」，移至第二螢幕並全螢幕顯示。
3. 點縮圖預選，再點同頁播出；方向鍵換頁、空白鍵開始／暫停。支援輪播、背景與媒體獨立控制、緊急靜音／遮蔽。
4. 若瀏覽器阻擋媒體自動播放，在投影視窗啟用播放與聲音。

## 特色

- 一份歌曲內容可多次編排，支援段落、空白頁、反覆、長文字自動分頁以及 YAML 設定編輯與另存。
- 固定 seed 的動畫背景、雙色與 CSS/JS 效果；跨頁可保持音訊及影片播放。
- YouTube、音訊、影片、嵌入網頁及 Canva（受來源嵌入政策限制）。
- 主領連線：掃 QR Code 加入、同步歌詞與目前／下一頁；權限分瀏覽、預約、控制。HTTPS 頁面可請求螢幕常亮。
- 私人素材使用本機選檔與選取素材資料夾，不需要公開上傳。

## 設定與開發

以 [examples/sample.yml](examples/sample.yml) 為範例，素材使用相對路徑。私人設定放在 `private/` 或 `*.private.yml`，Git 與正式建置均排除。遠端設定需支援 CORS；本機網路讀取依瀏覽器權限。

Node.js 20+：

```sh
npm install
npm start
npm test
npm run build
```

本機網址 http://localhost:4173/ ；同網路手機請用主控電腦的區網網址。GitHub Pages 發布 `dist/`，Cloudflare Worker 只處理同步與 Durable Object。連線權限仍由主控管理。

## 授權

[MIT License](LICENSE)。
