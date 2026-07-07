# 送迎連絡 配信ページ（GitHub Pages）

送迎業務管理システム（Google Apps Script）を iframe で埋め込み表示するラッパページです。
Apps Script 標準の警告バナー（「このアプリケーションは…」）を表示させずに、
運転者・保護者へ配布するリンクの入口として使います。

- `index.html` … 開いた URL のクエリ（`?page=...&token=...`）をそのままアプリへ引き継いで表示する
- 配布リンクの形: `https://<user>.github.io/<repo>/?page=parent_home&token=（各家庭のトークン）`
- アプリ本体の URL を変えた場合は `index.html` の `APP_EXEC_URL` を更新すること
- 管理者用（Google ログイン必須）はこのページ経由では動かないため、従来どおり直接 URL を使う
