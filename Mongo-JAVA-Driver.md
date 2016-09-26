## dbへの接続
MongoClient client = new MongoClient(<ホストのアドレス>, <ホストのポート>);

```
//dbへ接続
MongoClient client = new MongoClient("localhost", 27017);

//接続を終了
client.close();
```

## コレクションの取得
client.getDatabase(<データベース名>).getCollection(<コレクション名>);

```
//dbへ接続
MongoClient client = new MongoClient("localhost", 27017);

//コレクションの取得
MongoCollection<Document> coll = client.getDatabase("mydb").getCollection("mycol");

//接続を終了
client.close();
```

## データの挿入
{name:"kitaba", age:30}のデータを挿入する場合

```
//dbへ接続
MongoClient client = new MongoClient("localhost", 27017);

//コレクションの取得
MongoCollection<Document> coll = client.getDatabase("mydb").getCollection("mycol");

//データを作成
Document doc = new Document();
doc.append("name", "kitaba");
doc.append("age", 30);
//データを挿入
coll.insertOne(doc);

//接続を終了
client.close();
```

## データの表示
コレクションの中のデータを取得して、画面に表示する

```
//dbへ接続
MongoClient client = new MongoClient("localhost", 27017);

//コレクションの取得
MongoCollection<Document> coll = client.getDatabase("mydb").getCollection("mycol");

//データを取得
FindIterable<Document> result = coll.find();
//データを表示する
for(Document doc : result){
  System.out.println(doc.toJson());
}

//接続を終了
client.close();
```

## データを更新
nameがkitabaのデータで、ageを35にする
- Filters 条件を表すクラス
- Updates 更新操作を表すクラス

```
//dbへ接続
MongoClient client = new MongoClient("localhost", 27017);

//コレクションの取得
MongoCollection<Document> coll = client.getDatabase("mydb").getCollection("mycol");

//データを更新
coll.updateOne(Filters.eq("name", "kitaba"), Updates.set("age", 35));

//接続を終了
client.close();
```


## データを削除
nameがkitabaのデータを削除する
```
//dbへ接続
MongoClient client = new MongoClient("localhost", 27017);

//コレクションの取得
MongoCollection<Document> coll = client.getDatabase("mydb").getCollection("mycol");

//データを更新
coll.deleteOne(Filters.eq("name", "kitaba"));

//接続を終了
client.close();
```

