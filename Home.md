# nico downloader Wiki

ニコニコ動画の保存を支援する、非公式のChrome拡張機能「nico downloader」の日本語ガイドです。

**はじめて使う方は、[使い方](使い方)の初期設定から始めてください。初期設定モードがオンのままではダウンロードできません。**

## ガイド

| ページ | 内容 |
| --- | --- |
| [使い方](使い方) | 導入、初期設定、通常動画・ショートの保存手順 |
| [設定項目](設定項目) | 保存形式、ファイル名、通常動画専用のカスタム設定、言語、詳細設定 |
| [困ったときは](困ったときは) | ボタンが出ない、取得・変換・保存で止まる場合の確認、Issueへの報告 |

## できること

- 通常動画（既定では `sm`＋数字）とショート（`ss`＋数字）の保存を支援します。
- MP4（動画）またはAAC（音声のみ）で保存できます。
- 通常動画では、投稿者名・動画タイトル・動画番号を組み合わせたファイル名を設定できます。
- ダウンロード・変換・保存待ちの間はアイコンが回転し、保存要求を行った後はチェックアイコンでグレーアウトします。

ショートは「基本のファイル名」を使います。通常動画専用のカスタム保存名は反映されません。

## 利用環境・注意事項

- サポート対象はChromeです。EdgeなどChrome以外のブラウザーは対象外です。
- リポジトリで案内している環境はWindows 11 23H2以降、メモリ8GB以上（推奨16GB以上）です。macOSは動作保証対象外です。
- 動画データの処理にメモリを使用します。長い動画や他のアプリの使用状況によって、処理に失敗する場合があります。
- 暗号化された動画には対応しません。不正な目的で使用しないでください。
- **プロフェッショナル設定（ここの設定についてはサポートしません）。** 通常は変更不要です。

## このWikiの対象

このWikiは、2026年10月25日時点の[`v4`ブランチの実装（`3d0fd42`）](https://github.com/masteralice3104/nico_downloader/tree/3d0fd4200676ba715a8c8f5694ec1d4b2c4eb74f)を基準にしています。マニフェストのバージョン表記は `5.0.0.22` です。Chrome Webストアの配布版と、説明している画面・機能が異なる場合があります。

## 感想・使用報告もお待ちしています

開発者はTwitter（X）で「nico downloader」をエゴサしています。

**ぜひ「nico downloader」を含めてツイートしてください！** 使ってみた感想や「動いた！」という使用報告など、お気軽にどうぞ。

不具合の詳しい報告や対応が必要な内容は、[GitHubのIssue](https://github.com/masteralice3104/nico_downloader/issues/new)へお願いします。

## 関連リンク

- [Chrome Webストア](https://chromewebstore.google.com/detail/nico-downloader/dncjcadpoakefjpnabimpalenliehbig)
- [リポジトリ・README](https://github.com/masteralice3104/nico_downloader)
- [Issue一覧](https://github.com/masteralice3104/nico_downloader/issues)
- [不具合や要望のIssueを作成](https://github.com/masteralice3104/nico_downloader/issues/new)
