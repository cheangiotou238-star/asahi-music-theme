## asahi-music-theme（music.shiratoriasahi.com）目前進行狀態 (active_context)
- 獨立 WordPress 主題：首頁 `front-page.php` + DISCOGRAPHY 作品牆 + Plyr 播放器。
- 四語系（ja/zh/en/pt）：`functions.php` 的 `asahi_get_dictionary()` + `asahi_t()`；header 切換器以 localStorage + `?lang=` 驅動。
- 已於首頁 DISCOGRAPHY 下方、Footer 上方新增「Omnichannel Cross-Link & Spotify 80/20」深色卡片區塊（`.crosslink-lab`）。
- 區塊含兩個外導按鈕：https://shiratoriasahi.com 與 https://x.com/JPopMetrics（開新分頁），以及 Spotify 80/20 播放器 iframe。
- 配色 token：#0B0F19 背景、#FF4D6D 珊瑚紅、#00F5D4 霓虹青；響應式（<768px 單欄）。
- 作品隔離紅線：僅呈現白鳥朝陽 / Shiratori Asahi 日系作品，禁止 KAGEZERO 內容與個人地理資訊。