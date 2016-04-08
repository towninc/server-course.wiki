### 課題1：実際に脆弱性のあるフォームに入力してみよう
---
脆弱性のあるフォームに入力してみて挙動を確認してみましょう。

#### 脆弱性のフォームの作り方 <br />
- sshでログインします。<br />

- apache, mysqlを起動させます。<br />

- WebサーバーのDocumentRootを「/var/www/html/」などにします。

```
/var/www/html/
```

にphpファイルを新規で作成し、以下のコードを書き、セーブします。

```
<!doctype html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>MySQL injection form</title>
  </head>
  <body>
  <form id="loginForm" name="loginForm" action="<?php print($_SERVER['PHP_SELF']) ?>" method="POST">
  <legend>ログインフォーム</legend>
  <label for="username">ユーザ名</label><input type="text" id="username" name="username" value="">
  <br>
  <label for="password">パスワード</label><input type="text" id="password" name="password" value="">
  <br>
  <label></label><input type="submit" id="login" name="login" value="ログイン">
  </form>
  </body>
</html>


<?php
  session_start();

  $EMPTY = 0;

  $link = mysql_connect('localhost', 'root', '');
if (!$link) {
    die('接続失敗です。'.mysql_error());
}

$db_selected = mysql_select_db('form', $link);
if (!$db_selected){
    die('データベース選択失敗です。'.mysql_error());
}

  // ログインボタンが押された場合      
  if (isset($_POST["login"])) {
  $username = $_POST["username"];
  $userpass =  $_POST["password"];
  $result = mysql_query("SELECT count(*) as cnt FROM user_info WHERE name = '$username' AND password = '$userpass'", $link);
  $row = mysql_fetch_assoc($result);
  $count = $row['cnt'];
  if ($count != $EMPTY) {
    echo "ログイン成功";
    }
    else {
    echo "ログイン失敗";
    }
  }
?>
```
- `http://{パブリックIP}/（自分が作成したphpファイル）`にアクセスし、以下のような画面が出れば、フォームを作る所までは完成です。<br />

![](https://s3-ap-northeast-1.amazonaws.com/ci-training/public/login_form.png)

- `' OR 'A' = 'A`のような値を入れてみて、ログインできてしまうことを確認してみましょう。

### 課題2：先ほどのページで紹介したMySQL インジェクションが起こらないように、コードを追加してみよう

---
ソースをいじって、`' OR 'A' = 'A`のような入力でログインできないように変更して下さい。

エスケープではなく、プレースホルダを用いてください。

http://www.websec-room.com/2013/03/03/365

http://blog.verygoodtown.com/2014/04/php-mysql-pdo-placeholder