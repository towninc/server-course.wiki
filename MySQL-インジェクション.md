### MySQL インジェクションとは
MySQLの仕組みを逆手に取り、意図しないSQL文が実行されてしまう脆弱性です。
> http://blog.a-way-out.net/blog/2013/12/19/sql-injection-prevention/

例えば、さきほどのログインフォームですが、ユーザーが入力したユーザー名、パスワードは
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
$username : (任意の文字)
$userpass : ' or 'A' = 'A
```
すると、生成されるSQL文は以下のようなものになります。
```
SELECT * FROM user_info WHERE name = '(任意の文字)' AND password = '' or 'A' = 'A';
```


