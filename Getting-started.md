Dexie.jsはモジュールとして使用できる。しかし、今はそれは置いておいて最も簡単なセットアップ法を示す。必要なものはテキストエディターとウェブブラウザだけである。

### 手早く始める方法

1. 次のコードをコピーして 'whatever.html' として保存する。

    ```html
    <!doctype html>
    <html>
        <head>
            <!-- Dexie を読み込む -->
            <script src="https://unpkg.com/dexie@latest/dist/dexie.js"></script>

            <script>
                //
                // データベーすを定義する
                //
                var db = new Dexie("friend_database");
                db.version(1).stores({
                    friends: 'name,shoeSize'
                });

                //
                // データベーすをオープンする
                //
                db.open().catch(function (e) {
                    alert ("Open failed: " + e);
                });

                //
                // データを追加する
                //
                db.friends.put({name: "Nicolas", shoeSize: 8}).then (function(){
                    //
                    // データが格納されたら、それを読みこむ
                    //
                    return db.friends.get('Nicolas');
                }).then(function (friend) {
                    //
                    // 結果を表示する
                    //
                    alert ("Nicolas has shoe size " + friend.shoeSize);
                }).catch(function(error) {
                   //
                   // 最後に上のコードブロックの何処かで発生するかもしれない
                   // エラーを補足することを忘れないこと。
                   //
                   alert ("Ooops: " + error);
                });
            </script>
        </head>
    </html>
    ```
2. Open the file in ChromeやOpera、Firefoxで保存したファイルを開く。*IEまたはEdge、Safariでテストする必要がある場合は、必ずファイルをhttpまたはhttpsを通じて提供する。*

3. `Nicolas has shoe size 8`と表示されたアラートボックスが現れるはずである。

4. このフィアルを使って、コードを変更して何がおきるか確認せよ。



### 次のステップ

#### [Dexieをモジュールとして使用する](Consuming-dexie-as-a-module)

または

#### [他の素晴らしいサンプルを見る](Samples)

または

#### [既存のDBをDexieに移行する](Migrating-existing-DB-to-Dexie)

または

#### [チュートリアルに戻る](Tutorial)
