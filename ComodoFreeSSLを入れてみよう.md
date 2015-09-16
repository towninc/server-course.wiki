Webサーバーとブラウザ間の通信を暗号化するための技術がSSL/TLSという技術になります。

まともなサイトであればユーザーに個人情報を入力させたり機密情報を表示するようなURLはhttp://ではなく、
https://で始まるURLになっているはずです。

https://で始まるURLへアクセスしている時の通信は
SSLプロトコルを使用しており、通信内容が暗号化されます。

今回は手始めに構築したWordPress環境にSSLで接続できるようにしてみましょう。
設定方法は[Comodoのオフィシャルサイト](http://comodo.jp/support/crt/dtl_50)に載っていますが、
まずは証明書の発行が必要です。

英語のサイトになりますが、下記のページからトライアル版の証明書を入手して設定してみましょう。

https://www.comodo.com/e-commerce/ssl-certificates/free-ssl-certificate.php

※使用するドメインはチケットに書いてあります。