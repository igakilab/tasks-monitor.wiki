nasubichanのdocker上にMongoDBの動作するコンテナをつくることでサーバーを用意します。その手順を以下に示します。すでにあるMongoDBサーバーを利用する場合はこの手順を省略できます。

(1) [RLoginによるログイン方法](RLoginによるログイン方法)を参照しながら、nasubichanにログインします。

(2) /share/shared/dockerに移動します。

```
# cd /share/shared/docker
```

(3) 新しいディレクトリを作成します。ディレクトリ名は重複しないように作成します。

```
# mkdir centos-mongodb
```

(4) 以下の内容でDockerfileを作成します。

テキストエディタを起動するには次のコマンドを実行します。

```
# vi Dockerfile
```

viエディタについては[viエディタの操作方法](viエディタの操作方法)を参照してください。

```
FROM centos:centos6

MAINTAINER koike version:0.1

# locale settings
RUN echo ZONE="Asia/Tokyo" > /etc/sysconfig/clock \
  && echo UTF=False > /etc/sysconfig/clock \
  && cp -p /usr/share/zoneinfo/Asia/Tokyo /etc/localtime

# prepare install
RUN yum install -y rsyslog

# install mongodb
COPY ./mongodb-org-3.2.repo /etc/yum.repos.d/mongodb-org-3.2.repo
RUN yum install -y mongodb-org
RUN mkdir -p /var/lib/mongo && chown mongod:mongod /var/lib/mongo

# install ssh
RUN yum install -y openssh-server
COPY ./pamd-sshd /etc/pam.d/sshd
RUN echo "root" | passwd --stdin root

# copy init script
COPY ./init.sh /usr/local/bin/init.sh
RUN chmod u+x /usr/local/bin/init.sh

COPY ./mongod.conf /etc/mongod.conf
RUN chmod a+r /etc/mongod.conf

EXPOSE 22
EXPOSE 27017

CMD ["/usr/local/bin/init.sh"]
```

(5) 以下の4つのファイルをそれぞれ作成します。Dockerfileと同様、テキストエディタを起動しファイルを保存します。

init.sh

```bash
#!/bin/sh

first(){
  echo "The following procedure is invoked only once"
}

init(){
  echo "The following procedure is always invoked"
  service rsyslog start &
  echo "container start" >> /var/log/docker_container
  date >> /var/log/docker_container
 
  chown mongod:mongod /var/lib/mongo 
  /etc/rc.d/init.d/mongod start  

  service sshd start 
}

if [ ! -r /var/log/docker_container ] ; then
  first
fi

init

cat <<EOF >>~/.bashrc
function TERMINATE {
  echo "container terminate" >> /var/log/docker_container
  date >> /var/log/docker_container
}
trap 'TERMINATE; exit0' TERM
EOF

exec /bin/bash
```

mongod.conf

```
# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# Where and how to store data.
storage:
  dbPath: /var/lib/mongo
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# how the process runs
processManagement:
  fork: true  # fork and run in background
  pidFilePath: /var/run/mongodb/mongod.pid  # location of pidfile

# network interfaces
net:
  port: 27017
#  bindIp: 127.0.0.1  # Listen to local interface only, comment to listen on all interfaces.


#security:

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options

#auditLog:

#snmp:
```

mongodb-org-3.2.repo

```
[mongodb-org-3.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.2.asc
```

pamd-sshd

```
#%PAM-1.0
auth       required     pam_sepermit.so
auth       include      password-auth
account    required     pam_nologin.so
account    include      password-auth
password   include      password-auth
# pam_selinux.so close should be the first session rule
session    required     pam_selinux.so close
#session    required     pam_loginuid.so
# pam_selinux.so open should only be followed by sessions to be executed in the user context
session    required     pam_selinux.so open env_params
session    required     pam_namespace.so
session    optional     pam_keyinit.so force revoke
session    include      password-auth
```

(6) 以下コマンドを実行しdockerイメージをビルドします。

`<任意のイメージ名>`には`<作成者の名前>/centos-mongodb`を指定します。 例) `koike/centos-mongodb`

```
# docker build -t <任意のイメージ名>/centos-mongodb .
```

ビルドの成功が表示されれば完了です。

(7) 以下の指示に従いdocker-compose.ymlを作成します。

Dockerfileと同様にテキストエディタを開きます

```
# vi docker-compose.yml
```

以下の内容を入力します。

```yml
mongodb-test-server:
  ports:
    - "<任意のSSHポート>:22"
    - "<任意のDBポート>:27017"

  image: <dockerイメージ名>

  container_name: <任意のコンテナ名>
  hostname: mongodb-test
 
  volumes:
    - "<DBデータマウントポイント>:/var/lib/mongo"
 
  restart: always
  tty: true
  stdin_open: true
```

以下の箇所を変更します。割り当てるポートは他のdockerコンテナと重複しないようにします。

- 3行目: <任意のSSHポート>に割り当てたいポートを入力します。 例) 10022
- 4行目: <任意のDBポート>に割り当てたいポートを入力します。 例) 27117
- 6行目: <dockerイメージ名>に手順(6)で指定した任意のイメージ名を入力します。
- 8行目: <任意のコンテナ名>に他のdockerコンテナと重複しないコンテナ名を入力します。 例)mongodb-hoge
- 12行目: <DBデータマウントポイント>にデータの保存先ディレクトリを入力します。 例) /share/shared/mongodb/hoge/data

**ここで指定したコンテナ名(container_name)はのちのtasks-serverの準備で利用します(external_links)の値に設定します)**

(5) 以下コマンドを入力してdockerコンテナを起動します。

```
# docker-compose up
```

**すでに起動しているコンテナと名前やポート番号が重複している場合エラーが発生します。**

