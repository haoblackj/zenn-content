# zenn-content

Zenn の記事管理リポジトリです。

## ディレクトリ構成

- `articles/` — 記事 Markdown
- `books/` — Book Markdown
- `images/` — 記事で使う画像

## よく使うコマンド

- 依存関係のインストール：`npm ci`（Node.js 22.12 以上）
- 記事の作成：`npx zenn new:article --slug <slug>`
- ローカルプレビュー：`npx zenn preview`
- 文章チェック：`npx textlint "articles/**"`

## 運用メモ

- PR を作成すると `.github/workflows/reviewdogs.yml`（`textlint` + `reviewdog`）が警告をコメントします。
- 記事の予約投稿は Zenn 本体の `published_at` を使います。
- 依存関係の更新は Dependabot（週次）で PR が作成され、patch/minor は自動マージされます。
