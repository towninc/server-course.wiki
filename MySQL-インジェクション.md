### MySQL インジェクションとは
MySQLの仕組みを逆手に取り、意図しないSQL文が実行されてしまう脆弱性です。
> http://blog.a-way-out.net/blog/2013/12/19/sql-injection-prevention/

例えば、さきほどのログインフォームですが、ユーザーが入力したユーザー名、パスワードは
```
$userid = $_POST["userid"];
$userpass =  $_POST["password"];
```
のようにして、変数に格納され、
```
SELECT * FROM user_info WHERE name = '$userid' AND password = '$userpass';
```
により、ユーザーが入力したユーザー名とパスワードのペアがデータベースに存在するかどうかで
ログイン可否チェックをしています。

