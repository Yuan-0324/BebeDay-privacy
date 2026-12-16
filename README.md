# BebeDay 網站

https://bebeday.app/（GitHub Pages 自訂網域，DNS 在 Cloudflare）

這裡的檔案都由 BebeDay repo 的腳本產生，不要手動修改：

| 路徑 | 內容 | 來源 |
|---|---|---|
| `/`（`index.html`、`img/`） | App 介紹首頁 | `docs/site/`，用 `scripts/publish-site.sh <這個 repo 的路徑>` |
| `/privacy/` | 隱私權政策 | `docs/privacy-policy.html`，同上 |
| `/privacy-policy.html` | 轉到 `/privacy/`（舊連結） | `docs/site/privacy-policy.html`，同上 |
| `/circle/` | 親友圈網頁 | `scripts/publish-circle.sh` |
| `/redeem/` | 兌換 Pro 代碼 | `scripts/publish-redeem.sh` |
| `/admin/` | 成本報表（只有管理者拿得到資料） | `scripts/publish-admin.sh` |

新增最上層的檔案或資料夾時，記得加到 `.github/workflows/pages.yml` 的 `cp` 那一行。
