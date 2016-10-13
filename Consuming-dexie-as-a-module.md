DexieはES6で書かれており、UMDフォーマットで配布されている。普通のscriptタグで使用することも、CJSやAMD、ES6のモジュールとしてrequireすることもできる。

普通のスクリプトは何かをテストするにはふさわしい。しかし、長期的にはモジュールベースのアプローチの方が望ましい。依存パッケージの追跡にはパッケージマネージャが助けになるだろう。パッケージシステムとモジュールシステムの組み合わせの選択肢は数多く存在する。ウェブアプリケーションでは`npm + webpack`で完璧にうまくいくので、この組み合わせでスタートしよう。

### NPM と webpack

通常NPMを使ってアプリケーションのバージョンや依存を追跡する。NPMはcommonjsモジュールとwebpackを使用する際の完璧なプラットフォームでもある。

`npm`をバンドルしているNode.jsはすでにインストール済みであると仮定する。新たなnpmパッケージの初期化から始める。新たなディレクトリに`cd`して以下を実行する。

```
mkdir hello-dexie
cd hello-dexie
npm init
# package.jsonを生成するためにすべての質問に単にenterを押下する
npm install dexie --save
npm install webpack -g
```

Dexieを使用するjavascriptファイル（index.jsなど何でも）を書く。

index.js
```js
var Dexie = require('dexie');
var db = new Dexie('hellodb');
db.version(1).stores({
    tasks: '++id,date,description,done'
});

// ここではDexie.spawn()やyieldに戸惑ってはならない。これらはDexieの使用には
// 必要ないが、コードを簡素化するために使用している。Promiseに精通している場合は、
// 代わりに普通のPromiseスタイルを使われたい。
Dexie.spawn(function*() {
    var id = yield db.tasks.put({date: Date.now(), description: 'Test Dexie', done: 0});
    console.log("Got id " + id);
    // 次に一連のタスクを追加しよう
    yield db.tasks.bulkPut([
        {date: Date.now(), description: 'Test Dexie bulkPut()', done: 1},
        {date: Date.now(), description: 'Finish testing Dexie bulkPut()', done: 1}
    ]);
    // Ok, では問い合わせよう

    var tasks = yield db.tasks.where('done').above(0).toArray();
    console.log("Completed tasks: " + JSON.stringify(tasks, 0, 2));

    // Ok, では 'Test Dexie'タスクを完了させよう
    yield db.tasks
        .where('description')
        .startsWithIgnoreCase('test dexi')
        .modify({done: 1});

    console.log ("All tasks should be completed now.");
    console.log ("Now let's delete all old tasks:");

    // 次に、古いタスクをすべて削除しよう
    yield db.tasks
        .where('date')
        .below(Date.now())
        .delete();

    console.log ("Done.");

}).catch (err => {
    console.error ("Uh oh! " + err.stack);
});
```
*このコードでは Dexie.spawn() と yield を使っている。これを読み込むにはモダンブラウザが必要である。Dexieはyieldキーワードを使用する必要はないことに注意されたい。ただし、使用するとコードを大幅に簡素化できる。この詳細については[yieldによる簡素化](https://github.com/dfahlander/Dexie.js/wiki/Simplify-with-yield)を読まれたい。*

次に、HTMLページを作成する。

index.html
```html
<html>
    <head>
        <meta charset="utf-8">
    </head>
    <body>
        <script type="text/javascript" src="bundle.js" charset="utf-8"></script>
    </body>
</html>
```

見た通り、ページは bundle.js というファイルを読み込んでいるだけである。これは次のコマンドを実行することによりwebpackが生成したファイルである。

```
webpack ./index.js bundle.js
```

さて、ブラウザでこのウェブページを開いてみる。Edgeブラウザーを使用している場合は、ファイルシステム上にあるページを開くことはできない。EdgeはidexedDBをブロックするからである。素晴らしいモジュール `http-server`を使えばローカルWebサーバを立ち上げ、そこからアクセスできるだろう。

```
npm install -g http-server
http-server .
```
ブラウザで[http://localhost:8080/](http://localhost:8080/)にアクセスし、F12を押下してコンソールログ出力を見よ。

これで完了.

### NPM と rollup

main.js:
```js
import Dexie from 'dexie';

var db = new Dexie('mydb');
db.version(1).stores({foo: 'id'});

db.foo.put({id: 1, bar: 'hello rollup'}).then(id => {
    return db.foo.get(id);
}).then (item => {
    alert ("Found: " + item.bar);
}).catch (err => {
    alert ("Error: " + (err.stack || err));
});
```

index.html
```html
<html>
    <head>
        <meta charset="utf-8">
    </head>
    <body>
        <script type="text/javascript" src="bundle.js" charset="utf-8"></script>
    </body>
</html>
```

シェルにおいて:
```
npm install dexie --save
npm install rollup -g
rollup main.js -o bundle.js
```

ES6バージョンは https://npmcdn.com/dexie@latest/src/Dexie.js にある。ただし、rollupはpackage.json中のjsnext:mainを読み込むので、'dexie'をインポートするだけで十分である。


### Bower

DexieはBower経由でもインストールできる。

```
bower install dexie --save
```

Dexieはbower_componentsに置かれる。requirejsを適切に設定しなければならない。次のrequirejsを参照されたい。

### requirejs

requirejsは、npmやwebpackが行うようなマジックでモジュールを見つけることはない。したがって、requireの設定を適切に修正する必要がある。

```js
require.config({
    paths: {
        "dexie": "node_modules/dexie/dist/dexie" // または Bowerの配置先、または、単に https://npmcdn.com/dexie/dist/dexie
    }
});

// そして使用する:
requirejs(['dexie'], function (Dexie) {
    var db = new Dexie('dbname');
    ...
});
```

### systemjs

System.js もnpmやwebpackのようなマジックは持たない。その配置場所とモジュールタイプを設定する必要がある。以下にその方法を示す。

```
npm install dexie --save
```

systemjs.config.js
```js

System.config({
    map: {
        'dexie': 'node_modules/dexie/dist/dexie.js'
    },
    packages: {
        'dexie': { format: 'amd' } // または 'cjs'
    }
});
```

### Typescript

Typescriptとnpmを使う場合は超簡単である。以下を確認するだけである。

* npmを使ってDexieをインストールする `npm install dexie --save`
* tsconfigに `{ moduleResolution: 'node' }` を含める

コードでは、Dexieをインポートして、そのサブクラスを定義する。

```ts
// Import Dexie
import Dexie from 'dexie';

// Subclass it
class MyDatabase extends Dexie {
    contacts: Dexie.Table<IContact, number>;

    constructor () {
        super("myDb");
        this.version(1).stores({
            contacts: '++id,first,last'
        });
    }
}

interface IContact {
    id?: number,
    first: string,
    last: string
}

// インスタンス化する
var db = new MyDatabase('myDb');

// 開く
db.open().catch(err => {
    console.error(`Open failed: ${err.stack}`);
});

```
これだけ。Typingsはパッケージと共に配布されている。Dexieの型定義を追加するのにtsdまたはtypingsを使用**してはならない**。それらはライブラリにバンドルされており、package.jsonの`typings`プロパティで指定されている。

[Dexie Typescript チュートリアル](Typescript)も参照されたい。

### 次のステップ

#### [アーキテクチャ概要](Design)

または

#### [サンプルを見る](Samples)

または

#### [既存のDBをDexieに移行する](Migrating-existing-DB-to-Dexie)

または

#### [チュートリアルに戻る](Tutorial)
