脆弱性にも様々な種類がありますが、ここではMySQL インジェクションについて紹介します。

### MySQL インジェクションとは
MySQLの仕組みを逆手に取り、意図しないSQL文が実行されてしまう脆弱性です。
> http://blog.a-way-out.net/blog/2013/12/19/sql-injection-prevention/

例えばさきほどのログインフォームですが、ユーザーが入力したユーザー名、パスワードは
```
$username = $_POST["username"];
$userpass =  $_POST["password"];
```
のようにして、変数に格納され、
```
SELECT * FROM user_info WHERE name = '$username' AND password = '$userpass';
```
により、ユーザーが入力したユーザー名とパスワードのペアがデータベースに存在するかどうかで
ログイン可否チェックをしています。

例えば、
```
$username : user1
$userpass : user1
```
とすれば、
生成されるSQL文は以下のようなものになります。
```
SELECT * FROM user_info WHERE name = 'user1' AND password = 'user1';
```
しかし、悪意あるユーザは以下のように入力します。
```
$username : user1
$userpass : ' OR 'A' = 'A
```
すると、生成されるSQL文は以下のようなものになります。
```
SELECT * FROM user_info WHERE name = 'user1' AND password = '' OR 'A' = 'A';
```

入力値「'」を含ませることで、パスワードに関するWHERE句の条件式(`password = ''`)を一旦終わらせます。次にORを含ませ、`「'A' = 'A'」`のように必ず成り立つ式を入れます。

これにより、`WHERE`句全体が常に`真`となり、正しいパスワードを入力せずにユーザー名「user1」としてログインすることが可能となってしまいます。

![](https://s3-ap-northeast-1.amazonaws.com/ci-training/public/login_sql_injection_ex.png)

もしも、自分のアカウントで勝手にログインされ、勝手に書き込みをされたり、何かを削除されてしまったら大変ですよね。

以上はMySQLインジェクションの一例に過ぎません。

このように起こりうる危険に対して、何かしらの対策を講じる必要があります。

次のページでこの脆弱性を対処してみましょう。

