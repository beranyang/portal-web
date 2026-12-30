# portal-web

員工入口的網頁（GitHub Pages）。登入後只顯示自己能用的系統與連結。

- 不放任何密碼、金鑰、員工資料、連結清單或試算表 ID；卡片內容登入後才由後端回傳。
- `config.js`：後端與登入網址（不是秘密）。
- 裝置金鑰存在本網域的 localStorage（`deviceKey_v1`，與同網域其他系統共用）。
