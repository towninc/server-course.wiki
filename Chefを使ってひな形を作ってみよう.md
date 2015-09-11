## Chefを使って Infrastructure as Code をやってみよう

### はじめに

サーバー構成を記述できるなんて凄く便利じゃないか！
とOSSをインストールしたことのある人は思うかもしれないが物事には大概暗黒面があります。

Chefは記述が非常に冗長でBashで書くより非常に手間がかかります、使うべきポイントは正確に見極めないと時間がかかってしょうがないのである。

Chef以外にもこの手のツールは、

itamae<br />
https://github.com/itamae-kitchen/itamae

Ansible<br />
http://www.ansible.com/home

などがありますが、現在一番メジャーなのがChefです。

### 目的
多少ややこしいので、結論からいうと`ミドルウェアとかアプリケーションとかインストール済みの今まで使ってきたサーバー（ここでは元サーバーと呼ぶ）`でChefを実行して、`新しい空のサーバー（ここでは空サーバーと呼ぶ）`に元サーバーと同じ環境を構築することです。

### Chefを実行する環境を作成しよう

#### `元サーバー`にChefで必要なものを入れる
Chefの使い方は人によって色々ありますが kousoku AWSで使っているやり方で環境を作成します。
まずは、`元サーバー`で以下のコマンドを実行して下さい。
```
yum install ruby21 ruby21-devel make gcc autoconf automake openssl-devel
alternatives --set ruby /usr/bin/ruby2.1

gem install --no-ri --no-rdoc chef knife-solo
cd /usr/local
/usr/local/bin/knife solo init chef-repo
echo "ssl_verify_mode  :verify_peer" >> /usr/local/chef-repo/.chef/knife.rb
```

#### `空サーバー`を作成する
Chefはリモートのサーバーに対してサーバーの設定をおこなうツールです。<br />
もし空サーバーがなかったら社員さんに作成してもらってください。

#### PrivateIPの取得
前述した通り、Chefを使って`元サーバー`からChefを実行して`空サーバー`に色々と入れるのですが、このサーバー間での通信をする必要があります。その際今まで使っていた`publicIP`ではなく、`PrivateIP`でないと通信できないので、`空サーバー`のPrivateIPを取得する必要があります。
`ローカル`から`空サーバー`にログインし、PrivateIPを取得します。
```
ssh -i ci-training.pem ec2-user@{空サーバーのPublicIP}
```
ログイン後以下のコマンドを打って、表示されるIPアドレスがPrivateIPです。
```
curl http://169.254.169.254/latest/meta-data/local-ipv4
```

#### `元サーバー`と`空サーバー`が通信出来るかどうかを確かめる

`空サーバー`に接続できるかSSHコマンドで確認してください。その際`ローカル`からリモートにSSHした際に用いていた鍵ファイルをオプションとして用いる必要があります。<br />

`ci-training.pemをサーバに置く`
```
scp -i （scpするために必要な）ci-training.pem （サーバーに置くファイルとしての）ci-training.pem username@{`元サーバー`のpublicIP}:
```
`SSHで通信する`
```
ssh -i /path/to/dir/ci-training.pem ec2-user@{`空サーバー`のPrivateIP}
```
ログイン出来れば、サーバー間の通信は成功です。
ここでは、単に通信できるかの確認なので、
#### `元サーバー`でChef実行の準備
以下のコマンドでChefを実行するための準備をおこないます。

```
knife solo prepare -i /path/to/dir/ci-training.pem ec2-user@{Chef実行サーバーのPrivateIP}
```

wordpressという名前のクックブックを作成します。

```
cd chef-repo
knife cookbook create wordpress -o site-cookbooks
cat <<EOH > nodes/wordpress.json
{
  "run_list":[
    "recipe[wordpress]"
  ]
}
EOH
```

これで準備は完了です。
以下のコマンドで「site-cookbooks/wordpress/recipe/default.rb」の中に記述した内容がChef実行サーバーで実行されます。

```
cd /usr/local/chef-repo
knife solo cook ec2-user@{Chef実行サーバーのPrivateIP} nodes/wordpress.json -i /path/to/dir/ci-training.pem
```

### 課題：高速化したWordPressをChefで構築してみよう

---

[[WordPressを高速化してみよう]]

こちらで作成したWordPress環境をChefで書いて、作成してみよう。<br />
以下をご注意ください。

* 設定ファイルはテンプレートにする（レシピ内に設定を書くと見づらくて死ぬ）
* 冪等性のある記述にする（複数回実行して内容が変わったりすると管理できなくなる）

なお、Chefで構築した後に以下をご確認ください。

* pingdomで高速化されているか
* 記事投稿できるか

参考サイト

* http://docs.chef.io/
* http://codezine.jp/article/detail/7767
* http://sourceforge.jp/magazine/14/03/05/090000