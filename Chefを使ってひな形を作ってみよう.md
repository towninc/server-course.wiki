## Chefを使って Infrastructure as Code をやってみよう

Chef以外にもこの手のツールは、

itamae<br />
https://github.com/itamae-kitchen/itamae

Ansible<br />
http://www.ansible.com/home

などがありますが、現在一番メジャーなのがChefですのでこれを使ってみましょう。

### Chefを実行する環境を作成しよう

Chefの使い方は人によって色々あるため kousoku AWSでおこなってるやり方で環境を作成します。

```
gem install --no-ri --no-rdoc chef knife-solo
cd /usr/local
/usr/local/bin/knife solo init chef-repo
echo "ssl_verify_mode  :verify_peer" >> /usr/local/chef-repo/.chef/knife.rb
```










