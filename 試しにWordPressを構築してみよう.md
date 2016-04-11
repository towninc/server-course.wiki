### まず、WordPressって？

以下の公式サイトにもある通り、無料で使えるオープンソースのブログソフトウェアです。PHPで書かれていることもあり、プラグインによる拡張が用意なこともあり、オープン系のWeb業界ではかなり人気の高いソフトです。

ブログというと日記やニュース記事といった印象が強いかもしれませんが、企業のコーポレートサイトやサービスのランディングページなど、いわゆる「Webコンテンツ」を作成、管理するツールとしても広く使われています。

■ WordPress公式サイト <br/>
https://ja.wordpress.org/

国内の多くのレンタルサーバーにはWordPressがそのまま使えるオプションが入っていますし、
実際にCI事業部でもWordPressで作成したサイトの保守・運用を複数行っています。

弊社の[hacknote.jp](http://hacknote.jp/)というサイトもAWS環境でWordPressをカスタマイズして運用しています。

### 実際にWordPressをインストールしてみましょう

#### １．ApacheとPHPをインストールしましょう

まずはWordPressは PHPでうごくのでまずはPHPをインストールしましょう。

パッケージのインストールには[yum](https://access.redhat.com/documentation/ja-JP/Red_Hat_Enterprise_Linux/6/html/Deployment_Guide/ch-yum.html)を使ってください。

```
yum install (インストールしたいパッケージ)
```
でインストールできます。

Apache httpd 2.4、PHP 5.4 をインストールして下さい。

```
※ yum install httpd とやると httpd 2.2 がインストールされてしまいます。
※ yum install php とやると php5.3 がインストールされてしまいます。
※ phpのインストールはコアの php54 以外にも php54-mysql, php54-mbstring, php54-xml などが必要です。
※ httpd-2.2とコンフリクトする場合は yum remove httpd* を実行して古いApacheを削除しましょう
```

#### ２．httpdの動作確認

まずApacheを起動します

```
service httpd start
```

ブラウザを開いて http://{サーバーのPublicIP}/ にアクセスしてみましょう。

```
Amazon Linux AMI Test Page
```

というページが出ていれば大丈夫です。

#### ３．MySQLのインストール

次にデータベースサーバーをインストールしましょう。

WordPressはMySQLに標準で対応しているので今回はMySQLを使います。
```
yum install mysql-server
```
で
MySQLをインストールし、　
```
service mysqld start
```
で起動させてください。
```
mysql -uroot
```
と実行し
```
mysql> 
```
とMySQLに接続できれば成功です。

#### ４. MySQLの設定

WordPress用のデータベースを作りましょう。 

mysqlコマンドにてrootユーザーで接続してください。

MySQLのコンソールが開くと入力待ちの行に「mysql> 」と表示されます。
ちょっと呪文めいてますがとりあえず下記の3コマンドを打ち込んでみてください

```
CREATE DATABASE wordpress charset utf8;
GRANT ALL PRIVILEGES ON wordpress.* TO "wpuser"@"localhost" IDENTIFIED BY "himitsu";
FLUSH PRIVILEGES;
```

軽く解説すると

* (1行目) wordpressという名前のデータベースを作成します。
* (2行目) データベース「wordpress」にフルアクセスできる「wpuser」というアカウントを作成してパスワードを「himitsu」とします
* (3行目) 2行目のコマンド内容をMySQLに反映させます。

最後までコマンドが成功したらMySQLコンソールを終了してください。

#### ５. WordPressのインストール

WordPressをインストールします。

まずは下記のコマンドでWordPressのパッケージをダウンロード、展開します。

```
cd /usr/local/src
wget https://wordpress.org/latest.tar.gz
tar -zxvf latest.tar.gz
mv wordpress/* /var/www/html/
chown -R apache: /var/www/html/
```

もう一度ブラウザを開いて http://{サーバーのPublicIP}/ にアクセスしてみましょう。今度はWordPressのインストール開始画面が表示されます。

「さあ、始めましょう」ボタンをクリックしたら、データベース名、ユーザー名、パスワードを手順４. で設定した内容を元に入力します。（それ以外の内容はいじらなくて大丈夫です。）

WordPressのインストーラはかなり優秀なのでデータベース接続に成功すれば後は画面の指示に従うだけでWordPressのインストールできるはずです。

#### ６．Apache、MySQLの自動起動設定

次回出社時のためにサーバー起動時に自動的にWordPressが立ち上がるようにサービスの自動起動の設定をします。

```
chkconfig mysqld on
chkconfig httpd on
```

