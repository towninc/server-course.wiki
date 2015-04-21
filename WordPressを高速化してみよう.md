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

フロントエンドのトップページ(ブログ記事一覧の画面)のURLをフォームに入力して「Test Now」をクリックしてください。

しばらく待つと計測値が出るので「Load Time」をメモしておきましょう。

このLoad Timeを短くすることを目標に高速化していきます。

### 高速化その１：Nginx + PHP-FPM構成に変更する

まずはWebサーバーをApacheからNginxに変更してみましょう。

Nginxは静的なファイルの高速配信に優れたWebサーバーソフトウェアです。

まずは現状のWebサーバーであるApacheを停止しておきましょう。

```
service httpd stop
chkconfig httpd off
```

Nginxをインストールします。

```
yum install nginx
```

WordPress関連のファイルの所有者がapacheになってしまっているので、nginxに変更します。

```
chown -R nginx: /var/www/html/
```

次にnginxでPHPを実行できるようにします。

Apacheの場合、mod_phpというモジュールがPHPを実行してくれるのでPHPさえインストールしていれば動きますが、Nginxの場合はPHPだけ外部のプロセスで実行する必要があります。

そこで登場するのがPHP-FPMです。

PHP-FPMはPHPのFastCGIと呼ばれる実装の１つで、PHPを実行する機能を持ったプロセスが常駐します。

このプロセスに対してWebサーバーがPHPの処理だけを投げることでPHPの実行を可能にすることができます。

PHP-FPMをインストールしてみましょう。

```
yum install php54-fpm
```

PHP-FPMを起動し、自動起動を有効にしておきます。

```
service php-fpm start
chkconfig php-fpm on
```

PHP-FPMはデフォルトでApacheと連動する設定になっているので、Nginxで設定するための設定に書き換えましょう。

まず設定ファイルのバックアップを取ります。設定ファイルを書き間違えて元に戻せなくなると問題なので、設定ファイルをいじるときはバックアップを取るようにしましょう。

```
cp /etc/php-fpm.d/{www.conf,www.conf.original}
```

設定ファイルを編集します。

```
vim /etc/php-fpm.d/www.conf
```

以下の部分のapacheをnginxに書き換えます。

```
; Unix user/group of processes
; Note: The user is mandatory. If the group is not set, the default user's group
;       will be used.
; RPM: apache Choosed to be able to access some dir as httpd
user = apache
; RPM: Keep a group allowed to write in log dir.
group = apache
```

↓

```
; Unix user/group of processes
; Note: The user is mandatory. If the group is not set, the default user's group
;       will be used.
; RPM: apache Choosed to be able to access some dir as httpd
user = nginx
; RPM: Keep a group allowed to write in log dir.
group = nginx
```

PHP-FPMを再起動します。設定ファイルを編集した場合、基本的にはプロセスの再起動が必要になります。

```
service php-fpm restart
```

これでPHP-FPMの準備はできたので、nginxの設定を行います。

