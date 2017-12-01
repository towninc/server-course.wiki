
# Let's Encryptを使ってSSL証明書をWebサーバーに設定しよう

Webサーバーとブラウザ間の通信を暗号化するための技術がSSL/TLSという技術になります。

まともなサイトであればユーザーに個人情報を入力させたり機密情報を表示するようなURLは`http://`ではなく、
`https://`で始まるURLになっているはずです。

`https://`で始まるURLへアクセスしている時の通信は
SSLプロトコルを使用しており、通信内容が暗号化されます。

今回は以前作成したWebページにSSLで接続できるようにしてみましょう。

まずはSSL証明書が必要なので取得します。  
今回は無料でSSL証明書が作成可能なLet's Encrypt ( https://letsencrypt.jp/ ) を使用します。
Let's EncryptでのSSL証明書の作成方法は以下を参考にしてください。
https://letsencrypt.jp/usage/  

Certbotというソフトをインストールして適宜設定をしていく形になります。
また、SSL証明書の取得に必要なドメインは予め割り当てられているので、そちらを使用して下さい。


## ヒント

現在の環境をまとめると<br>
OS Amazon Linux<br>
サーバーソフト Apache<br>
ドメイン　予め割当らているドメインを使用。<br>
<br>
だと思いますので Certbot のインストールは<br> 
https://letsencrypt.jp/usage/install-certbot.html#OtherUNIX<br>
の　その他の UNIX 系 OS を参考にして下さい。<br>
<br>
インストール方法は<br>
https://letsencrypt.jp/usage/<br>
の　Webサーバ（Apache や nginx など）が動作している環境において、<br>
FQDN "example.jp" (サブドメイン名:無し) のみに対応する証明書を取得する場合:<br>
を参考にしてみて下さい。<br>
<br>
上記の記事はちょっと古いので、そのままやるとエラーが出ると思いますが、エラーメッセージをみてみるとわかるかとおもいます。<br>
わからない場合は担当の方に聞いてみて下さい。<br>
<br>
確認の仕方<br>
https://(ドメイン名) でアクセスでき、かつ保護された通信とかブラウザのURLの所に出れば成功です。<br>