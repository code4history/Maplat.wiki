Maplatのアプリケーションデータフォーマットについて記載します。

## アプリケーションデータとは
複数の地図データなどを集めて、地図切り替え可能なアプリケーションとして定義するためのjsonファイルです。  
アプリケーションデータはMaplatのルートフォルダ下に"apps"フォルダを作成し、その下に置かれます。  
ファイル名は "アプリケーションID(一意なもの)".jsonです。  
サンプル動作用html([release.html](https://github.com/code4nara/Maplat/blob/master/release.html)、[debug.html](https://github.com/code4nara/Maplat/blob/master/debug.html))では、クエリストリングに`appid=[アプリケーションID]`を指定することで呼び出すことができます。
