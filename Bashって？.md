BashとはLinux系OSでは初期選択されているシェル（ユーザーインターフェースソフト）です。<br />
Windowsでいうところのエクスプローラーみたいなもんだと考えてください。

### Bashの利点

Bashの利点はBashスクリプトとしてサーバー作業を記述できるところです。<br />
例えばアプリケーションサーバーとDBサーバーを停止して、ファイルを差し替えて起動するなどは

```
#!/bin/sh

service tomcat7 stop
service mysql stop

cp -rf /path/to/dir/src /path/to/dir/desc

service mysql stop
service tomcat7 start
```

と書いて、実行してやることが可能です。<br />
何度もおこなうことについてはスクリプト化しておくと再利用することができ、他の人に作業を任せるときに担当者によって作業内容が変わりづらくなるというメリットがあります。

### Bashの仕様

Bashの仕様は以下など参考になるかと思います。

http://bi.biopapyrus.net/linux/bash.html

Bashでよくある問題の参考に

http://qiita.com/b4b4r07/items/9ea50f9ff94973c99ebe





