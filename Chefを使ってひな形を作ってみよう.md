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
前述した通り、Chefを使って`元サーバー`の
ローカルから`空サーバー`にログインし、PrivateIPを取得します。
```
ssh -i ci-training.pem ec2-user@{空サーバーの**PublicIP**}
curl http://169.254.169.254/latest/meta-data/local-ipv4
```

で表示されるIPアドレスがPrivateIPです。
Chef実行サーバーに接続できるかSSHコマンドで確認してください。（ci-training.pemはSCPなどでサーバーに配置してください。）

```
ssh -i /path/to/dir/ci-training.pem ec2-user@{Chef実行サーバーのPrivateIP}
```

接続できたら以下のコマンドでChefを実行するための準備をおこないます。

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