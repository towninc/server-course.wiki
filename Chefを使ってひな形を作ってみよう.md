## Chefを使って Infrastructure as Code をやってみよう

個人で使う分にはあまり恩恵に預かれませんが、kousoku AWSのようなOSSを大量に作成する場合非常に有用です。<br />
AMI（Amazon Machine Image）で管理しようものならどこに何が入っているのかわからなくなりますし、他のOSSの参考にするためちょっと設定が見たい時に毎回サーバーを起動しないといけなくなります。<br />
また継続的にミドルウェアをアップデートする必要があるため、AMIを使った管理は大分無理があります。

### Chefを実行する環境を作成しよう

Chefの使い方は人によって色々あるため kousoku AWSでおこなってるやり方で環境を作成します。

```
gem install --no-ri --no-rdoc chef knife-solo
cd /usr/local
/usr/local/bin/knife solo init chef-repo
echo "ssl_verify_mode  :verify_peer" >> /usr/local/chef-repo/.chef/knife.rb
```











