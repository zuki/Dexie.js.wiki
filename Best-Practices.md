### 1. Promiseを理解する

Dexieに深く分け入る前には少なくともA+ promiseの基本的な慣行学ぶ必要があります。

以下はちょっとしたテストである。以下のコードを読み、それが何をしているか理解できるか自問されたい。

```js
function doSomething() {
    // 重要: ここでなぜ 'return' を使っているのか、実際何を返しているのか理解せよ。
    return db.friends.where('name').startsWith('A').first().then(function (aFriend) {
        return aFriend.id; // 重要: ここでの 'return' は何を意味しているか理解せよ。
    }).then (function (aFriendsId) {
        // 重要: ここで別つPromiseを返すことは何を意味するか理解せよ。
        return fetch ('https://blablabla/friends/' + aFriendsId);
    });
}

// 重要: どのようにdoSomething()関数をcallし、consumeするかを理解せよ。
```

「理解せよ」のいずれかで理解できないものがあったか？もしあった場合はPromiseについて少し勉強したほうが良いだろう。どのライブラリを使用するにしてもそれは有益な知識になるだろう。そのためのリンクを以下に示す。

* http://www.html5rocks.com/en/tutorials/es6/promises/
* https://pouchdb.com/2015/05/18/we-have-a-problem-with-promises.html

### 2. Promiseをcatchする際は賢く!

簡略版:

```
最上位のコード（イベントハンドラなど）がPromiseをcatchすべき場所である。その他の場所では、以下の場合を除いて、Promiseはcatchするのではなく呼び出し元に返すべきである。
   ...（単なるログ出力ではなく）本当にエラーを処理する場合
   ...ログ出力したいだけであるがその後にエラーをre-throwする場合
```

詳細版:

以下をあらゆる場所で行うのは悪い習慣である:
```js
function somePromiseReturningFunc() {
    return db.friends.add({
        name: 'foo',
        age: 40
    }).catch (function (err) {
        console.log(err);
    });
}
```
これだけのほうがはるかに良い:
```js
function somePromiseReturningFunc() {
    return db.friends.add({
        name: 'foo',
        age: 40
    });
    // catchしない。catchしたら呼び出し元はエラーが発生したことを知ることができない。
    // Promiseを返しているんだから、catchは呼ば出し元に任そう。
}
```
Promiseをcatchしたら、その結果のPromiseは成功したとみなされる。それは関数中でtry..catchをするようなものであるが、それは呼び出し元、あるいは呼び出し元の呼び出し元で行われるべきである。処理の流れはエラーが発生した後も継続するだろう。

トランザクションスコープの中では、Promiseをcatchしないことがさらに重要である。catchしたらトランザクションがコミットしてしまうからである。Promiseをcatchすることはエラーをgracefullyに処理する方法を持っていることを意味するべきである。その方法をもっていないのなら、catchしてはならない。

```js
function myDataOperations() {
    return db.transaction('rw', db.friends, db.pets, function(){
        return db.friends.add({name: 'foo'}).then(function(id){
            return db.pets.add({name: 'bar', daddy: id});
        }).then (function() {
            return db.pets.where('name').startsWith('b').toArray();
        }).then (function (pets) {
            ....
        }); // catchしない。トランザクションはエラーが発生してもアボートするべきではない、そうでしょ？

    }); // catchしない。catchは呼び出し元に任せなさい。Promiseを返しているんだから、そうでしょ?!
}
```

ただし、イベントハンドラなどのルートレベルのスコープでは常にcatchせよ。何故か?そこではPromiseを返さないのだから、そこがPromiseをcatchする最後の場所だからである。そこにはPromiseを期待する呼び出し元はなく、エラーを補足してユーザに通知する責任を持つ唯一の場所である。どこでもPromiseをcatchしていない場合、エラーは最終的にはグローバルの[Dexie.Promise.on.error](Promise.on.error)ハンドラに渡され、（[Dexie.Promise.on.error](Promise.on.error)をオーバーライド指定ない限り）警告としてコンソールに出力される。

```js
somePromiseReturningFunc().catch(function (err) {
    $('#appErrorLabel').text(err);
    console.error(err.stack || err);
});
```

時には、エラーが発生する可能性があり、それを回避する方法を持っているので、実際にエラーを明示的に処理したい場合もある。
```js
function getHillary() {
    return db.friends.where('[firstName+lastName]').equals(['Hillary', 'Clinton']).toArray()
          .catch('DataError', function (err) {
              // IE/Edgeは複合キーをサポートしていないので失敗する可能性がある。
              // fallbackメソッドを使用する:
              return db.friends.where('firstName').equals('Hillary')
                       .and(function (friend) { return friend.lastName == 'Clinton'; });
          });
    });
});
```
上の例では、エラーを処理している。エラーが発生する可能性があることがわかっており、その解決策を持っているかである。

デバックのためログ出力したい場合はどうするか。その場合はエラーをrethrowすることｗ思い出せば良い。

```js
function myFunc() {
    return Dexie.Promise.resolve().then(function(){
        return db.friends.add({name: 'foo'});
    }).catch(function (err) {
        console.error("Failed to add foo!: " + err);
        throw err; // 処理をアボートするためにエラーをRe-throw!
    }).then(function(id){
        return db.pets.add({name: 'bar', daddy: id});
    }).catch(function (err) {
        console.error("Failed to add bar!: " + err);
        throw err; // エラーをRe-throw!
    }).then (function() {
        ...
    });
});
```

catchされなかったすべてのDexie.Promiseはデフォルトでは（console.warn()を使って）コンソールにログ出力される。このふるまいは[Dexie.Promise.on('error')](Promise.on.error)を購読することで上書きすることができる。

```js
Dexie.Promise.on('error', function(err) {
    // コンソールにログ出力するか、GUIのどこかにエラーインジケータを表示する...
    console.error('Uncaught Promise: ' + (err.stack || err));
    $('#appErrorLabel').text(err.message || err);
    return false; // デフォルトハンドラを呼び出さない。
});
```
ハンドラがfalseを返している場合、このイベントの購読はデフォルトハンドラ（コンソールへのログ出力）を上書きする。このイベントが発火された場合は、一連の処理の最上位（たとえば、Promiseを返さないイベントハンドラ）でPromiseをcatchできなかったことを意味していることに注意されたい。

### 3. トランザクションの中では他の非同期APIを使用しない!

IndexedDBはtick内で使用されなくなるや否やトランザクションをコミットする。これはトランザクションスコープ内では他の非同期APIを呼んではいけない（少なくともそれの終了を待っていいけない）ことを意味する。もしそれをして、他の非同期APIを待った後にトランザクションの使用を継続しようとしたらすぐにTransactionInactiveErrorが投げられることになる。これはIndexedDBのふるまいなので、これについてはどうすることもできない。

### 4. トランザクション内では Dexie.Promise だけを使い、他のPromiseは決して使用しない!

[Dexie.Promise](Promise) はES6でA+準拠である。これはDexieと共に任意の好きなPromiseを使用できることを意味する。しかし、トランザクション内においてはDexie.Promise以外の他のPromise実装を使用してはならない。さもないとトランザクションの有効性が消えてしまう。

たとえば、`Promise.all()` や `Promise.resolve()` を使いたい場合は、必ず `Dexie.Promise` の該当するメソッドを使用すること:

```js
var Promise = Dexie.Promise; // トランザクションを行う場所にこの行を置く

db.transaction('rw', db.friends, db.pets, function () {
    return Promise.resolve().then(function () {
        return Promise.all([
            db.friends.add({name: 'foo'}),
            db.friends.add({name: 'bar'})
        ]);
    }).then (friendIds) {
        return Promise.all(friendIds.map(function (id) {
            // 追加した友達の各々に猫を与える:
            return db.pets.add({kind: 'Cat', friendId: id});
        });
    });
});
```

### 5. 2つ以上の操作を行う場合は常に transaction() スコープを使用する

一連の処理でデータベースに関して2つ以上の操作を行う場合は常にトラン者クションを使用する。これにより、変更を一つのアトミック操作にカプセル化できるだけでなく、コードを最適化することにもなる。内部的には、非トランザクション操作もトランザクションを使用するが、それは単一の操作にのみ使用される。したがって、コードを一つのトランザクションで囲めば、トータルでよりコストのかけずに操作を行うことになる。

トランザクションの使用は以下の利点がある。

* 堅牢性: どんなエラーが発生してもトランザクションはロークバックする。
* 簡潔なコード: すべての操作はトランザクション上で整列されシーケンシャルに実行できる。
* 例外やエラーがいつ発生しても、1行ですべてをcatchできる。
* 返されるPromiseを処理することなくデータベース操作を鎮火できる。トランザクションブロックはどんなエラーを明示的にcatchする。
* より高速な実行
* ブラウザはいつでも閉じることができることを思い出されたい。操作の途中のどこかでユーザがブラウザを閉じると何がおきるか考えてみよ。不正な状態になるだろうか。もしそうなら、トランザクションを使用しなさい。トランザクションは操作の途中にブラウザが閉じられたらすべての操作をアボートさせるからだ。

以下はどのようにトランザクションブロックに入るかを示したものである。

```js
db.transaction("rw", db.friends, db.pets, function() {
    db.friends.add({name: "Måns", isCloseFriend: 1}); // 未処理のPromise = ok!
    db.friends.add({name: "Nils", isCloseFriend: 1}); // 未処理のPromise = ok!
    db.friends.add({name: "Jon", isCloseFriend: 1});  // 未処理のPromise = ok!
    db.pets.add({name: "Josephina", kind: "dog"});    // 未処理のPromise = ok!
    // 上のPromiseのどれかが失敗した場合、トランザクションはアボートし、そのProjectは
    // rejectされる。

    // トランザクション内にいるので、テーブルを検索することができ、
    // 上のwrite操作の結果を得ることもできる。
    var promise = db.friends.where("isCloseFriend").equals(1).toArray();

    // トランザクションを最後のPromiseの結果でresolveする
    return promise;

}).then(function (closeFriends) {

    // トランザクション完了
    console.log("My close friends: " + JSON.stringify(closeFriends));

}).catch(function (error) {

    // エラーをログ出力または表示
    console.error(error);
    // トランザクションを使用する場合は、各db操作のPromiseではなくトランザクションの
    // Promiseをcatchするだけで十分なことに注意せよ。
});
```

注:
* 'friends' と 'pets' は[Version.stores()](Version.stores())メソッドを使って登録されたobjectStoreである。
* データベースのread操作しかしない場合は、`"rw"` は `"r"` に置き換える。
* ブロック中のネストしたコールバック内で発生したエラーもcatch()メソッドで補足される。


### 6. トランザクションをアボートさせるべき時はエラーをRethrowする

もう一度言おう。

ログ出力するためにデータベース操作を明示的にcatchした場合は、エラーをrethrowするか、リジェクトしたPromiseを返さない限り、トランザクションはアボートしない。

```js
db.transaction("rw", db.friends, function () {
    return Dexie.Promise.all([
        db.friends.add ({name: "Måns", isCloseFriend: 1})
          .catch(function (error) {
              console.error("Couldnt add Måns to the database");
              // ここでrethrowしないと、エラーは「処理済み」とみなされ
              // トランザクションはアボートしない
              throw error;
          }),
        db.friends.add ({name: "Nils", isCloseFriend: 1})
   ]);
}).then(function () {
    // トランザクションはコミット
}).catch(function (error) {
    // トランザクションは失敗
});
```
エラーをrethrowしない場合は、データベース操作をcatchした段階でエラーは処理済みとみなされるので、"Nils"は問題なく追加され、トランザクションはコミットされる。

エラーをrethrowする方法の代案は、`throw error;` を `return Promise.reject(error)` に置き換えることである。

### 7. (任意:) クラスを定義する

objectStoreの定義(`db.version(1).stores({...})`)は、必要なインデックスを指定しているだけであり、すべてのプロパティを指定しているのではない。良い習慣としては、永続的なクラスのためのより詳細なクラス定義を持つことである。これは、コード作成を容易にするIDEの自動補完の役立つ。また、オブジェクト上でどんなプロパティがどこで実際に使われているかを示す参照を持つことはとても良いことである。

これを行うには2つのメソッドが利用できる。好きな方を利用されたい。

1. [mapToClass()](Table.mapToClass()) - 既存のクラスをobjectStoreにマップする
2. [defineClass()](Table.defineClass()) - Dexieにクラス定義を任せる

どちらのメソッドを使用しても、データベースはマップされたクラスのインスタンスを返すことになる。したがって、以下の表現

```js
(obj instanceof Class)
```
はtrueを返す。また、

```js
Class.prototype.method = function(){}
```
で定義した任意のメソッドを使用することができる。

##### メソッド 1: [mapToClass()](Table.mapToClass()) (map existing class)を使用

```js
var db = new Dexie("MyAppDB");

db.version(1).stores({
    folders: "++id,&path",
    files: "++id,filename,extension,folderId"
});

// Folderクラス
function Folder(path, description) {
    this.path = path;
    this.description = description;
}
Folder.prototype.save = function () {
    return db.folders.put(this);
}

/// Fileクラス
function File(filename, extention, parentFolderId) {
    this.filename = filename;
    this.extention = extention;
    this.folderId = parentFolderId;
}

File.prototype.save = function () {
    return db.files.put(this);
}

db.folders.mapToClass(Folder);
db.files.mapToClass(File);

```

##### メソッド 2: [defineClass()](Table.defineClass())を使用

```js
var db = new Dexie("MyAppDB");

db.version(1).stores({
    folders: "++id,&path",
    files: "++id,filename,extension,folderId"
});

var Folder = db.folders.defineClass({
    id: Number,
    path: String,
    description: String
});

Folder.prototype.save = function () {
    return db.folders.put(this);
}

var File = db.files.defineClass({
    id: Number,
    filename: String,
    extension: String,
    folderId: Number,
    tags: [String]
});

File.prototype.save = function () {
    return db.files.put(this);
}

```

### [チュートリアルに戻る](https://github.com/zuki/Dexie.js/wiki/ja/Tutorial)
