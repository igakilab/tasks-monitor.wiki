nasubichanやRaspberryPiにSSH接続を使ってログインすることができます。

(1)下記リンクにアクセスして、RLoginをダウンロードします。
[http://nanno.dip.jp/softlib/](http://nanno.dip.jp/softlib/)

(2)zipファイルを解凍し、RLoginを起動します。

(3)RLoginが起動し、ServerSelectウインドウが表示されたら、そのウインドウの「新規」ボタンをクリックします。

(4)igakilabのgoogledriveに保存されているQNAP管理のドキュメントを見ながら、下記の図を参考に必要項目を入力します。
[QNAP管理(googledrive)](https://docs.google.com/document/d/1SLhQpF0OsZLHtq6qwB2DQSI-xUhbwaUVkWAqmqKNHyI/edit)

1. 「エントリー/コメント」欄にわかりやすい名前を書きます。
1. 「プロトコル」で「ssh」を選択します。
1. 「ServerAddress」に接続先のipアドレスを入力します。
1. 「SocketPort」に接続先のsshポート番号を入力します。(キーボードで入力できます)
1. 「UserName」と「Password」にそれぞれユーザー名とパスワードを入力します。
1. 「デフォルト文字セット」を「UTF-8」に変更します。
1. 「OK」をクリックしてプロファイルを作成します。

![](images/rlogin-profile.png)

(5)プロファイルを生成できたら、ServerSelectウインドウから作成したプロファイルを選択し、「OK」ボタンで接続します。

これで接続は完了です。