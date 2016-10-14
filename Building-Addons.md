Dexieはアドオンで拡張できるよう設計されている。

### Dexieを拡張するメソッド

#### [Dexie.addons](Dexie.addons)
この配列はDexieを拡張する関数を含む。アドオンは `Dexie.addons.push(fn)` を使うことで自らをDexie.addonsに登録できる。以下はその例である。

```js
import Dexie from 'dexie';

export function ForEachAddon (db) {
    // コレクションでeach()の代わりにforEach()を使えるようにする。
    db.Collection.prototype.forEach = db.Collection.prototype.each;
}

// アドオンをデフォルトで含まれるように登録する（オプション）
Dexie.addons.push(ForEachAddon);

```

ES5:

```js

function ForEachAddon (db) {
    // コレクションでeach()の代わりにforEach()を使えるようにする。
    db.Collection.prototype.forEach = db.Collection.prototype.each;
}

// アドオンをデフォルトで含まれるように登録する（オプション）
Dexie.addons.push(ForEachAddon);

```


#### Dexieのクラスがどこにあるかを理解する
Dexie classes such as CollectionやTable、WriteableTableなどのDexieのクラスはDexieのコンストラクタのクロージャスコープに作成されている。Prototypeを拡張するには、Dexieのインスタンスを使用しなければならない。以下の例を参照されたい。

#### 既存のメソッドをオーバーライドする
任意のクラスの既存のメソッドをオーバーライドするには、単にその現在値を独自の関数に変更すればよい。オーバーライドするための手軽な関数がDexie.override()である。以下はその例である。

```js
db.Collection.prototype.each = Dexie.override (db.Collection.prototype.each, function (originalEach) {
    return function () {
        var returnValue = originalEach.apply(this, arguments);
        // 何らかの追加処理
        return returnValue;
    }
});
```

#### Protectedなメソッド
APIリファレンスにはDexieのprotectedなメソッドやプロパティの記述はない。しかし、コードを見ると、先頭がアンダースコアのたくさんのメソッドやプロパティを見つけるだろう。独自のアドロンではデータベースエンジンのふるまいを変更するためにprotectedなメソッドをオーバーライドできる。これの例を見るためには、[Dexie.Observable.js](https://github.com/dfahlander/Dexie.js/blob/master/addons/Dexie.Observable/src/Dexie.Observable.js)がどのように実装されているかを見よ。

注: 我々は互換性のためまだ文書化されていないアンダースコア付きのプロパティやメソッドのすべてをできるだけ保持するつもりであるが、保証するものではない。重要なAPIの変更について確実に情報提供できるように、開発したアドオンについて、そのソースのアクセスアドレスとともに[我々](https://github.com/dfahlander/Dexie.js/graphs/contributors)に知らせて欲しい。さらに確実にするためには、アドオンをフォークしたDexie.js/addonsに置き、プルリクエストで最新情報を知らせて欲しい。

#### Prototypeを使う場合と使わない場合
すべての内部クラス（Collection, WhereClause, Table, Transactionなど）はすべてのメソッドでprototypeを使用している。これはインスタンスの生成を最適化するためである。しかし、メインとなるDexieクラス自体は今のところprototypeを使用していない。なぜなら、メインクラスは通常シングルトンであり、インスタンスを生成することは極めて稀だからである。

したがって、メインクラス（Dexie）のメソッドを拡張またはオーバーライドするには、アドオンに第1引数で渡される対象となるDBインスタンスのプロパティを変更するべきである。他のすべての内部クラス（Collection, WhereClause, Tableなど）については、すべてのメソッドはprototypeを使用しているので、そのprototypeをオーバーライドすることができる。

#### サブクラスを作成する
Dexieを拡張するもう一つの方法は、Dexieを派生させるか、既存のクラスを派生させた新たなクラスを作成してアドオンを作成する方法である。たとえば、TableかWriteableTableを派生させてprotectedメソッド db._tableFactory() をオーバーライドし、そこでインスタンスを作成する。

#### アドオンを実行するもう一つの方法
Dexie.addonsに登録する代わりに派生クラスを作成してそれを呼び出す。以下はその例である。

```js
import Dexie from 'dexie';

class MyDerivedDexie extends Dexie {
	anotherProperty;

	anotherMethod() {
		// ここで何かを行う...
	}

  constructor (name, options) {
  	super(name, options);
  	this.anotherProperty = "other prop";
  }
}

```

ES5:
```js
function MyDerivedDexie (dbname, options) {
    Dexie.call(this, dbname, options);
    this.anotherProperty = "other prop";
    this.anotherMethod = function () {
        // ここで何かを行う...
    };
}
```

このアドオンを使う:

```js
var db = new MyDerivedDexie("DerivedSampleDB");
alert (db.anotherProperty);
db.anotherMethod ();
```

#### AMDベースのアドオンを作成する

純粋なAMDベースのアドオンを作成する場合は、（慣例により）Dexie.addonsに登録してはならない。ユーザがDexieのコンストラクタでオプションとしてアドオンを明示的に指定できるモジュールとする。

```js
define('Dexie.NequalAddon', ["Dexie"], function (Dexie) {
    function NequalAddon (db) {
        db.WhereClause.prototype.notEqualTo = function (value) {
           return this.below(value).or(this._ctx.index).above(value);
        };
    }
    return NequalAddon;
}
```

このアドオンを使う:
```js
require(['Dexie', 'Dexie.NequalAddon'], function (Dexie, DexieNequalAddon) {
    var db = new Dexie('testdb', {addons: [DexieNequalAddon]});
    db.version(1).stores({...});
    db.open();
    ...
});
```
