# rafu-site

Rafu の販売ページ（GitHub Pages、公開リポジトリ）。ページは 2 枚だけ：`index.html`（作品と Buy ボタン）、`legal.html`（特定商取引法に基づく表記）。

- 作品を足す：`index.html` のコメントの中の 1 ブロックを写して埋める。写真は `works/` に（横 1600 px くらいの JPEG）。Buy のリンクは Stripe の Payment Link
- 売れたら：Buy の `<a …>` を `<span class="sold">Sold</span>` に替える
- ドメイン：`CNAME` ファイルに `rafu.<domain>` を 1 行。DNS にそのサブドメインの CNAME を `<GitHubのユーザー名>.github.io` へ向ける。GitHub の Settings → Pages で Custom domain と Enforce HTTPS
