# Nginx + php-fpm + Zabbix 環境を構築しよう

※ 高難度のためダメそうなら飛ばして下さい

Nginx + php-fpmで構成されたWebサーバはWordPressだけでなく他のアプリケーションを動かすことも可能です。

ここではZabbixを動かしてみます。<br>
Zabbixはサーバ、ネットワークの状態を監視するためのアプリケーションであり、メモリの使用率やCPUの負荷状況、ネットワークの帯域情報などがWebインターフェースを通じて管理できます。

### 各ソフトの説明
Nginx ・・・ webサーバーのミドルウェア(web 上で何か表示させようとする時に必要なミドルウェア)<br>
php-fpm ・・・ アプリケーションサーバー(Nginx の機能を拡張させるようなミドルウェア)<br>
Zabbix ・・・ 監視ソフト<br>

流れや詳しい説明については下記のサイトが分かりやすいので参考にしてみると良いかもしれないです。
https://github.com/towninc/server-course/wiki/Web%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%A8%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC

### 課題: 上記の3つを使ってZabbixの監視環境を構築してみよう

---

#### <u>ヒント</u>

まずは必要なソフトをインストールするところから始めてみましょう。<br>
yum install でいけると思います。<br>
Zabbixはバージョン3.0 LTSを使用して下さい。<br>
(ZabbixはPHP5.6以上が奨励になっています。PHP5.6より前のバージョンを使用している場合はバージョンアップが必要です)

nginxとphp-fpmの設定は以下のサイトが参考になります。どのような仕組みなのかを理解しましょう。<br>
http://qiita.com/kotarella1110/items/634f6fafeb33ae0f51dc<br>

エラーが出る場合はエラーログを見るようにして下さい。(/var/log/nginx/error.logなど)<br>

#### <u>参考サイト</u>
下記のサイトなどを参考にしてみて下さい。<br>
http://qiita.com/kazumax55/items/44eed57a60c02893fd29　 (今回使うのは Apache ではなく Nginx なので注意)<br>
https://www.skyarch.net/blog/?p=10071 (これも Apache を使っているので注意)<br>
https://blog.youyo.info/blog/2013/01/29/zabbix-on-aws/ (これは Zabbix のバージョンが古いので注意)<br>
http://tkuchiki.hatenablog.com/entry/2013/05/07/210418 (わかりやすく全体的な流れがわかりますが細かいところが抜けてたりこのままやるとダメなので他のサイトも参考にして下さい。)


