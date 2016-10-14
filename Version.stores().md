### 文法

    version.stores(schemaDefinition);

### パラメタ
<table>
<tr><td width=200>schemaDefinition : Object</td><td>オブジェクト。ここで、各キーはオブジェクトストアの名前を、各値はスキーマを表す。</td></tr>
</table>

### 返り値

[Version](Version)

### 記述
このバージョンで追加、変更、削除するテーブルを指定する。引数schemaDefinitionの各キーはテーブル名を、各値はまず主キーを、次いで索引化する一連のプロパティを表す。SQLとは異なり、すべてのプロパティを指定する必要はなく、インデックス化するものだけで良い。

Dexieのバージョニング機構を使ってテーブルを追加、変更、削除する方法を説明した[データベースのバージョニング](Design#データベースのバージョニング)を参照されたい。

### スキーマ文法

<table>
<tr><td>++</td><td>自動採番の主キー</td></tr>
<tr><td>&amp;</td><td>ユニークインデックス</td></tr>
<tr><td>*</td><td>複数値インデックス</td></tr>
<tr><td>[A+B]</td><td>複合インデックス/主キー</td></tr>
</table>

*詳細: 主キーは暗黙的にユニークとみなされる*

### 詳細なスキーマ文法

スキーマ定義文字列の最初のエントリは常に主キーを表す。

<table>
<tr><td colspan="3"><i><b>主キーの文法</b></i></td></tr>
<tr><td>++keyPath</td><td>自動採番の主キー</td><td>主キーは自動採番されることを意味する。主キーは常にユニークでなければならない。</td></tr>
<tr><td>++</td><td>隠し自動採番主キー</td><td>主キーは自動採番されるが、オブジェクト上では見ることはできないことを意味する。</td></tr>
<tr><td>keyPath</td><td>自動採番しない主キー</td><td>主キーはどんな型でもよいが、自分で指定しなければならないことを意味する。</td></tr>
<tr><td><i>(空欄)</i></td><td>隠し主キー</td><td>最初のエントリーを空欄にすることは、主キーは隠され、自動採番されないことを意味する。</td></tr>
<tr><td colspan="3"><i><b>インデックスの文法</b></i></td></tr>
<tr><td>keyPath</td><td></td><td>keyPathはインデックス化されることを意味する。</td></tr>
<tr><td>&amp;keyPath</td><td>ユニーク</td><td>keyPathはインデックス化され、キーはユニークでなければならないことを意味する。</td></tr>
<tr><td>*keyPath</td><td>複数値</td><td>キーが配列の場合は、各配列値がオブジェクトのキーだとみなされることを意味する。</td></tr>
<tr><td>[keyPath1+keyPath2]</td><td>複合</td><td>keyPath1とkeyPath2の複合インデックスを定義する。</td></tr>
</table>

_注: keyPathはプロパティ名を、ドット区切りのパスはネスト化プロパティを表す。_

### 例

```js
var db = new Dexie('MyDatabase');
db.version(1).stores({
    friends: '++id,name,shoeSize', // 主キーは自動採番 (++id)
    pets: 'id, name, kind',        // 主キーは自動採番されない (id)
    cars: '++, name',              // 主キーは自動採番だが、外からは見えない
    enemies: ',name,*weaknesses',  // 主キーは外から見えず、自動採番もされない
                                   // 'weaknesses' はキーの配列を含む (*)
    users: 'meta.ssn, addr.city',  // ドット区切りのkeypathはネスとかプロパティを表す
    people: '[name+ssn], &ssn'     // 複合主キー。ユニークインデックスのssn
});
```

### 詳細例

次の例は所定のバージョンのスキーマを定義する方法を示す。

```js
var db = new Dexie("FriendsAndPetsDatabase");
db.version(1).stores({
    users: "++id, name, &username, *email, address.city",
    relations: "++, userId1, userId2, [userId1+userId2], relation"
});
db.open().catch(function (e) {
    console.error("Open failed: " + e.stack);
}

db.transaction('rw', db.users, function () {

    db.users.add({
        name: "Zlatan",
        username: "ibra",
        email: [
            "zlatan@ibrahimovic.se",
            "zlatan.ibrahimovic@gmail.com"
        ],
        address: {
            city: "Malmö",
            country: "Sweden"
        }
    });

    db.users.where("email").startsWith("zlatan")
        .or("address.city").anyOf (["Malmö", "Stockholm", "Barcelona"])
        .each(function (user) {
            console.log("Found user: " + user.name);
        });

}).catch (function (e) {
    console.error(e.stack);
});
```

### 詳細例の説明

* テーブル "users" は以下を持つ:
  * **id**という名の児童採番の主キー
  * 任意の型の**name**プロパティのインデックス
  * **username**プロパティのユニークインデックス
  * **email**プロパティの_マルチ_インデックス。これはインデックスには複数のemailの登録を許すこと、各emailをインデックス化し、単一のuserオブジェクトを検索する事ができることを意味する。_注意! この機能はIEではサポートされない。_
  * ネスト化プロパティ'address.city'のインデックス
* テーブル "relations" は「外部から見える」主キーを持たない（ただし、内部的には自動採番される主キーを持っている）
* テーブル "relations" はプロパティ **userId1**、**userId2**、**relation**のインデックスを持つ。
* テーブル "relations" はプロパティ **userId1 と userId2 を合わせた**複合インデックスを持つ。_注意! この機能はIEではサポートされない。_

これらのインデックスを使って行えるクエリーの例:

* `db.users.get(2)` - idが2のユーザが得られる
* `db.users.where('name').startsWithIgnoreCase('da')` - namaeが"da"で始まるすべてのユーザが得られる
* `db.users.where('username').equals('usrname').first()` - usernameが"usename"のユーザが得られる
* `db.users.where('email').startsWith('david@').distinct()` - emailのどれかが'david@'で始まるユーザが得られる
* `db.users.where('address.city').equalsIgnoreCase('malmö')` - Malmöに住んでいるすべてのユーザが得られる
* `db.relations.where('userId1').equals(2)` - idが2ユーザが他のユーザに対して持つすべての関係が得られる
* `db.relations.where('relation').anyOf('wife', 'husband', 'son', 'daughter')` - すべての家族関係が得られる
* `db.relations.where('userId1').equals(2).or('userId2').equals(2)` - idが2のユーザが他のユーザに対して持つ、あるいは他のユーザがidが2のユーザに対して持つすべての関係が得られる
* `db.relations.where('[userId1+userId2]').equals([2,3])` - ユーザ2がユーザ3に対して持つすべての関係が得られる
* `db.relations.where('[userId1+userId2]').equals([2,3]).or('[userId1+userId2]').equals([3,2])` - ユーザ2がユーザ3に対して持つ、あるいはユーザ3がユーザ2に対して持つすべての関係が得られるw
