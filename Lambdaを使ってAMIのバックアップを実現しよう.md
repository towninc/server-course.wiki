AWSにはLambdaというサービスがあります。

Lambdaは、クラウド上でアプリケーションを実行するためのプラットフォームです。
今までは、クラウド上でアプリケーションを実行したい場合にはEC2などのサーバインスタンスを立てなければならなかったため、管理の手間がかかりました。

しかし、Lambdaを利用することで、サーバインスタンスをわざわざ立てずにアプリケーションを実行することができます。<br>
またLambdaでは、「メールが来たらアプリケーションを実行する」といったトリガーの設定を容易に出来るなどの利点があります。

今回はこのLambdaを使用し、EC2インスタンスのバックアップ(AMI)を作成するコードを書いてみましょう。

<u>参考</u><br>
Lambda解説: http://docs.aws.amazon.com/ja_jp/lambda/latest/dg/welcome.html <br>
AMI解説: http://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-instances-and-amis.html <br>


### 課題1: 3世代AMIを作成するLambdaを作ってみよう

---

#### <u>言葉の解説</u>

「世代」とはバックアップを取る期間や数のことを示します。
ここでは3世代なので、3日分もしくは3回分のバックアップを作成します。つまり、バックアップ数が4つ以上になった場合に、古いバックアップを削除するという処理が必要になります。

世代管理については以下が参考になります<br>
http://backup.hikaq.com/yogo/sedai.html

#### <u>Lambdaを作成する</u>

AWSコンソールから、Lambda関数を作成してみましょう。<br>
AWSコンソールのLambdaの画面を開くと、Lambda関数の一覧が表示されます。右上にある「関数の作成」をクリックし、以下の手順で新しいLambda関数を作成して下さい。

1. 「設計図の選択」画面になるので、ここでは右上にある「1から作成」をクリック
2. 「トリガーの設定」画面になるので、何も設定せず「次へ」をクリック
3. 「関数の設定」画面になる
	1. 名前は「CIT-LambdaBackup1-<自分の名前>」のようにして下さい(ex. CIT-LambdaBackup1-Sato)。説明は記入しません。
	2. ランタイムの項目で言語を設定します。「Python2.7」を設定して下さい。
	3. Lambda関数ハンドラおよびロールの項目で、ロールを設定します。ここでは「既存のロールを選択」にし、下のプルダウンから「lambda_ci_training」というロールを選択して下さい。
	4. 詳細設定では、タイムアウトの値を20秒に設定して下さい
	5. 「次へ」をクリック
4. 最後に「関数の作成」をクリック


#### <u>コード作成</u>

作成したLambda関数を使って、3世代AMIを作成するコードを記述して下さい。<br>
なお、仕様は以下のようにして下さい。

* AMI名は「name-testtotest.tk-20170815154900」というインスタンス名+タイムスタンプ(秒まで)の形式
* 3世代を管理する


コードを作成するの当たっては以下が参考になるかと思います。

* http://qiita.com/Hiroyama-Yutaka/items/9fab02438dc22c0b85ea
* http://qiita.com/Yuki_BB3/items/bf713a5141ea59b741dc
* http://pythonskywalker.hatenablog.com/entry/2016/11/09/230814
* http://boto3.readthedocs.io/en/latest/reference/services/ec2.html

<br>
<br>


### 課題2: AMIが取れているか確認するLambdaを作ってみよう

---

課題1でAMIのバックアップを作成するLambdaを作成したら、次にそのAMIが正常に作成できているのか確認するLambdaを作成しましょう。<br>

仕様は以下のようにして下さい。

* Lambda関数の名前は「CIT-LambdaBackup2-<自分の名前>」の形式
* バックアップの確認したいインスタンスの名前を指定し、そこから関連するAMIを取得する
* AMIのステータスも確認できるようにする
* チェックの結果は標準出力で表示する(printなど)

