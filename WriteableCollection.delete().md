Deletes all objects in the query.

### Syntax

    collection.delete()

### Return Value

[Promise](Promise) where result is the Number of deleted records. 

### Error Handling
If any object fails to be deleted or an exception occur in a callback function, entire operation will fail and transaction will be aborted.

If you catch the returned Promise, transaction will not abort, and you recieve a [Dexie.MultiModifyError](Dexie.MultiModifyError) error object containing the following properties:

<table>
<tr><td>failures</td><td>Array of Error objects of all errors that have occurred</td></tr>
<tr><td>failedKeys</td><td>Array of the keys of the failed deletions. This array will have the same order as failures so that failures[i] will always represent the failure of failedKeys[i]</td></tr>
<tr><td>successCount</td><td>Number of successful deletions made.</td></tr>
</table>

If you do NOT catch the returned Promise, and an error occur, the transaction will be aborted.

If you want to log the error but still abort the transaction, you must encapsulate the operation in a transaction() block and catch the transaction instead. It is also possible to catch the operation and call transaction.abort() in the catch() clause.

### Sample

```js
db.orders
    .where("state").anyOf("finished", "discarded")
    .or("date").below("2014-02-01")
    .delete()
    .then(function (deleteCount) {
        console.log( "Deleted " + deleteCount + " objects");
    });
```

With yield (Supported since 2015 by Chrome, Firefox, Opera and Edge):

```js
db.transaction('rw', db.orders, function* () {
    var deleteCount = yield db.orders
        .where("state").anyOf("finished", "discarded")
        .or("date").below("2014-02-01")
        .delete();

    console.log ("Successfully deleted " + deleteCount + " items");

}).catch (e => {
    console.error (e);
});

```

### Remarks

WriteableCollection.delete() is equivalent to:

    WriteableCollection.modify(function () {delete this.value;});

..but since version 1.3.6, WriteableCollection.delete() is much faster whan deleting using WritebaleCollection.modify().
