OSSはWebサーバーやデータベースといったミドルウェアや設定によってレスポンスに結構な差が出ます。

快適に利用するためにはこれらを調整して高速化したいところです。

構築したWordPressをチューニングして高速化に挑戦してみましょう。

### まずは現状確認

チューニング前後でちゃんと高速化していることを後で確認するために、まずは現状どのくらいの速度なのかを確認してみましょう。

WordPressに全くデータが入っていない状態で速度を測っても仕方ないので、とりあえずテストデータを入れます。

以下のページを参考にしてテストデータをインポートしてください。

http://nelog.jp/theme-test-data-ja

インポートが成功するとWordPressにテスト用の記事が作成されます。

この状態でpingdomというツールを使い速度を計測します。

http://tools.pingdom.com/fpt/

![pingdom](http://capture.heartrails.com/200x150/border?http://tools.pingdom.com/fpt/)

フロントエンドのトップページ(ブログ記事一覧の画面)のURLをフォームに入力して「Test Now」をクリックしてください。

しばらく待つと計測値が出るので「Load Time」をメモしておきましょう。

このLoad Timeを短くすることを目標に高速化していきます。

※ pingdomは計測するごとに別の場所からサイトに接続するため、どこから測っているか確認してください
　（例：Tested from Stockholm, Sweden、など）

### 課題１：Nginx　+ PHP-FPM構成に変更して高速化しよう

---

Apacheよりも高速化することを期待できるNginx + PHP-FPM構成への変更に挑戦してみましょう。　

#### Nginxのインストール

Nginxは静的なファイルの高速配信に優れたWebサーバーソフトウェアです。

Apacheの代わりとして用います。

yumでデフォルトのリポジトリからインストールすることができるので、インストールしてみてください。

#### PHP-FPMのインストール

Apacheの場合、mod_phpというモジュールがPHPを実行してくれるのでPHPさえインストールしていれば動きますが、Nginxの場合はPHPだけ外部のプロセスで実行する必要があります。

そこで登場するのがPHP-FPMです。

PHP-FPMはPHPのFastCGIと呼ばれる実装の１つで、PHPを実行する機能を持ったプロセスが常駐します。

このプロセスに対してWebサーバーがPHPの処理だけを投げることでPHPの実行を可能にすることができます。

PHP-FPMをyumでデフォルトのリポジトリからインストールしてみましょう。

※すでにインストールされているPHPのバージョンに合わせてください

#### Nginx + PHP-FPMでWordPressが動くように設定する

Nginx + PHP-FPM構成でWordPressが正常に動作するよう、設定を行ってみましょう。

以下の点に気をつけてください。

* Apacheを停止し、自動起動も無効にする

* NginxとPHP-FPMの自動起動を有効にする

* WordPressにWebアクセスして正常に動作することを確認する

### 参考

設定ファイルの書き方です。

* http://heartbeats.jp/hbblog/2012/04/nginx04.html

* http://www.slideshare.net/ttkzw/nginx-primer

* http://shim0mura.hatenadiary.jp/entry/20120110/1326198429

nginxのwordpressの設定テンプレートです。

* http://qiita.com/castaneai/items/0d1060823a9d96da3122

php-fpmのインストール、設定についてです。

* http://webkaru.net/linux/php-fpm-install/

phpがエラーログを出してくれないときはこちらを参考にしてみてください。

* http://altarf.net/computer/word-press/179

php-fpm,php FastCGIについて参考にしてください。

* https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/

設定ファイルなどの編集を行う際は、vimというエディタを用います。vimの操作方法については以下を参考にしてください。

* http://www15.ocn.ne.jp/~tusr/vim/vim_text0.html

Nginx + PHP-FPMの設定が上手くいかない場合は、以下のコマンドを実行してみてください。

```
tail /var/log/nginx/error.log
```

nginxのエラーログを見ることができます。エラーログからどこが問題なのかを見つけてみましょう。

### 課題２：データベースをMySQL5.6に変更して高速化しよう

---
現状のMySQLのバージョンは
```
mysql --version
```
で確認できますが、
```
yum install mysql
yum install mysql-server
```
で入るバージョンはMySQL5.5です。

以下の手順でデータベースをMySQL5.5からMySQL5.6に変更してみてください。

- 現在のMySQLにあるWordPressのデータベースを出力して保存する（ダンプ）
```
mysqldump -u root wordpress > dump.sql
```
- 現在のMySQLをアンインストールする

参考：http://www.vpswordpress-admindocs.com/wp/trouble/mysql-04

- 現在のMySQLのデータが入っているディレクトリを削除する(/var/lib/mysql)
```
rm -rf /var/lib/mysql
```
- MySQL5.6をインストールする
```
yum install mysql56
yum install mysql56-server
```
により、MySQL5.6をインストール出来ます。
```
Error: perl-DBD-MySQL56 conflicts with perl-DBD-MySQL55-4.023-5.23.amzn1.x86_64
```
のように5.5のファイルが残っている場合は上記のようなエラーが出るので、
```
yum remove perl-DBD-MySQL55-4.023-5.23.amzn1.x86_64
```
のようにして消しましょう。

MySQL5.6はデフォルトでメモリを大量に使うようになってしまっているので、  
以下の設定を追加しましょう。
```
table_definition_cache  = 400
```

- バージョンを確認する
```
service mysqld start
```
でmysqlを起動させ、
```
mysql --version
```
でバージョンを確認してみましょう。
```
mysql  Ver 14.14 Distrib 5.6.27, for Linux (x86_64) using  EditLine wrapper
```
のように出ていれば大丈夫です。

- MySQL5.6に出力したデータを流し込む
```
mysql -uroot
```
でMySQLに接続し、
```
mysql> create database wordpress;
mysql> GRANT ALL PRIVILEGES ON wordpress.* TO "wpuser"@"localhost" IDENTIFIED BY "himitsu";
mysql> FLUSH PRIVILEGES;
```
で新しく`wordpress`というデータベースを作成します。
そして、
```
mysql -uwpuser -p -Dwordpress < dump.sql
Enter password: (Enter)
```
でバックアップを復元します。

- wordpressにログイン出来るかどうかを確認する。

`http://{Public ip}`を入力してみて、wordpressの画面が表示されればokです。

### 高速化の結果を見てみよう

高速化を行う前と同じようにpingdomでトップページのLoad Timeを計測して、結果を比較してみましょう。

### 課題３：さらに問題を分析して高速化してみよう

---

GooglePageInsightを使って、遅くなっている原因を分析してみましょう。

https://developers.google.com/speed/pagespeed/insights/?hl=ja

![GooglePageInsight](http://capture.heartrails.com/200x150/border?https://developers.google.com/speed/pagespeed/insights/?hl=ja)

トップページのURLを入力して分析します。

分析結果からさらに高速化できそうな部分を見つけてNginxの設定を変更してみましょう。

※アプリケーションサイドの変更(ex.元ファイルの圧縮や縮小、CSSファイルを一つにまとめる)は案件で対応できないので、サーバサイドの変更を行ってください

以下のページも参考にしてみてください。

http://server-setting.info/centos/apache-nginx-6-gzip-use.html

https://qiita.com/master-of-sugar/items/5ac6a1597431468d2583