### 課題1：実際に脆弱性のあるフォームに入力してみよう
---
脆弱性のあるフォームに入力してみて挙動を確認してみましょう。

#### 脆弱性のフォームの作り方 <br />
- sshでログインします。<br />

- apacheを起動させます。<br />

- 
```
/var/www/html/
```
にphpファイルを新規で作成し、以下のコードを書き、セーブします。
```
<html>
<body>
    <form action="" method="post" accept-charset="utf-8">
        <input type="text" name="text" value="">
        <p><input type="submit" value="submit"></p>
    </form>
    value: <?php echo $_POST['text']; ?>
</body>
</html>
```
- `http://{パブリックIP}/（自分が作成したphpファイル）`にアクセスし、以下のような画面が出れば、フォームを作る所までは完成です。<br />

![](https://s3-ap-northeast-1.amazonaws.com/ci-training/public/xss_loginform.png)

- `<script>alert(1)</script>`のような値を入れてみて、javascriptとして挙動してしまうことを確認してみましょう。(Firefoxでやってみて下さい。)

### 課題2：先ほどのページで紹介したXSSが起こらないように、コードを追加してみよう

---
ソースをいじって、どんな入力もそのまま表示されるように変更して下さい。
