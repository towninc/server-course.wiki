## Ansibleを使って Infrastructure as Code をやってみよう

※ 高難度のためダメそうなら飛ばして下さい

### はじめに

サーバー構成を記述できるなんて凄く便利じゃないか！  
とOSSをインストールしたことのある人は思うかもしれないが物事には大概暗黒面があります。

Chefなどは記述が非常に冗長でBashで書くより非常に手間がかかります。  
使うべきポイントは正確に見極めないと時間がかかってしょうがないのである。

この手のツールは、

chef  
https://www.chef.io/chef/

itamae<br />
https://github.com/itamae-kitchen/itamae

Ansible<br />
http://www.ansible.com/home

などがあり、Chefが一番メジャーだったのですが、chef-soloのサポートがおわってしまったのでAnsibleを使います。

### 目的
多少ややこしいので、結論からいうと`ミドルウェアとかアプリケーションとかインストール済みの今まで使ってきたサーバー（ここでは元サーバーと呼ぶ）`でAnsibleを実行して、`新しい空のサーバー（ここでは空サーバーと呼ぶ）`に元サーバーと同じ環境(nginxで)を構築することです。

### Ansibleを実行する環境を作成しよう

#### `元サーバー`にAnsibleで必要なものを入れる
まずは、`元サーバー`で以下のコマンドを実行して下さい。
※Ansibleはpython2.7系を推奨しているので2.7系以降のpythonが入っていない場合はインストールしてください。
```
yum install python27-pip
pip install --upgrade pip
```

インストールできたらrootからログアウトして再度rootでログインしてください。
ログイン後、以下のコマンドを実行してください。
```
pip install ansible
```


#### `空サーバー`を作成する
Ansibleはリモートのサーバーに対してサーバーの設定をおこなうツールです。<br />
もし空サーバーがなかったら社員さんに作成してもらってください。

#### PrivateIPの取得
前述した通り、Ansibleを使って`元サーバー`からAnsibleを実行して`空サーバー`に色々と入れるのですが、このサーバー間での通信をする必要があります。その際今まで使っていた`publicIP`ではなく、`PrivateIP`でないと通信できないので、`空サーバー`のPrivateIPを取得する必要があります。
まずは`ローカル`から`空サーバー`にログインします。
```
ssh -i ci-training.pem ec2-user@{空サーバーのPublicIP}
```
ログイン後以下のコマンドを打って、表示されるIPアドレスがPrivateIPです。
```
curl http://169.254.169.254/latest/meta-data/local-ipv4
```

#### `元サーバー`と`空サーバー`が通信出来るかどうかを確かめる

`空サーバー`に接続できるかSSHコマンドで確認してください。その際`ローカル`からリモートにSSHした際に用いていた鍵ファイルをオプションとして用いる必要があります。<br />

`ci-training.pemを元サーバに置く`
```
scp -i ci-training.pem ci-training.pem username@{元サーバーのpublicIP}:/path/to/dir/

例: scp -i ci-training.pem ci-training.pem ec2-user@192.168.0.1:/tmp/
```
一つ目の`ci-training.pem`はscpを使うための鍵ファイル、二つ目の`ci-training.pem`は`元サーバー`に置く鍵ファイルです。（同じ`.pem`ファイルを使っているので分かりづらいですね。）<br />
`元サーバーからSSHで空サーバーに通信する` <br />
ややこしいのですが、通信できるかを確認したいので、`元サーバー`から以下のようにしてSSHしてみて下さい。
```
ssh -i /path/to/dir/ci-training.pem ec2-user@{空サーバーのPrivateIP}

例: ssh -i /tmp/ci-training.pem ec2-user@192.168.0.1
```
ログイン出来れば、サーバー間の通信は成功です。
ここでは、単に通信できるかを確認したかったので、確認が出来れば`空サーバー`からログアウトして`元サーバー`に戻りましょう。

#### `元サーバー`でAnsible実行の準備
Ansibleを実行するための準備をおこないます。
まず、接続先の定義をします。次のコマンドで、接続先の定義を記載するディレクトリ及びファイルを作成します。
```
mkdir /etc/ansible
cd /etc/ansible
touch hosts
```
ファイル作成完了後、ファイルの中には次の編集をして下さい。

```
 [webservers]
  wordpress
```

次に、鍵ファイルを/root/.ssh/下に移動しましょう。
移動したら/root/.ssh/configを作成して以下のように編集してください。
```
Host wordpress
HostName {空サーバのPrivateIP}
Port 22
User ec2-user
IdentityFile = ~/.ssh/ci-training.pem
```

wordpressという名前のPlaybookを作成します。
PlaybookとはAnsibleが読み込む設定ファイルで、今から作成するのは実行する時に使うPlaybookになります。

```
mkdir /root/ansible-book
cd /root/ansible-book
touch wordpress.yml
```
作成できたら以下のように編集してください。各文章のインデントをずらすとエラーが出ます。
```
- name: Install wordpress
  hosts: all
  sudo: yes
  remote_user: ec2-user
  roles:
    - wordpress
```
これを実行したときに上記のrolesに設定したロールの構成ファイルのPlaybookが読み込まれます。

メインのPlaybookが作成できたら次に構成ファイルのPlaybookを作成します。
以下のコマンドを実行してください。
```
mkdir roles
cd roles
ansible-galaxy init wordpress
```
作成できたらwordpress/tasks/main.ymlを以下のように編集します。
```
---
# tasks file for nginx
- name: Install nginx
  yum: name=nginx state=present
```
これでPlaybookの作成は終了です。

#### 実行方法
以下のコマンドで「ansible-book/roles/wordpress/tasks/main.yml」の中に記述した内容が`空サーバー`で実行されます。
```
cd /root/wordpress
ansible-playbook wordpress.yml
```

最後に以下のような表示がされれば、`空サーバー`にnginxがインストールされました。
```
PLAY [Install wordpress] *******************************************************************************************************************************************

TASK [Gathering Facts] *********************************************************************************************************************************************
ok: [wordpress]

TASK [wordpress : Install nginx] ***********************************************************************************************************************************
changed: [wordpress]

PLAY RECAP *********************************************************************************************************************************************************
wordpress                  : ok=1    changed=1    unreachable=0    failed=0   

```

### 課題：高速化したWordPressをAnsibleで構築してみよう

---

[[WordPressを高速化してみよう]]

こちらで作成したWordPress環境をAnsibleで書いて、作成してみよう。<br />
以下をご注意ください。

* 冪等性のある記述にする（複数回実行して内容が変わったりすると管理できなくなる）

なお、Ansibleで構築した後に以下をご確認ください。

* pingdomで高速化されているか
* 記事投稿できるか

参考サイト

* http://docs.ansible.com/ansible/latest/modules_by_category.html
* https://www.infiniteloop.co.jp/blog/2013/08/ansible/
* http://qiita.com/KisaragiZin/items/e241f189c83580f92e9c
* http://dev.classmethod.jp/server-side/ansible/introduction_about_role/
* http://qiita.com/saisai/items/2c20e0607bac593e61a5
