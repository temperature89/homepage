# temperature89 | Portfolio

情報系学部で学ぶ temperature89 のプロフィールサイトです。自己紹介、趣味、制作物、競技プログラミング、スキル、外部アカウントを1ページにまとめています。

## 開発

```sh
npm install
npm run dev
```

## ビルド

```sh
npm run build
```

## 主なファイル

- `src/pages/index.astro` — 1ページの各セクション
- `src/layouts/Layout.astro` — 共通ヘッダー、ページ内ナビゲーション、フッター
- `src/styles/global.css` — サイト全体のスタイル
- `public/images/profile.png` — プロフィール画像

作品の追加・編集は `src/pages/index.astro` の `featuredProjects` と `moreProjects` を変更してください。GitHubのリポジトリURLは各作品の `url`、画像は `public/images/projects/` に置いて `image` に `/images/projects/ファイル名.png` の形式で設定できます。画像の代替テキストは `imageAlt` に設定してください。最初の4件は2列で表示され、5件目以降は「もっと見る」から展開できます。
