# kasugai-canvas-web

KASUGAI Canvas のエンジン(`web/` 一式)を静的配信する公開ホスト。

QGIS プラグイン `geo_webview` が出力する `.kasc`+`DATA/` を、
KASUGAI Canvas 未インストール環境でもブラウザ再生できるようにする
ための CDN 的な配信先。

**エンジン本体のみを配信**し、プロジェクトデータ(`projects/`)は同梱しない
（デモ・テストデータは [kasugai_canvas_webGIS](https://yamamoto-ryuzo.github.io/kasugai_canvas_webGIS/)
等の外部データホストが持ち、`?kasc=` で指定して再生する）。

## 連携思想における位置づけ

この CDN は「**QGIS プロジェクトを唯一の正本とし、Web 側はその写像とする**」
というコア方針(正本: `C:\devin\AGENTS.md`「コア方針 — QGIS↔Web 連携思想」)の
**配布形態の1つ**である。`.kasc`+`canvas_data/` がエンジン非依存の写像形式
であるため、エンジン=CDN・データ=外部ホストというサーバレス分離が成立する。
写像の交換可能性を損なう変更(特定配信形態に固有の意味論を形式へ持ち込む等)は行わない。

## 使い方・詳細

**ガイド**: <https://yamamoto-ryuzo.github.io/kasugai-canvas-web/guide/>

エンジン説明・使い方・QGIS からの出力手順などの詳細はすべてガイドに集約しています。

- **公開 URL**: `https://yamamoto-ryuzo.github.io/kasugai-canvas-web/`（`stable/` へリダイレクト）
- **起動形式**: `…/kasugai-canvas-web/<stage>/<engine>/?kasc=<url>`
- **ステージ**: `stable/`(安定版・既定) / `unstable/`(開発版) / `V6/`(固定スナップショット)
- **チャンネル履歴**: <https://yamamoto-ryuzo.github.io/kasugai-canvas-web/history.html>
  （各チャンネルのバージョンバッジ・stable/unstable 差分・デプロイ履歴。
  `history.json` はチャンネルへの push 時に Actions が git log から再生成する。`tools/generate_history.py` で手動再生成も可）

## 正本と更新ルール

- **正本は `yamamoto-ryuzo/kasugai_canvas` の `web/`**。このリポジトリは
  発行物のみ置き、直接編集しない
- `unstable/`・`stable/` はどちらも kasugai_canvas 側の `web/` を直接同期する
  (`--channel` がコピー先を選ぶだけで、格上げ・再ビルドの概念はない)
- 同期は kasugai_canvas 側の `python tools/publish_cdn.py` で実行

## セキュリティ

配布バイナリ(`*.zip`/`*.exe` 等)はコミット前(pre-commit)と CI(ClamAV)で
ウイルススキャンされる。手順と検知時の対処フローは
[SECURITY.md](SECURITY.md) を参照。

## ライセンス

[MIT License](LICENSE)。コンテンツの正本は `yamamoto-ryuzo/kasugai_canvas` の `web/` であり、ライセンスも正本に準じます。

## 免責事項

本システムは個人のPCで作成・テストされたものです。  
ご利用によるいかなる損害も責任を負いません。

<p align="center">
  <a href="https://giphy.com/explore/free-gif" target="_blank">
    <img src="https://github.com/yamamoto-ryuzo/QGIS_portable_3x/raw/master/imgs/giphy.gif" width="500" title="avvio QGIS">
  </a>
</p>
