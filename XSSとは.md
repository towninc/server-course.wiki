* Cross Site Scriptingの略です。
* 本来は`CSS`と略されるべきであるが、`Cascading Style Sheets`の`CSS`と同じになり紛らわしいので、`XSS`と略されることがほとんどです。(https://app.codegrid.net/entry/security-xss)
* 他人のWebサイトへ悪意のあるスクリプトを埋め込むことです。(http://viral-community.com/blog/xss-1835/)

例えば、以下のように入力した値がそのまま下に表示されるようなフォームを考えます。

![](https://s3-ap-northeast-1.amazonaws.com/ci-training/public/loginform.png)

testと入力して、testと表示されていることが分かります。

ここで、
```
<script>alert('XSS');</script>
```
を入れてみるとどうなるでしょうか？

以下のようになります。

![](https://s3-ap-northeast-1.amazonaws.com/ci-training/public/xss_zeijyaku.png)

本来`<script>alert('XSS');</script>`と表示されるべきですが、`<script>`がjavascriptのタグであると認識されてしまうがために、このような挙動をしてしまいます。

ここではalertの中身を表示しているだけですが、これを用いてクッキー情報を抜き出して、不正ログインすることが出来たり、Webページの改ざんが出来てしまいます。




