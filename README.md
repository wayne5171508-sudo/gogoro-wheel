# 車主推薦抽獎轉盤

門市平板用的抽獎轉盤：選門市、輸入車牌、轉一次。中獎結果和扣庫存都在資料庫裡完成，網頁改不了結果。

- 前台：<https://wayne5171508-sudo.github.io/gogoro-wheel/>
- 後台（要密碼）：<https://wayne5171508-sudo.github.io/gogoro-wheel/admin.html>

| 檔案 | 用途 |
|---|---|
| `index.html` | 前台轉盤 |
| `admin.html` | 後台：門市、獎品、各門市庫存、中獎紀錄 |
| `config.js` | Supabase 網址與公開金鑰（`sb_publishable_…`，本來就會給瀏覽器看到） |
| `scene.html` | 前台背景動畫 |
| `.github/workflows/keepalive.yml` | 每天讀一次轉盤（設定台灣 09:17，GitHub 常延後幾小時），避免 Supabase 免費版閒置暫停 |

## 怎麼改

- 獎品、庫存、門市：直接在後台改，不用動程式。
- 網頁：先 `git pull` 拿最新版再改，**不要用電腦裡的舊檔蓋掉**，線上版曾直接在 GitHub 上改過。
- 資料庫的表和函式只存在 Supabase，這個 repo 沒有備份。改之前先到 Supabase 的 SQL Editor 把現有函式複製出來存檔。
- 絕對不要把 `secret`／`service_role` 金鑰或後台密碼放進這個 repo，它是公開的。

## 怎麼上線

推到 `main` 就會由 GitHub Pages 自動發布，約 1 分鐘生效。門市正在用，改完先用平板開前台確認門市選單和獎品有出現。

## 壞掉先看這裡

前台顯示「網路連線失敗」，多半是 Supabase 被暫停：登入 Supabase，在該專案按 **Resume project**，資料會保留。再到 GitHub 的 Actions 看「每日自動連線」為什麼沒成功。

## 出處

背景動畫是 [SVG 動畫圖鑑](https://svg-scene-atlas.pages.dev/) SC-01 台灣老街，CC BY 4.0。前台的出處標示要保留。
