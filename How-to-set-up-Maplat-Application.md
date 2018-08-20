本ページでは、Maplatのアプリをセットアップする方法を記述します。  
このドキュメントは[Maplat](https://github.com/code4nara/Maplat/wiki)のバージョン0.2.6、および[MaplatEditor](https://github.com/code4nara/MaplatEditor/wiki)のバージョン0.1.1を元に記述しています。  
それ以降のバージョンの場合、ドキュメントの更新が追いついておらず細かな差異が存在する可能性がありますので、うまく動かない場合は[Issuesページ](https://github.com/code4nara/Maplat/issues)にてお問い合わせください。

### 1. Maplatのサンプルパッケージをダウンロードする
まず、Maplatのサンプルパッケージをダウンロードしてください。  
ダウンロードは[こちらのリンク](https://github.com/code4nara/Maplat/raw/master/example.zip)から行うことができます。  
zipファイルなので解凍してください。  
その解凍内容をWebサーバ上に配置し、index.htmlにアクセスするだけで、盛岡の古地図2枚を含んだサンプルMaplatが動作します。  
（残念ながら、モダンブラウザのファイルアクセスセキュリティ設定の関係上、Maplatはローカルフォルダからの実行はできません。必ずWebサーバに配置してください。）  
サンプルが動作するのを確認したら、次の手順に移ってください。

### 2. サンプルパッケージの中身を確認する
では、サンプルパッケージの中身を確認してみましょう。  
全てのファイルをリストアップはできませんが、だいたい以下のような構成になっています。
```
├apps
│  └sample.json
├dist
│  └いくつかのjs/cssファイル
├fonts
│  └いくつかのフォントファイル
├img
│  └いくつかの画像ファイル
├index.html
├locales
│  └いくつかの多言語化用ファイル/フォルダ
├maps
│  └いくつかの地図定義json
├parts
│  └いくつかのUIパーツ用画像
├tiles
│  └いくつかの地図タイルフォルダ
└tmbs
   └いくつかの地図選択UI用サムネイルファイル
```
