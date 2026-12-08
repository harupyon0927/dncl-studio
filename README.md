# DNCL Studio

授業用DNCLプログラム実行ツールです。

## 公開ページ

https://harupyon0927.github.io/dncl-studio/

## アップデートの仕組み

このサイトはGitHub Pagesで配信する静的Webアプリです。アプリ本体の更新は、GitHub上で変更を確認して `main` ブランチへ反映し、GitHub Pagesが新しいファイルを公開することで行います。

- `index.html` の `APP_VERSION` を更新します。
- `update-manifest.json` の `version`、`summary`、`notes` を同じ版に更新します。
- 変更をPull Requestで確認してから `main` に反映します。
- 利用者はアプリ内の「更新を確認」で公開版を確認し、「この内容で更新」で最新版ページを読み込み直します。

## セキュリティ上の注意

GitHubへの書き込みトークンをブラウザー側に置く方式は採用しません。公開サイトからリポジトリを書き換える機能は、認証情報の漏えいや第三者による改変につながるためです。更新の公開権限はGitHub側に保持し、Pull Requestで確認してから公開します。

## 現在の対応範囲

DNCL Studioは変数、四則演算、条件分岐、表示、ステップ実行に対応しています。繰り返しや配列などは今後の拡張対象です。
