Dexieは、それが生のindexedDBで作成されたものであれ、他のindexedDBラッパーで作成されたものであれ、どんなindexedDBデータベースも開くことができる。非常に簡単である。

# 移行の方法

1. Publish [このHTMLページ](https://github.com/dfahlander/Dexie.js/blob/master/samples/open-existing-db/dump-databases.html)をあなたのアプリを置いた同じoriginのどこか（たとえば、 http://locahost:8080/dump-databases.html）で公開する。
2. Chrome か Operaを使って既存のアプリにアクセスする（確実にデータベーすを作成するため）。次に dump-database.html にアクセスし、生成されたコードをコピーしてアプリに追加する。

これだけだ。以後、Dexieを使うことができ、お好みであれば生のindexedDBコードや他のラッパーも使用することができる。

*注: Dexieは10で割ったバージョン番号を使用する。何も心配はいらない。そういうものだ。[説明はここにある](https://github.com/dfahlander/Dexie.js/issues/59)*


# 何を見ることになるか

ログウィンドウに既存のデータベーススキーマがDexieフォーマットで表示される。Dexieで実行できるように、それを既存のアプリのコードにコピー＆ペーストする。次のような感じだ。

```
Dumping Databases
=================
var db = new Dexie('tasks');
db.version(0.2).stores({
    tasks: 'id,description,date,done',
    notes: '++id,taskId,note'
});

Finished dumping databases
==========================

```
このコードをアプリにコピーし、Dexieを使って既存のデータベースを検索してみて欲しい。

# 逆移行

後でDexieを使わないと決めた場合、いつでも戻すことが可能である。また、一部のコードでDexieを使い、別の部分では生のindexedDB APIを使うことも可能である。

逆移行する際には、例の[バージョンを10倍する](https://github.com/dfahlander/Dexie.js/issues/59)ことに注意すること。Dexieでversion(2)である場合は、生のデータベースではバージョン20になる。それは知っている限り問題にはならないはずである。

幸せな移行を!

#### [チュートリアルに戻る](Tutorial)
