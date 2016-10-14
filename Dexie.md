Dexie.js (オフィシャルホームページ: [dexie.org](http://dexie.org)) は、ブラウザで使用する標準的なクライアントサイドデータベースである[indexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)の使用を超簡単にするライブラリである。Dexieの詳細については、[README](https://github.com/dfahlander/Dexie.js/blob/master/README.md)または[ホームページ](http://dexie.org)を読まれたい。

`Dexie` はメインクラスであり、ライブラリでデフォルトでexportされるものである。このクラスのインスタンスはindexedDBデータベースとのコネクションを表す。

### 文法
```js
var db = new Dexie (databaseName, options?);
```

### パラメタ
<table>
<tr><td>dbName : String</td><td>データベース名</tdAPIr>
<tr><td>options: Object (optional)</td><td>オプション</td></tr>
</table>

### オプション

<table>
<tr><td>addons: Array&lt;DexieAddon&gt;</td><td>このdbインスタンスで有効にするアドロンを明示的に定義する</td></tr>
<tr><td>autoOpen: boolean</td><td>デフォルトはtrue。最初のクエリがあった際にデータベーすを自動的にオープンするか否か。</td></tr>
<tr><td>indexedDB: <a href="https://developer.mozilla.org/en-US/docs/Web/API/IDBFactory">IDBFactory</a></td><td>indexedDBの代替となる実装を指定する。これを指定する場合は、その実装で使用するIDBKeyRangeも指定する。</td></tr>
<tr><td>IDBKeyRange: <a href="https://developer.mozilla.org/en-US/docs/Web/API/IDBKeyRange">IDBKeyRange</a></td><td>指定したindexedDB実装で使用するIDBKeyRangeインターフェースの実装</td></tr>
</table>

'addons' オプションが指定されない場合は、[Dexie.addons](Dexie.addons)の値がデフォルトで使用される。

### 返り値

[Dexie](Dexie)

### 例

```js
// dbインスタンスを宣言する
var db = new Dexie("MyDatabase");

// データベーススキーマを定義する
db.version(1).stores({
    friends: "++id, name, age, isCloseFriend",
    notes: "++id, title, date, *items"
});

// データベーすを使用する
db.transaction('rw', db.friends, db.notes, function* () {

    // dbにデータを追加する:
    var friend1Id = yield db.friends.add({name: 'Camilla', age: 25, isCloseFriend: 1});
    var friend2Id = yield db.friends.add({name: 'Ban Ki-moon', age: 70, isCloseFriend: 0});

    var noteId = yield db.notes.add({
        title: 'Shop tomorrow',
        date: new Date(),
        items: ['milk', 'butter']
    });

    // dbを検索する
    var closeFriends = yield db.friends
        .where('isCloseFriend').equals(1)
        .toArray();

    console.log("Close friends:" + closeFriends.map(f => f.name));

    var toShop = yield db.notes
        .where('title').startsWithIgnoreCase ('shop')
        .toArray();

    console.log("Shopping list: " + toShop.map(note => note.items));

}).catch(function(err) {

    // エラーイベントまたは例外を補足し、ログ出力する:
    console.error(err.stack || err);

});
```
[jsfiddleで例を開く](https://jsfiddle.net/dfahlander/qmr9L6L8/)

### 例: 既存のデータベーすを"そのまま"オープンする

```js
new Dexie('MyDatabase').open().then(function (db) {
    console.log ("Found database: " + db.name);
    console.log ("Database version: " + db.verno);
    db.tables.forEach(function (table) {
        console.log ("Found table: " + table.name);
        console.log ("Table Schema: " +
            JSON.stringify(table.schema, null, 4));
    });
}).catch('NoSuchDatabaseError', function(e) {
    // 指定した名前のデータベースが存在しない
    console.error ("Database not found");
}).catch(function (e) {
    console.error ("Oh uh: " + e);
});
```
[jsfiddleで例を開く](https://jsfiddle.net/dfahlander/b8Levamm/)

### 例: カスタムお度音を持つDexieをインスタンス化する
```js

// アドオンを定義する
function myForEachAddon(db) {
    db.Collection.prototype.forEach = function (callback) {
        // forEach() メソッドを既存のeach()の単なるエイリアスとする
        return this.each(callback);
    });
}
// アドオンを登録する（オプション）
Dexie.addons.push(myForEachAddon);


// アドロンを使用する:
var db = new Dexie('dbname');
db.version(1).stores({friends: 'name'});
db.transaction('rw', db.friends, function () {
    db.friends.clear();
    db.friends.bulkAdd([{name: "Foo"},{name: "Bar"}]);
}).then(function() {
    db.friends
      .where('name')
      .anyOfIgnoreCase('foo','bar')
      .forEach(friend => {
          console.log(friend.name);
      });
}).catch(ex => {
    console.error(ex);
});

```

*options* でどのように適用するアドオンを知らせるか:
```js
// 普通にオープンする。登録されたアドオンが自動的に呼び出される:
var db1 = new Dexie('dbname');

// 登録されたアドオンを無視するよう明示的にDexieに知らせる:
var db2 = new Dexie('dbname', {addons: []});

// 指定したアドオンのみを使用するよう明示的にDexieに知らせる:
var db3 = new Dexie('dbname', {addons: [myForEachAddon]});

```

### メソッド

#### [version()](Dexie.version())
特定のバージョンのデータベーススキーマ（オブジェクトストアとインデックス０を指定する

#### [on()](Dexie.on())
イベントを購読する

#### [open()](Dexie.open())
データベースをオープンし、機能を開始させる

#### [table()](Dexie.table())
操作するオブジェクトストアを返す

#### [transaction()](Dexie.transaction())
データベーストランザクションを開始する

#### [close()](Dexie.close())
データベースをクローズする

#### [delete()](Dexie.delete())
データベースを削除する

#### [isOpen()](Dexie.isOpen())
データベースがオープンしている場合、trueを返す

#### [hasFailed()](Dexie.hasFailed())
データベースのオープンに失敗した場合、trueを返す

#### [backendDB()](Dexie.backendDB())
ネイティブのIDBDatabaseインスタンスを返す

#### [vip()](Dexie.vip())
on('ready')の購読者にopen()の完了前にdbを使えるようにする

### プロパティ

#### [name](Dexie.name)
データベース名

#### [&#91;table&#93;](Dexie.[table])
[version().stores()](Version.stores())で定義された各オブジェクトストアは、そのオブジェクトストアにより命名された[WriteableTable](WriteableTable)インスタンスになる

#### [tables](Dexie.tables)
すべてのTableインスタンスを含む配列

#### [verno](Dexie.verno)
カレントデータベースのバージョン

#### スタティックメソッド

#### [Dexie.async()](Dexie.async())
トランスパイラーを必要としない今日のモダンブラウザ(2015)で非同期関数を宣言する

#### [Dexie.spawn()](Dexie.spawn())
トランスパイラーを必要としない今日のモダンブラウザ(2015)で非同期関数をSpawnする

#### [Dexie.delete()](Dexie.delete())
データベーすを削除する

#### [Dexie.getDatabaseNames()](Dexie.getDatabaseNames())
カレントoriginの全データベース名をリストする

#### [Dexie.exists()](Dexie.exists())
指定した名前のデータベースが存在するか否かを検知する

#### [Dexie.getByKeyPath()](Dexie.getByKeyPath())
指定したキーパスでオブジェクトのプロパティを取り出す

#### [Dexie.setByKeyPath()](Dexie.setByKeyPath())
指定したキーパスと値でオブジェクトのプロパティを変更する

#### [Dexie.delByKeyPath()](Dexie.delByKeyPath())
指定したキーパスでオブジェクトのプロパティを削除する

#### [Dexie.shallowClone()](Dexie.shallowClone())
オブジェクトのシャロークローンを作成する

#### [Dexie.deepClone()](Dexie.deepClone())
オブジェクトのディープクローンを作成する

#### [Dexie.ignoreTransaction()](Dexie.ignoreTransaction())
カレントトランザクションを無視した新しいスコープを作成する。

#### [Dexie.override()](Dexie.override())
既存のメソッドをオーバーライドし、独自のメソッドを呼び出せるようにする

#### [Dexie.defineClass()](Dexie.defineClass())
関数を作成して、指定した構造でそのprototypeを追加する

#### [Dexie.derive()](Dexie.derive())
OOP継承のためprototypeチェーンを修正する

#### [Dexie.extend()](Dexie.extend())
指定した追加プロパティを指定のオブジェクトにセットする

#### [Dexie.Events()](Dexie.Events())
購読したり発火したりする、一連のイベントを作成する

### スタティックプロパティ

#### [addons](Dexie.addons)
拡張コンストラクタの配列

#### [debug](Dexie.debug)
デバッグモードの読み取りとセット

#### [semVer](Dexie.semVer)
package.jsonで指定されたセマンティックバージョン文字列を持つ

#### [version](Dexie.version)
相当の10進数値によるDexieのバージョン番号を持つ
