# FAQ（日本語）

Maplat についてよくある質問。

## 目次

- [商用利用できますか?](#商用利用できますか)
- [MaplatEditor はどこで手に入りますか?](#maplateditor-はどこで手に入りますか)
- [過去のバージョンはどんなライセンスでしたか?](#過去のバージョンはどんなライセンスでしたか)
- [古地図を自作のアプリに組み込めますか?](#古地図を自作のアプリに組み込めますか)
- [広島のデモが 404 です](#広島のデモが-404-です)
- [関連ページ](#関連ページ)

---

## 商用利用できますか?

はい。Maplat は **Apache License 2.0** で公開されており、商用利用・改変・再配布が
可能です。特許条項（Patent No. 6684776）も含まれます。詳細は
[README](../blob/master/README.ja.md) のライセンス節を参照してください。

## MaplatEditor はどこで手に入りますか?

[MaplatEditor](https://github.com/code4history/MaplatEditor) はデスクトップ
アプリケーション（データ作成ツール）です。npm には非公開
（`package.json` の `private: true`）ですが、GitHub のリリースページから
バイナリを取得できます。

## 過去のバージョンはどんなライセンスでしたか?

0.12.2 未満の過去のバージョンは "Maplat Limited License 1.1"（制限ライセンス）
で公開されていました。0.12.2 以降は Apache License 2.0 へ復帰しています。
npmjs.com では過去バージョンの制限ライセンス表記が残存しますが、これは npm の
仕様です（C.3・[known-discrepancies](../blob/master/FOSS4G_PREPARE/doc-architecture/known-discrepancies.md) 参照）。

## 古地図を自作のアプリに組み込めますか?

はい。CDN・npm（`@maplat/ui`）のいずれかから Maplat を取り込み、
MaplatEditor で作成した地図データを配置することで組み込めます。
詳しくは [Tutorials](Tutorials.ja)・[README](../blob/master/README.ja.md) の
Quick Start を参照してください。

## 広島のデモが 404 です

`s.maplat.jp/r/hiroshimamap/` のデモは既知の問題です
（[known-discrepancies E.1](../blob/master/FOSS4G_PREPARE/doc-architecture/known-discrepancies.md)）。
FOSS4G 2026 会期までに解消予定です。会期中は Code for History ブースにて
最新のデモをご案内します。

---

**[英語版はこちら / Read this page in English](FAQ)**

## 関連ページ

- [Home](Home.ja)
- [README](../blob/master/README.ja.md)
- [Gallery](Gallery.ja) — 動作中のデモ
