### クラス
* [Dexie](Dexie)
* [DexieError](DexieError)
* [Collection](Collection)
* [IndexSpec](IndexSpec)
* [ModifyError](Dexie.ModifyError)
* [Promise](Promise)
* [Table](Table)
* [TableSchema](TableSchema)
* [Transaction](Transaction)
* [Version](Version)
* [WhereClause](WhereClause)
* [WriteableCollection](WriteableCollection) extends [Collection](Collection)
* [WriteableTable](WriteableTable) extends [Table](Table)

### [チートシート](#quick-reference)
[クイック・リファレンス](#quick-reference)へジャンプ

### 全メソッド
[ページ一覧](_pages)

### オペレータとフィルタ
* [WhereClause](WhereClause)
* [WriteableCollection](WriteableCollection)

### アドオン、アダプタ、派生ワーク
[派生ワーク](DerivedWork)

### Typescript
[TypescriptでのDexieの使用](Typescript)

### ナレッジベース
[Q & A](Questions-and-Answers)

# クイック・リファレンス

#### データベースの定義
```js
var db = new Dexie("MyDatabase");
db.version(1).stores({
    friends: "++id, name, age, *tags",
    gameSessions: "id, score"
});

```
#### スキーマの文法

<table>
<tr><td>++</td><td>Auto-incremented primary key</td></tr>
<tr><td>&amp;</td><td>Unique</td></tr>
<tr><td>*</td><td>Multi-entry index</td></tr>
<tr><td>[A+B]</td><td>Compound index</td></tr>
</table>

[文法解説の完全版](Version.stores())

#### アップグレード

```js
db.version(1).stores({
    friends: "++id,name,age,*tags",
    gameSessions: "id,score"
});

db.version(2).stores({
    friends: "++id, [firstName+lastName], yearOfBirth, *tags", // Change indexes
    gameSessions: null // Delete table

}).upgrade(function () {
    // Will only be executed if a version below 2 was installed.
    return db.friends.modify(function (friend) {
        friend.firstName = friend.name.split(' ')[0];
        friend.lastName = friend.name.split(' ')[1];
        friend.birthDate = new Date(new Date().getFullYear() - friend.age, 0);
        delete friend.name;
        delete friend.age;
    });
});
```
[データベースのバージョンニングに関してさらに読む](Design#database-versioning)

#### クラスへのバインディング
```js
class Friend {
    // プロトタイプメソッド
    save() {
        return db.friends.put(this); // 自身のプロパティのみ保存.
    }

    // プロトタイププロパティ
    get age() {
        return moment(Date.now()).diff (this.birthDate, 'years');
    }
}

db.friends.mapToClass(Friend);

```
参照: [Table.mapToClass()](Table.mapToClass())

#### アイテムの追加

```js
db.friends.add({name: "Josephine", age: 21});
```

参照: [WriteableTable.add()](WriteableTable.add())

```js
db.people.bulkAdd([{name: "Foo"},{name: "Bar"}]);
```

参照: [WriteableTable.bulkAdd()](WriteableTable.bulkAdd())


#### アイテムの更新

```js
db.friends.put({id: 4, name: "Foo", age: 33});
```

参照: [WriteableTable.put()](WriteableTable.put())

```js
db.friends.bulkPut([
    {id: 4, name: "Foo2", age: 34},
    {id: 5, name: "Bar2", age: 44}
]);
```

参照: [WriteableTable.bulkPut()](WriteableTable.bulkPut())

```js
db.friends.update(4, {name: "Bar"});
```

参照: [WriteableTable.update()](WriteableTable.update())

```js
db.customers
    .where("age")
    .inAnyRange([ [0, 18], [65, Infinity] ])
    .modify({discount: 0.5});
```

参照: [WriteableCollection.modify()](WriteableCollection.modify())


#### アイテムの削除

```js
db.friends.delete(4);
```

参照: [WriteableTable.delete()](WriteableTable.delete())

```js
db.friends.bulkDelete([1,2,4]);
```

参照: [WriteableTable.bulkDelete()](WriteableTable.bulkDelete())

```js
db.logEntries
    .where('timestamp').below(Date.now() - 100000)
    .delete();
```

参照: [WriteableCollection.delete()](WriteableCollection.delete())

#### アイテムのクエリ
```js
db.friends
    .where("age").between(20, 25)
    .offset(150)
    .limit(25)
    .toArray()
    .then(function (friends) {
        //
    });
```

```js
db.friends
    .where("name").equalsIgnoreCase("josephine")
    .each(function(friend) {
        console.log("Found Josephine: " + JSON.stringify(friend));
    })
    .then(...);
```

```js
db.friends
    .where("name")
    .startsWithAnyOfIgnoreCase(["a", "b", "c"])
    .toArray()
    .then (function (friends) {
        ...
    });
```

参照: [Table.where()](Table.where()), [WhereClause](WhereClause), [Collection](Collection)

```js
db.friends
    .where('age')
    .inAnyRange([[0,18], [65, Infinity]])
    .modify({discount: 0.5});
```

参照: [Table.where()](Table.where()), [WhereClause](WhereClause), [WriteableCollection.modify()](WriteableCollection.modify())

```js
db.friends
    .filter(friend => /a/i.test(friend.name))
    .toArray()
    .then(function (friendsContainingLetterA) {
        ...
    });
```
参照: [Table.filter()](Table.filter())

```js
db.friends
    .where('[firstName+lastName]')
    .equals(["Hillary", "Clinton"])
    .first()
    .then(function (president) {
        ...
    });
```
[複合インデックスに関してさらに読む](Compound Index)

```js
db.friends
    .where('age').above(25)
    .or('shoeSize').below(8)
    .or('interests').anyOf('sports', 'pets', 'cars')
    .modify(friend => friend.tags.push("marketing-target"));
```

参照: [Collection.or()](Collection.or())

#### TOP-Xアイテムの抽出

```js
db.gameSessions
    .orderBy("score")
    .reverse()
    .limit(5)
    .toArray()
    .then(function(sessions) {
        console.log (
            "My 5 top sessions: " +
            sessions.map(function (s) { return s.date }));
    });
```
参照: [Table.orderBy()](Table.orderBy()), [Collection.reverse()](Collection.reverse()), [Collection.limit()](Collection.limit())

#### 結合
```js
var db = new Dexie('music');
db.version(1).stores({
    genres: '++id,name',
    albums: '++id,name,year,*tracks',
    bands: '++id,name,*albumIds,genreId'
});

var all = Dexie.Promise.all;

function getBandsStartingWithA () {

    // クエリ
    return db.bands
        .where ('name')
        .startsWith ('A')
        .toArray()

    .then (bands => {

        // Set genre and albums as direct properties on each result
        return all (bands.map (band =>
          all([
            db.genres.get (band.genreId),
            db.albums.where('id')
              .anyOf (band.albumIds)
              .toArray ()
          ]).then (result => {
            [band.genre, band.albums] = result;
            return band;
          });
        ));
    });
}
```

#### PromiseのYield処理

[spawn()](Dexie.spawn())
```js
Dexie.spawn(function*() {

    var id = yield db.friends.add({name: 'Simon', age: 3});
    console.log("Simon got id: " + id);

    var oldFriends = yield db.friends.where('age').above(75).toArray();
    console.log("Old friends: " + oldFriends.map(f => f.name));

    // 9歳以上のすべての友達に犬をあげる:
    var addedPetIds = yield db.transaction('rw', db.friends, function* () {
        // 犬をもらえるすべての友達の主キーを得る:
        var primaryKeys = yield db.friends.where('age').above(8).primaryKeys();
        return yield Dexie.Promise.all(
            // 新たに犬を追加して、その外部キーに上げる友達をセット
            primaryKeys.map(friendId => db.pets.add({kind: 'dog', ownerId: friendId})
        );
    });

}).catch (function (err) {
    console.error (err.stack);
});
```

[async()](Dexie.async())
```js
var birthday = Dexie.async(function* (friendId) {
    yield db.friends
        .where('id')
        .equals(friendId)
        .modify(friend => {
            friend.age++;
        });
});

birthDay(2).catch(err => console.error(err.stack));

```

#### トランザクションの実行

```js
function goodFriends() {
    return db.friends
        .where('tags')
        .equals('close-friend');
}

function addComment(friendId, comment) {
    return db.friends
        .where('id')
        .equals(friendId)
        .modify(friend => {
            friend.comments.push(comment);
        });
}

function spreadYourLove() {
    // 変更のアトミック化:
    return db.transaction('rw', db.friends, function* () {
        var goodFriendKeys = yield goodFriends().primaryKeys();
        yield Dexie.Promise.all(
            goodFriendKeys.map(id => addComment(id, "I like you!"))
        );
    });
}

```

*上のコードスニペットは「トランザクションなし」のコード(関数 goodFriends() と addComment()) を再利用して、トランザクション内(spreadYourLove())で実行できることを示している。*

参照: [Dexie.transaction()](Dexie.transaction())

#### 親トランザクション

```js
// すでにトランザクションを使用している他の関数を呼ぶ1つの大きなアトミックな変更にする
db.transaction('rw', db.friends, db.diary, function*() {
    yield spreadYourLove();
    yield db.diary.log({date: Date.now(), text: "Today I successfully spread my love"});
}).catch (err => {
    console.error ("I failed to spread my love :( " + err.stack);
});

```
*上のコードスニペットは実際にトランザクションを認識しているコードも再利用でき、そのような複数の関数をまとめて1つのアンブレラトランザクションにカプセル化することもできることを示している*

参照: [Dexie.transaction()](Dexie.transaction())

#### 非同期APIを使う
Dexie.js は非同期APIである。同期APIではエラーは通常例外を使って処理される。これは非常に便利である。なぜなら、いたるところでエラーをチェックすることなく、より高いレベルで例外をキャッチすれば良いからである。非同期APIでは通常、成功およびエラーイベントを使って、操作が終了した際に通知する。indexedDBは例外とエラーイベントの組み合わせを使って呼び出し元(caller)に通知するので、エラー処理を正しくコーディングすることは非常に面倒である。各々すべてのリクエストに対してtry..catchとrequest.onerrorの両者を行う必要があるからである。Dexie.jsはECMAScript6準拠の[Promises](http://www.html5rocks.com/en/tutorials/es6/promises/) を使うことでこの問題を解決し、エラー処理をtry..catchエラー処理を行う同期APIと同じくらい簡単なものにしている。

#### Promisesを使う
(Dexie.jsのような)PromiseベースのAPIはイベントベースのAPIというより同期APIのように見えるだろう。ただし、結果を返すのではなく[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)を返す。ECMAScript6のPromiseは2つのメソッド、[then()](Promise.then) と [catch()](Promise.catch)を持っている。これらのメッソドは各々操作が成功または失敗した際に呼ばれるコールバックを要求する。Dexieの非同期メソッドはすべてPromiseのインスタンスを返す。これにより、プロジェクトに含まれる例で見られるように、APIは使いやすいものになっている。

#### Promiseの互換性
DexieのPromisesは A+ / ES6 準拠であり、bluebird や Q、ネイティブPromiseなどの他のPromiseライブラリとも魔法のようにうまく動かすことができる。DexieのPromisesはTypescript やES7のasync / await でも使用することができる。ただし、`Dexie.Promise`はトランザクション内の操作を行う際の使用に留めておくことが重要である。そうでないとindexedDB自体の制限により実行中のトランザクションが意図より早くコミットされることがある。ただし、トランザクションの最終結果（db.transaction()により返される最終的なPromise）は他の任意のPromiseライブラリと安全に混ぜることも、変換することも可能である。

#### Promise固有データ
DexieのPromisesは[スレッド・ローカル・ストレージ](http://en.wikipedia.org/wiki/Thread-local_storage) と同じパターンをサポートしており、実行中のPromiseおよびその子Promiseにバインドされるスタティックプロパティを持つことができる。これはAngularの[zone.js](https://github.com/angular/zone.js/) と同じであるが、対象はPromiseだけであり、globalを変更することはできない。Dexie.jsとそのトランザクションAPIはそれに強く依存している。なぜなら、それによりコードはトランザクションオブジェクトを渡すことなく実行中のトランザクションを知ることができるからである。
[Promise-Specific Data doc](Promise.PSD)
supports a pattern similar to  where it is possible to have static properties that is bound to the executing promise and all it's child-promises. This is similar Angular's [zone.js](https://github.com/angular/zone.js/) but only for Promises and without having to modify globals. Dexie.js and it's transaction API heavily depends on it since it enables code to be aware of the currently executing transaction without having to pass transaction objects around. [Promise固有データ](Promise.PSD).

#### 例外処理
DexieではindexedDBとは異なり、Promise.catch()メソッドという、例外を捉える単一の方法が存在する。標準的なtry..catch()を使用する必要はどこにもない。その理由はcallerに複数のエラー処理の方法を考える必要をなくすことである。トランザクションを使用すると、データベース操作毎にpromiseのcatch()処理をするのではなく、トランザクションの最終地点の一箇所ですべてのエラーを捉えられるという利点もある。任意の未捕捉エラー（エラーイベントであれ、例外であれ、コード中の変数のミススペルであれ）は実行中の[トランザクション](Transaction)をアボートさせ、返り値の[Promise](Promise) のrejectを呼び出し、トランザクションスコープに付与された任意のcatch()節を呼び覚ますことになる。

```js
db.transaction('rw', db.friends, function() {

    ...

    window.MissSpelledVar.NonExistingVar = 3; // 失敗する!

}).catch (function (err) {

    // トランザクションはアボート!
    console.error(err);

});
```

すべてのトランザクションPromiseはcatchされるか、callerに返されるべきである。このパターンに従わない場合は、[Promise.on('error')](Promise.on.error) が発火する。

```js
Dexie.Promise.on('error', function (err) {
    // 未捕捉のDB関連のエラーと例外をすべて補足する
    console.error(err);
});
```

#### 補足は処理を意味する!
トランザクション内でデータベース操作からのPromiseを補足した場合、それは処理されたと考えられ、トランザクションはアボートしない。これは、トランザクションがアボートすることを期待して、ログ出力のためだけにトランザクション内でPromiseを補足する時、一般的な落とし穴になる可能性がある。これを避ける方法は処理しないエラーをre-throwすることである。

```js
db.transaction('rw', db.friends, function() {

    db.friends.add({id: 1, name: "Foo"}).catch(function(e) {
        console.error("Failed to add Foo friend");
        throw e; // トランザクションをアボートするためにRethrow
    });

})
```

#### トランザクションを使う
2つ以上の操作を行いたい場合は常にトランザクションを使うことでコードを簡素化できる。トランザクションを使うことにより以下の利点を享受できる。
* データベースを更新中に何らかのエラー（あらゆる種類のエラーイベントや例外）が発生した場合、トランザクションはアボートし、すべての変更はロールバックされる。
* したくなければPromiseを処理する必要がまったくない。それを処理できるようにすべてはトランザクションにカプセル化される。
* 操作はすべて同期的に書くことができ、処理を行う前に前の処理が終わるのを待つ必要がない（以下の2つめのコード例を参照）。
* write操作後のread操作もwriteの終了を待たずに行うことができる。この場合でも、結果にはすべての変更が含まれる。これが可能なのは、現在のトランザクションで実行する保留中のwrite操作がある場合はすべての操作がキューイングされるからである。
* どのエラーも見逃されることはない。最終的なcatch()メソッドですべてのエラー（あらゆる種類のエラーイベントと通常の例外の両者）を補足する。

以下はトランザクションブロックの利用法である:

```js
db.transaction('rw', db.friends, db.pets, function () {
    // 発生した任意のデータベースエラーイベントはトランザクションをアボートさせ
    // 以下のcatch()メソッドに送られる。
    // 任意の例外が投げられても同じ。

    return db.pets.add({name: 'Bamse', kind: 'cat'}).then(function (petId) {
        return db.friends.add({name: 'Kate', age: 89, pets: [petId]});
    });

}).catch(function (error) {
    // エラーをログ出力したり表示したり

    console.error (error.stack || error);

});
```
注:
* 'friends' と 'pets' は[Version.stores()](Version.stores())メソッドを使って登録されたobjectStoreである。
* read操作しかしない場合は、`"rw"` は `"r"` に置き換える。
* トランザクション内の連続的なデータベース操作で発生するエラーも、一連のthen()コールバックで発生する例外も、トランザクションのcatch()メソッドで補足される。
* 失敗したDB操作を明示的に補足した場合は、トランザクションがアボートされない場合がある。

```js
db.transaction('rw', db.friends, function() {
    db.friends.add({id:1, name:"Fredrik"});
    db.friends.add({id:1, name:"Fredrik"}).catch(function (err) {
        // 同じ主キーを2度登録しようとするともちろん失敗する。しかし、
        // このエラーを明示的に補足しているのでトランザクションはアボートしない。
        // こうすることでトランザクションを継続させることができる。
        // トランザクションをアボートさせたい場合は、
        // Dexie.currentTransaction.abort()を実行するか、例外を投げるか、
        // 単に次を実行する:
        // return Dexie.Promise.reject(err);
    });
}).then (function () {
    alert ("Transaction successfully completed");
});
```

トランザクションを使用している場合は、add(), put(), update(), delete(), modify()操作の対象を次の行で処理を待つことなく問い合わせることができる。待つことはフレームワークで処理されている。トランザクションを使うことで毎回 .then()をコールする必要がなく、いかにコードが簡素化するか、以下のコードの違いを見てもらいたい。

##### トランザクションを使用しないコード例
```js
db.friends.add({ name: "Ulla Bella", age: 87, isCloseFriend: 0 }).then(function () {

    return db.friends.add({ name: "Elna", age: 99, isCloseFriend: 1 });

}).then(function (){

    return db.friends.where("age").above(65).each(function (friend) {
        console.log("Retired friend: " + friend.name);
    });

}).catch(function (error) {

    console.error(error);

})
```

##### トランザクションを使用したコード例
```js
db.transaction("rw", db.friends, function () {

    db.friends.add({ name: "Ulla Bella", age: 87, isCloseFriend: 0 });
    db.friends.add({ name: "Elna", age: 99, isCloseFriend: 1 });
    db.friends.where("age").above(65).each(function (friend) {
        console.log("Retired friend: " + friend.name);
    });

}).catch(function (error) {

    console.error(error);

});
```

上の例では、同一のトランザクション内ではadd()操作を待つ必要が無いことを示している。

#### IndexedDBのトランザクションが持つ自動コミット

IndexedDBはtick内で使用されなくなるや否やトランザクションをコミットする。これはトランザクションスコープ内では他の非同期APIを呼んではいけない（少なくともそれの終了を待っていいけない）ことを意味する。それをするとトランザクションの使用を継続しよとするや否やTransactionInactiveErrorが投げられることになる。これはIndexedDBのふるまいなのでDexie.Promiseでコールをカプセル化しても回避することはできない。

#### 入れ子のIndexedDBトランザクション

バージョン0.9.8以降, Dexieは入れ子のトランザクションサポートした。

```js
db.transaction('rw', db.friends, db.pets, function () {
    // メイントランザクションブロック
    db.transaction('rw', db.pets, function () {
       // サブトランザクションブロック
    });
});
```

入れ子のトランザクションが持つ能力は、トランザクションを使用する関数が、そのすべてのコールをより大きなトランザクションに包み込むより高レベルなコードにより再利用できることである。

より詳細なトランザクションの使用法については[Dexie.transaction()](Dexie.transaction())も参照されたい。
