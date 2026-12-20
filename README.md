# 誰是柏根？ 遊戲包

純靜態網站，不需要建置（no build step）。把整個資料夾原樣上傳到任何靜態網站主機即可：Netlify、Vercel、GitHub Pages、Cloudflare Pages 都可以。

## 內容
- `index.html`：整個遊戲（HTML + CSS + JS 都在這一個檔案）
- `img/`：角色圖層與縮圖
- `bgm.mp3`：背景音樂（第一次點畫面後開始播放，右下角可以靜音）

## 遊戲模式
- 誰是柏根？：一支手機輪流玩，或開房間用兩支手機連線
- 柏根記憶卡：兩人輪流翻牌
- 奇蹟柏柏：換裝，最後可以選背景顏色並存成圖片

## 兩支手機連線
用 Supabase Realtime 的 presence 頻道同步，沒有資料表，也不存任何資料。
設定在 `index.html` 裡的 `window.BG_SUPA = { url, key }`。
- key 是 Supabase 的公開 anon key，本來就設計放在前端，不是密鑰。
- 若要換成自己的 Supabase 專案，改這兩個值即可；專案的 Realtime 要允許公開頻道（預設就是允許）。
- 拿掉 `BG_SUPA` 那兩行 script 的話，兩支手機模式會停用，其他模式照常能玩。

## 部署注意
- 網站必須是公開的，不要開登入或密碼保護，否則朋友打不開。
- 邀請連結格式：`https://你的網址/#房間代碼`
