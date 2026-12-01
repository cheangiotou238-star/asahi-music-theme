## shiratoriasahi-portfolio (WordPress 個人品牌網站 shiratoriasahi.com)
- 架構：Hostinger WordPress 託管 (`shiratoriasahi.com`) + 自訂 Child Theme (子主題樣式)，展示音樂製作人/創意總監 Shiratori Asahi (白鳥旭) 作品集，透過 SSH / Git 連結本地 VS Code Cline 進行自動化修改與部署。

## asahi-music-theme（music.shiratoriasahi.com）
- 獨立 WordPress 主題（非子主題）：`front-page.php` 首頁 + `song` CPT + Plyr 播放器 + Color Thief 動態背景；四語系（ja/zh/en/pt）由 `functions.php` 的 `asahi_get_dictionary()` + `asahi_t()` 驅動；樣式集中於 `style.css`，前端行為於 `assets/js/frontend.js`。