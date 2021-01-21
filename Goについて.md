

## 概要
Go言語（イメージキャラはほりねずみ）
* Googleが開発したプログラミング言語。「Golang」とも表記される。
* シンプルな言語
* 静的型付け、メモリ安全性、ガベージコレクションを備えるコンパイル言語
* メモリ破壊がなく、並行処理を得意とする、進化したＣ言語という側面がある（らしい）。


## 特徴
* ソースコードはルート以下のワークスペース内におかれ、ワークスペースは以下の3つのディレクトリ階層で構成。

　 src：主にGo言語のソースファイル

　 pkg：パッケージオブジェクト

　 bin：実行ファイル

## メリット
* 処理が高速
* 機械語へ直接変換のためコンパイルが早い
　　xxx.go => xxx.exe
* 並行処理に向いている（goroutineやchannelという方法）

・ goroutine

　　Goのランタイムによって管理される軽量スレッド。

　　関数の呼び出しに go をつけるだけで立ち上げることができる。

　　go Doanything(ctx)みたいな感じ。

・ channel

　　プロセス間で値をやり取りするための機能

　　goroutineをまたいで値の書き込みや受け取りができる。　

・　webサーバーシステム開発、アプリ開発向き

・　ライブラリが揃っている

## デメリット（？）
・　データ宣言が必須のため型不定のデータ処理には向かない

・　例外処理がない　　ex. try…catch　とか



### 必要な環境
　Linux（64ビットMIPS）、MacOS、Windows、Android（32ビットx86）、iOSで動作

　※Go言語はオープンソースプロジェクトで、BSDライセンスで提供されている

　ライセンス

　　BSDライセンス

サンプルコード
（いわゆる　”Hello,world”）

`package main`

`import "fmt"`

`func main(){`

  `fmt.Println("Hello,World")`

`}`



## インストール
**※AWS Cloud9を使用する場合にはインストールの必要はない**

パッケージがあるか確認

`$ amazon-linux-extras | grep golang`


あったら

`$ sudo amazon-linux-extras install -y golang1.11`※左記の場合Goバージョンはgolang1.11


インストールが無事終わったらバージョン確認

`$ go version`


## hello World を実行
1. go run コマンドを使用して、ソースコードファイル指定で実行する

`$ go run hello.go`


2.ビルドして実行ファイルを作成する

``$ go build hello.go``

`$ ./hello`



## Tips
・YouTubeもGoで書かれているとか。


***
文献引用・参照サイト：

・[Goを学びはじめるのに参考になるサイト](https://qiita.com/takanorig/items/18f6409dd830cc76a086)


・[プログラミング言語Goの情報サイト](http://golang.jp/)


・[Go（プログラミング言語）](https://ja.wikipedia.org/wiki/Go_(%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9E))

