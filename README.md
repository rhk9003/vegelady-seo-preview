# 羽試國考培育學院・SEO 文章審核頁

給客戶審核文章用的預覽頁＋文字修改器（版型與修改器沿用 `rhk9003/vegelady-course-preview`）。網址：https://rhk9003.github.io/vegelady-seo-preview/

- `index.html` 總覽；`01-site.html` 第 01 篇官網版；`01-104.html` 第 01 篇 104 學習版
- 頁面由 D&J 本機的產生器從文章正本（md）轉出，不要直接改這裡的 HTML
- 文字修改層：右下角「提出文字修改」，可框選部分文字或點整段；草稿存在瀏覽器 localStorage（鍵 `yushi-copy-review:<page>:<revision>`），沒有後端、不會自動傳送，使用者按「複製給 Dennis」或下載修改單再傳
- 每頁 `<body>` 的 `data-review-page`／`data-review-revision` 決定草稿歸屬；改了文字要提高 revision，舊草稿會被擋下不套錯位置
- 頁面有 noindex，但這是公開網址，noindex 不代表存取保護
