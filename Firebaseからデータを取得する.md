## データベースの作成
画面左側に並ぶメニューから DEVELOP -> Database を選び, RealTime Database の スタートガイド　(もしくは 使ってみる) からテストモードでデータベース作成画面へ
予めJSON形式で設計したものをインポートすることが可能。

```JSON
{
    "room1": {
        "temperature": 0,
        "humidity": 0
    },
    "room2": {
        "temperature": 0,
        "humidity": 0
    }
}
```


## シークレットキー
Project Overview 右の歯車　-> プロジェクトの設定 -> サービスアカウント -> 新しい秘密鍵の生成
秘密キーの名前をserviceAccount.jsonに変更
秘密キーは公開しないようにするため.gitignoreでアップさせないようにする
```
$ vim .gitignore
```
以下を追記
```
serviceAccount.json
```

## Node
NodeのセットアップとSDKの準備
```
$ npm install firebase-admin
```

## データベースから取得する
```
$ touch app.js
$ vim app.js
```

以下の行を追加
シークレットキー生成時に管理画面上からソースが出力される使用になっているのでコピペ
```JavaScript
var admin = require("firebase-admin");
var serviceAccount = require("./serviceAccount.json");

admin.initializeApp({
  credential: admin.credential.cert(serviceAccount),
  databaseURL: "https://fir-app-8995d.firebaseio.com"
});
```

更にDBからデータを取得する処理を書いていく
```JavaScript
var db = admin.database();
var ref = db.ref("room1");

ref.on("value", function(snapshot) {
    /* ここに取得したデータを用いた何らかの処理 */
    console.log(snapshot.val());
}, 
function(errorObject) {
    console.log("The read failed: " + errorObject.code);
} );
```

```
$ node app.js
```

[Node.jsからFirebase RealTime DBを触る - Qiita](https://qiita.com/YutoKoguchi/items/5de7f19768bea1885c99)


## Databaseまでのパスを環境変数で管理する


```
$ npm install -g firebase-tools
```

プロジェクト内で以下のコマンドを実行してfunctionsを使用できるようにする
```
$ firebase init functions
```

```
$ firebase functions:config:set database.url="https://fir-app-8995d.firebaseio.com"
```

```
$ firebase deploy --only functions
$ firebase functions:config:get
```
以下の形式で返ってくる
```JSON
{
  "database": {
    "url": "https://fir-app-8995d.firebaseio.com"
  }
}
```

削除したい場合
```
firebase functions:config:unset database.url
```


JS側で取得
```JavaScript
const functions = require('firebase-functions');
const databaseUrl = encodeURIComponent(functions.config().database.url);
```



もしもエラーが出る場合は以下のコマンドで直接パッケージを落としてくる
```
Error: Cannot find module 'firebase-functions'
```

```
$ npm install firebase-functions
```