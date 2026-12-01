## shiratoriasahi-portfolio 決策紀錄 (decision_log)
1. [紅線] 所有外觀與功能客製化必須寫在 Child Theme (子主題) 中，嚴禁直接修改 WordPress 核心檔或父主題，以免更新時被覆蓋。
2. [紅線] 透過 SSH/Git 同步至 Hostinger 時，禁止覆蓋 `wp-config.php` 與 `wp-content/uploads` 媒體庫。
3. [新增] 音樂站首頁 DISCOGRAPHY 下方加入「Omnichannel Cross-Link & Spotify 80/20 Playlist」深色卡片區塊（`.crosslink-lab`），打通 shiratoriasahi.com 與 X (@JPopMetrics) 雙向引流；採用 @JPopMetrics 深色卡配色 token：#0B0F19 / #FF4D6D / #00F5D4。四語系標題由 `asahi_t('lab_heading'/'lab_sub')` 提供，按鈕文字固定英文（品牌 CTA），Spotify 播放器為固定 playlist id `5NTYMw0E3vs5pAqzSuJ8Ra`。
4. [紅線] 作品隔離：音樂站僅呈現 Shiratori Asahi / 白鳥朝陽 日系作品，禁止引入 KAGEZERO 內容或個人地理資訊。