Maplatのアプリケーションデータフォーマットについて記載します。

## アプリケーションデータとは
複数の地図データなどを集めて、地図切り替え可能なアプリケーションとして定義するためのjsonファイルです。  
アプリケーションデータはMaplatのルートフォルダ下に"apps"フォルダを作成し、その下に置かれます。  
ファイル名は "アプリケーションID(一意なもの)".jsonです。  
サンプル動作用html([release.html](https://github.com/code4nara/Maplat/blob/master/release.html)、[debug.html](https://github.com/code4nara/Maplat/blob/master/debug.html))では、クエリストリングに`appid=[アプリケーションID]`を指定することで呼び出すことができます。

### データスキーマ
```maplat_application-schema.yml
---
$schema: "http://json-schema.org/draft-04/schema#"
title: "Maplat Application"
type: "object"
required: # 必須のプロパティを定義
  - "app_name"
  - "home_position"
  - "default_zoom"
  - "sources"
properties:
  app_name:
    type: "string" # アプリケーションタイトル。サンプル動作用htmlではhtml/head/titleに設定されます。
  fake_gps:
    type: "boolean" # アプリ動作テスト用の、擬似GPS機能をオンにするかどうかを設定します。デフォルトはfalse。
  fake_center:
    type: "string" # 擬似GPS機能動作時の中心箇所の名称を指定します。（中心箇所の経緯度自体はhome_positionで指定します）
  fake_radius:
    type: "number" # 擬似GPS機能動作時のGPS誤差円の半径をmで指定します。
  home_position:
    type: "array" # 標準地図時のアプリケーションのホームポジション、擬似GPS機能動作時の乱数分布中心にもなります。
    items:
      type: "number" # 1つ目は経度、2つ目は緯度 
      minItems: 2
      maxItems: 2 
  default_zoom:
    type: "number" # 標準地図時のアプリケーションのデフォルトズームを設定します。
  sources:
    type: "array" # アプリケーションで利用する地図の一覧です。ベース地図とオーバーレイ地図を最低1つずつ設定する必要があります。
  pois:
    type: "array" # POIピンの設定を行います。将来的には外部定義や地図側での定義なども行えるようにする予定です。
```
