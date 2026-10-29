# nico downloader Wiki

ニコニコ動画の保存を支援する非公式Chrome拡張機能「nico downloader」の案内です。このWikiはリリース **5.1.0.0（2026年10月25日）** を基準に、リポジトリ上の修正も説明しています。説明文保存の修正（[Issue #34](https://github.com/masteralice3104/nico_downloader/issues/34)）はソースへ反映しており、配布版への反映状況はReleaseページで確認してください。

> 初めて使う方は[使い方](使い方)を確認してください。設定の初期値は「初期設定モード」がオンです。オフにして設定を保存すると利用できます。

## ガイド

| ページ | 内容 |
| --- | --- |
| [使い方](使い方) | インストール、初期設定、動画・ショートの保存 |
| [設定項目](設定項目) | 保存形式、ファイル名、表示 |
| [開発・サポート方針](開発・サポート方針) | 開発者の判断、PRの受付、対象外環境、権限・外部サーバーの考え方 |
| [困ったときは](困ったときは) | よくある問題、通信・保存の確認、報告方法 |

## 主な機能

- 通常動画（初期値は `sm` と数字）とショート（初期値は `ss` と数字）を保存します。
- MP4（映像と音声）またはAAC（音声のみ）を選べます。AACでは拡張機能による映像データの取得を省きます。
- 通常動画は基本のファイル名、または投稿者名・タイトル・動画番号を組み合わせたカスタム名を使えます。ショートは基本のファイル名を使います。
- 取得できた動画情報をMP4・AACのメタタグに記録します。通常動画は動画ID付きの詳細欄本文からもHTML・改行・リンクを含む全文、投稿日時、投稿者、ジャンル、シリーズ、件数を取得します。説明文の省略文への置換や、追加のAPI要求は行いません。
- 任意で、ページが受信したコメントJSONを動画と同名の `.json` として保存できます。初期値はオフです。
- 設定画面は右クリック設定や別画面の変更と同期し、未保存の入力は保持します。
- 設定読み込みの一時失敗を一度だけ自動再試行し、失敗が続く場合も設定を消さずに再読み込みできます。動画切り替え後は失敗状態を解除し、保存要求済みの動画では完了表示と実際の保存名を復元します。これらの復旧修正と設定画面の更新案内はリポジトリのソースに反映しています。配布状況はReleaseページで確認してください。
- 設定と必要な動画情報が揃うまでは「読み込み中…」で保存を無効化し、確定した保存名を表示してから有効にします。表示した名前と形式を保存開始時に固定します。処理中は状態を表示し、保存要求後のチェック表示はブラウザーへ保存を渡したことを示します。

## 動作環境と注意

- 対象ブラウザーはChrome最新版です。Chrome以外（Edgeなど）はサポート対象外です。
- OSはWindows 11 23H2以降、CPUはAMD Ryzen Zenプロセッサより新しいもの、メモリ8GB以上（16GB以上を推奨）、回線100Mbps以上を案内しています。macOSは動作保証対象外です。
- 動画の長さや他のアプリの使用状況により、メモリ不足や処理失敗が起きる場合があります。暗号化された動画には対応しません。
- Chromeの複数ファイルダウンロード許可が必要になる場合があります。
- 不正な目的で使用しないでください。

## リリースと入手先

[5.1.0.0 リリース](https://github.com/masteralice3104/nico_downloader/releases/tag/5.1.0.0)から `nico_downloader_5.1.0.0.zip` を入手できます。ZIPを展開するとルートに `manifest.json` があります。Chromeの「パッケージ化されていない拡張機能を読み込む」で使う場合はZIPを展開し、`manifest.json` があるフォルダーを読み込みます。GitHubが自動生成するソースZIPは拡張機能の配布ZIPではありません。Chrome Webストア版への反映には時間差があるため、ストア版が5.1.0.0とは限りません。

## フィードバック

開発者はTwitter（X）で「nico downloader」をエゴサしています。感想や使用報告には「nico downloader」を含めて投稿してください。使い方の質問・相談・改善アイデアは[Discussions（掲示板）](https://github.com/masteralice3104/nico_downloader/discussions)へ、不具合の報告は[GitHub Issue](https://github.com/masteralice3104/nico_downloader/issues/new)へお願いします。

## 関連リンク

- [Chrome Webストア](https://chromewebstore.google.com/detail/nico-downloader/dncjcadpoakefjpnabimpalenliehbig)
- [リポジトリ](https://github.com/masteralice3104/nico_downloader)
- [リリース一覧](https://github.com/masteralice3104/nico_downloader/releases)
- [Discussions（掲示板）](https://github.com/masteralice3104/nico_downloader/discussions)
- [Issue一覧](https://github.com/masteralice3104/nico_downloader/issues)
