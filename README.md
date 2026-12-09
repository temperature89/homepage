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

競技プログラミングのレート履歴はAtCoderユーザー `temperature89` の公開履歴から取得し、現在・最高レートとグラフを表示します。データはサイトのビルド時に更新されます。

スキルアイコンはDeviconを利用しています。SQLは汎用のデータベースアイコンを使用しています。

ページは白を基調としたテーマで表示されます。フッターのテーマ切替ボタンで、従来の黒を基調としたテーマに切り替えられます。
