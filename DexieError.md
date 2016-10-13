*since v.1.3.3*

```js
class DexieError extends Error {}
```
Acts as the base class for exceptions that can be returned in rejected Dexie promises.

### Inheritance Hierarchy

* [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
  * [SyntaxError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SyntaxError)
  * [TypeError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError)
  * Dexie.DexieError
    * [Dexie.ModifyError](Dexie.ModifyError)
    * [Dexie.BulkError](Dexie.BulkError)
    * [Dexie.OpenFailedError](Dexie.OpenFailedError)
    * [Dexie.VersionChangeError](Dexie.VersionChangeError)
    * [Dexie.SchemaError](Dexie.SchemaError)
    * [Dexie.UpgradeError](Dexie.UpgradeError)
    * [Dexie.InvalidTableError](Dexie.InvalidTableError)
    * [Dexie.MissingAPIError](Dexie.MissingAPIError)
    * [Dexie.NoSuchDatabaseError](Dexie.NoSuchDatabaseError)
    * [Dexie.InvalidArgumentError](Dexie.InvalidArgumentError)
    * [Dexie.SubTransactionError](Dexie.SubTransactionError)
    * [Dexie.UnsupportedError](Dexie.UnsupportedError)
    * [Dexie.InternalError](Dexie.InternalError)
    * [Dexie.DatabaseClosedError](Dexie.DatabaseClosedError)
    * [Dexie.IncompatiblePromiseError](Dexie.IncompatiblePromiseError)
    * [Dexie.UnknownError](Dexie.UnknownError)
    * [Dexie.ConstraintError](Dexie.ConstraintError)
    * [Dexie.DataError](Dexie.DataError)
    * [Dexie.TransactionInactiveError](Dexie.TransactionInactiveError)
    * [Dexie.ReadOnlyError](Dexie.ReadOnlyError)
    * [Dexie.VersionError](Dexie.VersionError)
    * [Dexie.NotFoundError](Dexie.NotFoundError)
    * [Dexie.InvalidStateError](Dexie.InvalidStateError)
    * [Dexie.InvalidAccessError](Dexie.InvalidAccessError)
    * [Dexie.AbortError](Dexie.AbortError)
    * [Dexie.TimeoutError](Dexie.TimeoutError)
    * [Dexie.QuotaExceededError](Dexie.QuotaExceededError)
    * [Dexie.DataCloneError](Dexie.DataClonError)

### Sample

```js
doSomeDatabaseWork().then(function(){
    //
    // Success
    //
}).catch(Dexie.ModifyError, function (e) {
    //
    // Failed with ModifyError. Check out e.failures
    //
    console.error ("ModifyError occurred: " + e.failures.length + " failures"); +
}).catch(Dexie.DexieError, function (e) {
    //
    // Any other Dexie related error occurred
    //
    console.error ("Error: " + e.message);
}).catch(function (e) {
    //
    // Other error such as a string was thrown
    //
    console.error ("Other unknown error catched: " + e);
});
```

### Sample (ES6)

```js
Dexie.spawn(function*(){
    try {
        yield doSomeDatabaseWork();
    } catch (e) {
        if (e instanceof Dexie.ModifyError) {
            // Failed with ModifyError. Check out e.failures
            console.error ("ModifyError occurred: " + e.failures.length +
             " failures and " + e.successCount + " successful operations");
        } else if (e instanceof Dexie.DexieError) {
            // Any other Dexie related error occurred
            console.error ("Error: " + e.message);
        } else {
            // Other error such as a string was thrown
            console.error (e);
        }
    }
});

```
### Sample: switch(error.name)
```js
doSomeDatabaseWork().then(function(){
    // Success
}).catch(function (error) {
    switch (error.name) {
        case "UpgradeError": // or case Dexie.errnames.Upgrade: ...
            console.error ("Upgrade error");
            break;
        case "ModifyError": // or case Dexie.errnames.Modify: ...
            console.error ("Modify error");
            break;
        case ...

        default:
            console.error ("error: " + e);
    }
});
```
### Properties

<table>
<tr><td width="200">name: string</td><td>Name of the error</tr>
<tr><td>message: string</td><td>Detailed message</td></tr>
<tr><td>inner?: any</td><td>Inner exception instance (if any)</td></tr>
<tr><td>stack?: string</td><td>Can be present if the error was thown. If signaled, there wont be any call stack.</td></tr>
</table>

### Catching Errors Affect Transaction

If explicitely catching an error, the ongoing transaction will NOT abort. If that is not your desire, for example if you are just catching the error for logging purpose, you should rethrow the error after logging it.

The catch effect also applies when using yield or async / await and a standard try..catch.

### Sample of rethrowing error
```js

db.transaction('rw', db.friends, function() {
    db.friends.add({id: 1, name: "Orvar", age: 3}).catch(function (e) {
        console.error ("Could not add Orvar");
        throw e; // Rethrowing so that transaction is indeed aborted.
    });
});

// Or with yield
db.transaction('rw', db.friends, function*() {
    try {
        yield db.friends.add({id: 1, name: "Orvar", age: 3});
    } catch (e) {
        console.error ("Could not add Orvar");
        throw e; // Rethrowing so that transaction is indeed aborted.
    });
});
```