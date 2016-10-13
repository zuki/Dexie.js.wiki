### Dexieクラス

Dexieはクラスであり、名前空間でもある。Dexieのインスタンスはデータベースコネクションを表す。名前空間としてのDexieは関数やユーティリティ、クラスのエクスポートエリアとして使用される。単なるHTMLブラウザ環境ではこれは、"Dexie.js" を読み込むことはwindowにひとつのプロパティ、window.Dexieを追加するだけであることを意味する。webpackやrequire.jsなどのモジュール環境を利用している場合は、Dexieはそれをrequireした時に得られるものである。以下はincludeした後、どのようにDexieを使用するかを示す例である。

```js
    // インスタンスを作成
    var db = new Dexie("MyDatabase");

    // スキーマを定義
    db.version(1).stores({
        myObjectStore1: "primaryKey, index1, index2, ...",
        myObjectStore2: "primaryKey, index1, index2, ...",
        ...
    });

    // データベースをオープン
    db.open().catch(function (e) {
        console.error("Open failed: " + e);
    });
```

Dexieは、そのバックエンドであるindexedDB実装同様、非同期データベースである。これは結果を要求する操作はすべて、結果が直接帰らないことを意味する。そのような操作のすべては代わりに[Promise](http://www.html5rocks.com/en/tutorials/es6/promises/)を返す。

Dexieは待ち行列操作もサポートしている。これは、db.open()をコールした後は、たとえまだopen()が終了していなくても、すぐにデータベースの使用を開始できることを意味する。open()が失敗した場合は、エンキューされた操作は直ちに失敗し、openリクエストからのエラーイベントが発火される。これは、db.open()についてはcatch()する必要が無いことを意味する。エラーはデータベースに向けた任意のリクエストにより補足されるからである。

### Tableクラス

[Table](Table) とそのサブクラス [WriteableTable](WriteableTable) はオブジェクトストアを表現する。Tableインスタンスはトランザクション状態にも非トランザクション状態にもすることができる。Dexieインスタンス上で、[スキーマ定義した](Version.stores())オブジェクトストア毎のWriteableTableの非トランザクション状態のインスタンスに対して直接アクセスできる。

```js
    var db = new Dexie("FriendsAndPetsDB");

    db.version(1).stores({
        friends: "++id,name,isCloseFriend",
        pets: "++id,name,kind"
    });
    db.open();
    db.friends.add({name: "Ingemar Bergman", isCloseFriend: 0});
    db.pets.add({name: "Josephina", kind: "dog", fur: "too long right now"});
```

_注: 主キーにおける`++id` (または `id++`) は自動加算されることを意味する。_
_注2: プロパティの指定はインデックスを貼りたいものだけが必要である。オブジェクトストアは格納するオブジェクトのあらゆるプロパティを許容するが、索引化されたプロパティでしかオブジェクトの問い合わせはできない。_

コードからわかるように、`db.friends` と `db.pets` は、[WriteableTable](WriteableTable)のインスタンスであり、直接操作可能である。

[Table](Table) と [WriteableTable](WriteableTable) はオブジェクトストアに対する、データの問い合わせ、追加、置換、削除、クリア、変更など、すべての操作を行うエントリポイントである。

Visual Studio 2013または2015を使っている場合は、Dexieを使う際に素晴らしいコード補完機能が得られる。Visual Studioはバックグラウンドでコードを実行し、DexieがAPIに追加したあらゆるものを検知するからである。入力を開始した場合のコーディング上の利点は次をクリックすると見ることができる。

![VS2012 IDEにおけるコード補完](https://dl.dropboxusercontent.com/u/8907080/dexie/codecompletion1.png)

また、firendsの先を入力する際には IDE は次のようにガイドする。

![VS2012 IDEにおけるコード補完](https://dl.dropboxusercontent.com/u/8907080/dexie/codecompletion2.png)

IDEがコールバックの入力引数の型を知っている場合は、この補完はPromiseコールバックにも及ぶ。

WebStormやVSCode、Sublime Text、Atomを使っている場合は、この素晴らしいコード補完は、Typescriptで書いていない限り得ることはできない。将来のバージョンではDexieのソースコードにおいてJSDocを使うことによりこれを改善したいと考えている。コード補完はコードをより早く、より良いものにするので実現したと思っている。だれかプルリクエストして欲しい。

### トランザクション

一連の処理においてデータベースに対して複数の操作を行おうとする場合は常に、通常はトランザクションを使うことになる。[トランザクション](Transaction)は完全な[ACID](http://en.wikipedia.org/wiki/ACID)トランザクションを表現する。トランザクションを使うと次の利点が得られる。

* データベーすを変更する際、どんなエラーが発生してもすべての変更はロークバックされる。
* すべてのwrite操作を同期的に行うことができる。すなわち、1つの操作の終了を待つことなく次の処理を開始することができる。
* あらゆるエラーイベントやどんな種類の例外もトランザクションのcatch()メソッド一つで補足できる。そのため、どんなものであれ例外がアプリケーションをストールさせることはない。たとえミススペルの変数名の使用などの"実行時"例外であっても、またそれがトランザクションコールバックの_コールバックのコールバック_で起きたとしても補足される。
* ブラウザはいつでも閉じることができることを思い出されたい。操作の途中のどこかでユーザがブラウザを閉じると何がおきるか考えてみよ。不正な状態になるだろうか。もしそうなら、トランザクションを使用しなさい。トランザクションは操作の途中にブラウザが閉じられたらすべての操作をアボートさせるからだ。

以下はどのようにトランザクションブロックに入るかを示したものである。

```js
    db.transaction("rw", db.friends, db.pets, function() {
        // どんなデータベースエラーイベントが発生してもトランザクションをアボートさせ、
        // 次のcatch()メソッドに送られる。
        // どんな例外が投げられてもまったく同じ規則が適用される。
    }).catch(function (error) {
        // エラーをログ出力または表示
    });
```

注:
* 'friends' と 'pets' は[version()](Dexie.version()) メソッドを使って登録されたobjectStoreである。
* ストアに対しread操作しかしない場合は、`"rw"` は `"r"` に置き換える。
* ブロック中のネストしたコールバック内で発生したエラーもcatch()メソッドで補足される。
* 特定のエラーを[catchする](Promise#catch)ことによりトランザクションをアボートさせないことも可能である。([Dexie.transaction()](Dexie.transaction()) を参照).

#### トランザクションのライフタイム

IndexedDBトランザクションの寿命は短い。これを覚えておくこと。トランザクションはjavascriptのtick内でトランザクションを使って何もしないと直ちに自動コミットされる。したがって、どこかで`setTimeout(cb, 0)`を実行している場合は、トランザクションが生きていると期待しては行けない。tick間でトランザクションが生き続けるようにする唯一の方法はトランザクション上でデータベース操作を行うことである。そうすればその操作が失敗する（catch())か、成功する（then())までトランザクションは生きている。そして、次の操作を行うことでもうしばらく行き続けさせことができる。しかし、そのようなトランザクションの継続はコーディングプラクティスとしては良いものではない。ajaxサーバに接続してajaxコール間でトランザクションを保持したい状況があるかもしれない。そのような状況では、トランザクション内とは異なるアトミック性をエミュレートした方が良い。トランザクションが生きているとデータベーすをブロックするからである。

トランザクションにはcommit()メソッドは存在しない。エラーが発生しないと自動的にコミットするので必要ないからである。ただし、トランザクションをabort()することは可能である。

### データベースのバージョニング

indexedDBのバックエンド機構のおかげで、indexedDBを使用する際のデータベースのバージョニングは基本的なものである。Dexieを使うと、indexedDBフレームワークの上に構築したさらに簡単な更新フレームワークを得ることができる。

最初に次のようなデータベーススキーマがあったとする。

```js
    var db = new Dexie("FriendsDB");
    db.version(1).stores({friends: "++id,name"});
```

このスキーマは自動加算される主キー "id" とプロパティ "name" にインデックスを作成することを指定しているだけである。アプリケーションでは`phone`や`email`など他のプロパティも保存できるが、インデックスは作成されない。

```js
    db.friends.put({
        name: "Arnold",
        phone: "123456",
        email: "arnold@abc.com",
        shoeSize: 88
    });
```

アプリケーションを公開して人々がそれを使い始めたとしよう。しばらくして、ある靴のサイズを持つ友達を検索できるという新たな機能をユーザがリクエストした。しかし、スキーマでは靴のサイズのインデックスは作成していなかった。アプリケーションの次のバージョンでどのようにインデックスを追加するのか。次のようにする。

1. `db.version(1).stores({friends: "++id,name"});` の行はそのままでさわらない。- **そのバージョンを使用しているユーザが存在する限り触ってはいけない。**
2. 代わりに新たな行を追加する: `db.version(2).stores({friends: "++id,name,shoeSize"});`.

ほら、これだけ。これで、バージョン１では失敗する、`db.friends.where('shoeSize').between(37,39)` のようなコードを実行することができる。


OK, これはすばらしい。しかし、**データ構造**を変える必要がある場合はどうか。たとえば、´name´ を´firstName´ と ´lastName´ に分割してそれぞれをインデックス化したいとする。以下がその方法である（今回はすべてのバージョンを含むコード全体を示した。したがって、全体の中でどのようにしているか見ることができる）。

```js
var db = new Dexie("FriendsDB");
db.version(1).stores({friends: "++id,name"});
db.version(2).stores({friends: "++id,name,shoeSize"};
db.version(3).stores({friends: "++id,shoeSize,firstName,lastName"}).upgrade(function(t) {
    // バージョン２に基づくデータをアプデートするバージョン３用のアップデータ関数:
    return t.friends.toCollection().modify(function(friend) {
        // 各friendを更新:
        friend.firstName = friend.name.split(' ')[0];
        friend.lastName = friend.name.split(' ')[1];
        delete friend.name;
    });
});
```

これでよし。既存のユーザのデータは自動的に更新されることになる。

ここで気をつけるべき点は何か?

* 世の中にそのバージョンのインストール済みのコードがある限り古いバージョンは保持する
* 更新された`stores({...})`仕様を持つ新たな`version(x)`を追加することによりインデックスを作成/削除/変更する
* 新たなバージョンのテーブルのstore定義として`null`を指定しない限り、テーブルは削除されない
* 新たなバージョンで必要なものは変更したテーブルの指定だけである

テーブルが50個あり、その内の1つにインデックスを追加する必要がある場合、新たなバージョン仕様においてはすべてのテーブルを再定義する必要はないことに注意することが重要である。変更する必要のあるテーブルの更新バージョンを指定するだけでよい。ただし、インデックスは別で、新たなバージョンで指定しないとすぐに削除される。

```js
db.version(1).stores({
    foo1: 'id,x,y,z',
    foo2: 'id,x,y,z',
    foo3: 'id,x,y,z'
});
// 'foo1'のインデックス`y`を削除する:
db.version(2).stores({
    foo1: 'id,x,z'
});
// 'foo2'にインデックス`x2`を追加する:
db.version(3).stores({
    foo2: 'id, x, x2, y, z'
});
// テーブル'foo3'を削除する:
db.version(4).stores({foo3: null});
```

バージョン定義の順番は重要ではない。そうしたいなら最新のバージョンから始めても良い。DexieはDBを開く前にバージョンをソートし、指定されたうちもっとも大きなバージョンを対象バージョンとみなすからである。

オープン/アップグレード処理の流れについて:

1. ユーザのコードがdb.open()を呼び出す。
2. データベースが存在しない、あるいは、前のバージョンが存在した場合、indexedDBの`onupgradeneeded` イベントが発火し、Dexieにより処理される。
3. Dexieは現在使用されているバージョンが何か検査する。データベースが存在しない場合、Dexieはstoreスキーマ文法をパースし、それに従って、最新バージョンを直接初期化し、storeを追加し、インデックスを作成する。この場合はupgrade()関数は実行されない。
4. 前のバージョンがインストールされている場合は、Dixieは各バージョンのdiffを取り、順番にstoreとインデックスの追加と削除を行う。同時に登録された更新関数も実行する。

エラー処理: これら一連の処理の中で更新関数でエラーが発生した場合、更新トランザクションはロールバックされ、db.open()は失敗する。これはどんな場合でもデータが中途半端に更新された状態になることはないことを意味する。

### 変更を追跡する

Dexieでは各データベースの変更を制御・監視することができる。データの操作にどのメソッドが使用されているかにかかわらず、DexieはCREATE, UPDATE、 DELETEのいずれかが行われているかを知らせることができ、必要に応じて変更を操作するためのフックコールバックを提供している。READ操作をフックすることも可能であり、オブジェクトがデータベースから読み込まれ、呼び出し元に配信されるたび毎に呼び出されるプロキシ関数を提供が可能である。

#### CRUD フック ([CREATE](Table.hook('creating')), [READ](Table.hook('reading')), [UPDATE](Table.hook('updating')), [DELETE](Table.hook('deleting')))

CRUDフックは事項しているCRUD操作のいずれかにアプリケーションコードやアドオンが関与することを可能にする。データベースから読み込まれたり、データベースが更新されようとするたびに、それを変更したり、イベントに反応したりすることを実装可能にする。

CRUDフックは極めて強力なものである。同期化、監視、高度なカスタムインデックス、外部キー実装、ビューなどを実行するDexieアドオンを作成することが可能だからである。

#### フックに関するドキュメント
* [hook('creating')](Table.hook('creating'))
* [hook('reading')](Table.hook('reading'))
* [hook('updating')](Table.hook('updating'))
* [hook('deleting')](Table.hook('deleting'))

### [populate](Dexie.on.populate) イベント

データベースの稼働のために初期データが必要で、そのデータがデータベース作成時に投入されるだけでその後はない場合、populateイベントを購読することができる。これはデータベースが初期作成される時のみ呼び出され、データベースのアップグレードの際には呼び出されない。

```js
    var db = new Dexie("MyTicketDB");

    db.version(1).stores({
        tickets: "++id,headline,description,statusId",
        statuses: "++id,name,openess"
    });

    db.on("populate", function() {
        // いくつかのデフォルト状態でDBを初期化する:
        db.statuses.add({id: 1, name: "opened", openess: true});
        db.statuses.add({id: 2, name: "closed", openess: false});
        db.statuses.add({id: 3, name: "resolved", openess: false});
        db.statuses.add({id: 4, name: "wontfix", openess: false});
    });
```

ajaxコールによりデータを投入する方法を示す例は [Ajaxによるデータ投入サンプル](Dexie.on.populate#ajax-populate-sample)にある。

### Promise

Dexieは[Taylor Hakes](https://github.com/taylorhakes)による[promise-light](https://github.com/taylorhakes/promise-light)をベースとした、Promise/A+とECMAScript6準拠の独自の[Promise](Promise)を持っている。Promiseは操作が完了または失敗された時に呼び出されるthen()メソッドを持っている。then()メソッドの第1引数は`complete`コールバックであり、第2引数は`fail`コールバックである。ECMAScript6では、失敗を補足するthen(null, fn) のショートカットとしてcatch()メソッドが追加されており、これによりthen()は成功メソッドとしてのみ、caht()はエラーメソッドとしてのみ使用することが可能になる。DexieのPromise実装では操作が失敗しても完了しても呼ばれるfinally()メソッドも持っている。Dexieの非同期メソッドはすべてPromiseのインスタンスを返す。これによりAPIの使用をより簡単に、エラー処理をよりロバストにしている。

Promiseの使い方:

```js
    var arrayPromise = db.friends.where('name').startsWithIgnoreCase('arnold').toArray();
    arrayPromise.then(function(a) { console.log(a.length); });
    arrayPromise.catch(function(err) { console.error(err); );
```

ただし、Dexieは値としてPromiseを返すすべてのメソッドにちょっとしたショートカットを用意している。そのため、上のコードは次のように書ける。

```js
    db.friends.where('name').startsWithIgnoreCase('arnold').toArray(function(a) {
        console.log(a.length);
    }).catch(function(err) {
        console.error(err);
    });
```

<i>注: 非同期に動作するDexieのメソッドはすべてPromiseを返す。また、`toArray()`のような値を返すほとんどメソッドは`toArray()`のショートカットも提供している。そのため、then()を呼ぶ代わりにメソッドに直接コールバックを渡すことができる。
</i>

```js
    db.friends.toArray().then (function (result) {
    });
```

は次のように書ける:

```js
    db.friends.toArray(function (result) {
    });
```

### 特定の例外クラスを補足する

DexieのPromise.catch()の実装では、JavaやC#同様、特定の例外クラスを補足可能である。

```js
    db.friends.where('name').startsWithIgnoreCase('arnold').toArray(function(a) {
        console.log(a.length);
    }).catch(DOMError, function(e) {
        console.error("DOMError occurred: " + err);
    }).catch(TypeError, function(e) {
        console.error("TypeError occurred: " + err);
    }).catch(function(err) {
        console.error("Unknown error occurred: " + err);
    }).finally(function(){
        console.log("Finally the query succeeded or failed.");
    });
```

##### Promiseに関する更に詳しい情報源
* http://www.html5rocks.com/en/tutorials/es6/promises/
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
* http://promises-aplus.github.io/promises-spec/

### WhereClause

次の2つのメソッドを使って[Table](Table)インスタンスからオブジェクトを検索できる。

* [Table.get()](Table.get()) - 主キーでオブジェクトを検索
* [Table.where()](Table.where()) - 高度なクエリでオブジェクトを検索

get() クエリの例:

    db.friends.get(2).then(function(friend) {
        console.log("Friend number 2: " + JSON.stringify(friend));
    }

シンプルな where() クエリの例:

    db.friends.where('shoeSize').above(37).count(function(count) {
        console.log("I have " + count + " friends with shoesize above 37!");
    });

高度な where() クエリの例:

    db.friends.where('shoeSize')
        .between(37, 40)
        .or('name')
        .anyOf(['Arnold','Ingemar'])
        .and(function(friend) { return friend.isCloseFriend; })
        .limit(10)
        .each(function(friend){
            console.log(JSON.stringify(friend));
        });

### [AND](Collection.and()) と [OR](Collection.or())

indexedDBは論理積（AND）と論理和（OR）をサポートしていない。Dexieはこれらを2つの異なる方法で実装している。両者の異なる目的に照らして性能の面で合理的だからである。Dexieは論理和を2つの異なるリクエストを同時に実行し、これらリクエストの和集合を取るように実装している（これに関する詳細は[この論文](http://www.codeproject.com/Articles/744986/How-to-do-some-magic-with-indexedDB)を参照）。

`or()` メソッドは文字列を引数に取り、`where()`と同じように動作する。一方、`and()`メソッドは（フィルター）関数を引数に取り、反復処理において結果をフィルタリングする。

では、なぜ and()とor()の実装は異なるのか。その理由は次のとおりである。

* 論理和（OR）はフィルタリングでは実行_できない_。それを得るには2つのクエリでデータベーすを検索しなければならない。
* 論理積（AND）の処理をデータベースに任せても（2つの独立したクエリを実行して、両方の結果に共に含まれないエントリを取り除く）パフォーマンスは得られない。論理積実装の最高の選択肢は間違いなくJavascriptによるフィルタリングである。また、呼び出し元には、`where()`メソッドでは適切なインデックスを選択し、`and()`メソッドで残りをフィルタリングすることが重要であることが明らかである。

### [チュートリアルに戻る](Tutorial)
