# 3. MongoDBを試す

## 3.1 RDBとの用語の違いを確認
![RDBとの用語の違い](https://github.com/iruma-tea/Mongo/wiki/assets/chap03/rdb_vs_mongodb.png)

## 3.2 MongoDBを試してみる

### 3.2.1 データベースの作成
- mongoシェルの実行
  - mongosh
- 【mongo】test データベースの作成
  - use test
- 【mongo】データベースの一覧確認
  - show dbs
```
test> show dbs
admin   40.00 KiB
config  60.00 KiB
local   40.00 KiB
```

### 3.2.2 コレクションの作成
データベースを作った後は、コレクションを作成してみましょう。
**コレクションを作成するには「db.createCollection」コマンドを実行します。**
- 【mongo】employeeコレクションの作成
  - db.createCollection("employee")
```
test> db.createCollection("employee")
{ ok: 1 }
```
- 【mongo】データベースの一覧を確認
  - show dbs
```
test> show dbs
admin   40.00 KiB
config  92.00 KiB
local   40.00 KiB
test     8.00 KiB
```


### 3.2.3 ドキュメントの登録 
以下のようなドキュメントを登録する
- 名前： 田村
- 年齢: 30
これをJSON形式にすると
```JSON
{name: "田村", age: 30}
```

ドキュメントを1件だけ登録する場合は、insertOneを使う
- 【mongo】ドキュメントの登録(1件のみ)
  - db.employee.insertOne({name: "田村", age: 30});
```
test> db.employee.insertOne({name: "田村", age: 30});
{
  acknowledged: true,
  insertedId: ObjectId('6709ba441bd26310ddfe6911')
}
test>
```

#### ドキュメントの参照
```
test> db.employee.find()
[ { _id: ObjectId('6709ba441bd26310ddfe6911'), name: '田村', age: 30 } ]
```

#### for文を使ってinsertを10回実行
```
test> var loop = 10

test> for(var i=0; i < loop; i++) {
... db.employee.insertOne({name: "yamada" + i})
... }
{
  acknowledged: true,
  insertedId: ObjectId('6709bbab1bd26310ddfe691b')
}
```
```
test> db.employee.find()
[
  { _id: ObjectId('6709ba441bd26310ddfe6911'), name: '田村', age: 30 },
  { _id: ObjectId('6709bbab1bd26310ddfe6912'), name: 'yamada0' },
  { _id: ObjectId('6709bbab1bd26310ddfe6913'), name: 'yamada1' },
  { _id: ObjectId('6709bbab1bd26310ddfe6914'), name: 'yamada2' },
  { _id: ObjectId('6709bbab1bd26310ddfe6915'), name: 'yamada3' },
  { _id: ObjectId('6709bbab1bd26310ddfe6916'), name: 'yamada4' },
  { _id: ObjectId('6709bbab1bd26310ddfe6917'), name: 'yamada5' },
  { _id: ObjectId('6709bbab1bd26310ddfe6918'), name: 'yamada6' },
  { _id: ObjectId('6709bbab1bd26310ddfe6919'), name: 'yamada7' },
  { _id: ObjectId('6709bbab1bd26310ddfe691a'), name: 'yamada8' },
  { _id: ObjectId('6709bbab1bd26310ddfe691b'), name: 'yamada9' }
]
test>
```