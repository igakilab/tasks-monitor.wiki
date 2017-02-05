nasubichanのdocker上にMongoDBの動作するコンテナをつくることでサーバーを用意します。その手順を以下に示します。すでにあるMongoDBサーバーを利用する場合はこの手順を省略できます。

(1) [RLoginによるログイン方法](RLoginによるログイン方法)を参照しながら、nasubichanにログインします。

(2) /share/shared/dockerに移動します。

```
# cd /share/shared/docker
```

(3) igakilabのdocker-buildfilesリポジトリをクローンします。すでにある場合はクローンする必要はありません。

```
# git clone https://github.com/igakilab/docker-buildflies.git
```

docker-buildfilesリポジトリ: [https://github.com/igakilab/docker-buildfiles](https://github.com/igakilab/docker-buildfiles)

(4) リポジトリの中に移動し、「mongo」または、「centos-mongodb」のどちらかのディレクトリに移動します。

```
# cd docker-buildfiles
# cd centos-mongodb
```

(5) README.mdを参照しながらdockerコンテナを起動します。README.mdはgithubのリポジトリページからも見ることができます。
**また、docker-compose.ymlの設定を適宜変更します。すでに起動しているコンテナと名前やポート番号が重複している場合エラーが発生します。**

**ここで指定したコンテナ名(container_name)はのちのtasks-serverの準備で利用します(external_links)の値に設定します)**