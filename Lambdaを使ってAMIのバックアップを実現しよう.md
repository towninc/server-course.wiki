# 課題1
python を使って３世代AMIを作成する Lambda を作ってみましょう。

## 言葉の解説

世代 ・・・　バックアップをとる期間や数のこと(3世代とは3日分もしくは3回分)<br>
<br>
lambda ・・・ サーバーを立てたり管理しなくてもコードを実行できるコンピューティングサービスです。<br><br>
AMI ・・・ Amazon マシンイメージ (AMI) は、ソフトウェア構成 (オペレーティングシステム、アプリケーションサーバー、アプリケーションなど) を記録したテンプレート（ソフトの骨組みの設計図みたいなもの)<br><br>
python ・・・ プログラミング言語<br><br>
<br>
詳しくは下記のURLが参考になるかもしれないです。
* http://backup.hikaq.com/yogo/sedai.html
* http://docs.aws.amazon.com/ja_jp/lambda/latest/dg/welcome.html
* http://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-instances-and-amis.html

## 必要なもの
AWS の　アクセスキーとシークレットキー(環境構築に必要)　はチケットに記載されているかあるいはもう配置済みかもしれないので確認してみて下さい。

## 方針　
まずは今使っているサーバーに lambda を python で実行出来るような環境を作ってみましょう。<br>
必要なものは下記の参考サイトが参考になるかもしれないです。<br>
そのあとは python のスクリプトを作成して python2.7 で実行してみてください。<br>
仕様は以下の感じでお願いします。<br>
* バックアップ対象のインスタンスはCIトレーニング使っているもの３台
* AMI名は「name-testtotest.tk-20170815154900」というインスタンス名＋タイムスタンプ（秒まで）と感じでお願いします。
* ３世代=新しいものを３つ残す形にしてください
* AMIを取りたいもののインスタンスIDをソース内に書く形で大丈夫です。

## 参考URL

* http://qiita.com/Hiroyama-Yutaka/items/9fab02438dc22c0b85ea
* http://qiita.com/Yuki_BB3/items/bf713a5141ea59b741dc
* http://pythonskywalker.hatenablog.com/entry/2016/11/09/230814
* http://boto3.readthedocs.io/en/latest/reference/services/ec2.html

# 課題2

課題1 で作成した AMI のバックアップがちゃんと取れていてかつ利用可能状態か確認しよう

課題1 と同じ感じですのでちょっと考えてみて下さい。
仕様は以下の形でお願いします。
* バックアップの確認したいインスタンスの名前をソース無いに書いてチェックする形
* AMIのIDを降順で一番目にくるものがあるかどうか、また状態が available になっているかを確認する
* チェックの結果はひとまず標準出力で表示する形