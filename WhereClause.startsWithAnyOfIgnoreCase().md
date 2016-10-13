_Since v1.3.0_
### Syntax

    table.where(indexOrPrimKey).startsWithAnyOfIgnoreCase(array) or
    table.where(indexOrPrimKey).startsWithAnyOfIgnoreCase(str1, str2, strN, ...)

### Parameters
<table>
<tr><td>indexOrPrimKey: String</td><td>Name of an index or primary key registered in <a href="Version.stores()">Version.stores()</a></td></tr>
<tr><td>array</td><td>Array of prefixes (strings) to look for</td></tr>
<tr><td>str1, str2, strN</td><td>Prefixes (strings) to look for</td></tr>
</table>

### Return Value

[Collection](Collection) or [WriteableCollection](WriteableCollection) depending on table type

### Remarks

Searches given index for given prefixes, ignoring case differences.

### Sample

```js
// Define DB
var db = new Dexie("friendsDB");
db.version(1).stores({
    friends: '++id,fistName,lastName'
});

// Add some values
db.friends.bulkAdd([{
    firstName: "Foo",
    lastName: "Barfly"
},{
    firstName: "Bart",
    lastName: "Foofie"
}]);

// Query values
db.friends.where('lastName').startsWithAnyOfIgnoreCase(['foo','bar'])
  .toArray(function(result) {
      console.log("Found: " + result.lastName);
  });

```