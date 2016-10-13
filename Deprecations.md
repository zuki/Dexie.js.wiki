## [Dexie.on.error / db.on('error')](Dexie.on.error)
Deprecated since v1.5.0

Obsolete since: v2.0.0

Reason: This event gave the false impression that it would trigger on any error, but ordinary errors such as application exceptions would slip away unless they happened within a transaction. It is always better to subscribe to ['unhandledrejection'](unhandledrejection-event) so that not any promise of any kind can slip away unnoticed.

Workaround: Subscribe to the [unhandledrejection event](unhandledrejection-event) instead. This is the standard way of catching unhandled native promise rejections as well.

## [Promise.on.error](Promise.on.error)
Deprecated since v1.5.0

Obsolete since: v2.0.0

Reason: There is now a standardized event for this, called 'unhandledrejection', see https://developer.mozilla.org/en-US/docs/Web/API/WindowEventHandlers/onunhandledrejection. From Dexie v1.5.0 and forth, use window.addEventListener('unhandledrejection', callback) instead.

Workaround: Subscribe to the [unhandledrejection event](unhandledrejection-event) instead. This is the standard way of catching unhandled native promise rejections as well.

## Transaction.error (callback)
Deprecated since v1.5.0

Obsolete since: v2.0.0

Reason: It's just a rarely used sugar for trans.on('error', callback). Was never documented on wiki and has never been used in any sample or unit test.

Workaround: Use [trans.on('error', callback)](Transaction.on.error)

## Transaction.complete (callback)
Deprecated since Dexie v1.5

Obsolete since: v2.0.0

Reason: It's just a rarely used sugar for trans.on('complete', callback). Was never documented on wiki and has never been used in any sample or unit test.

Workaround: Use [trans.on('complete', callback)](Transaction.on.complete)

## [Transaction.table (tableName)](Transaction.table())
Deprecated since v1.5.0

Will go obsolete in: v3.0.0

Reason: Returned table is no longer bound to given transaction. As of Dexie 1.4, there are only a single Table
instance per ObjectStore in the database. 

Workaround: Use [db.table()](Dexie.table()) instead the same way you would have used trans.table(). It might seem unsafe to pick the table from the global db instance when you really wanted to access the transaction, but dexie keeps track of the currently ongoing transaction by using its own [zone system](Promise.PSD). Multiple transaction can still execute in parallell and you'll still be able to access your specific transaction in each zone.

## Transaction.[tableName]
Deprecated since v1.5.0

Will go obsolete in: v3.0.0

Reason: Tables are no longer bound to given transaction.

Workaround: Use db.[tableName] instead. 

Before:
```js
db.version(x).upgrade (function (trans) {
    trans.friends.toCollection().modify({upgraded: true});
});
```

After:
```js
db.version(x).upgrade (function () {
    db.friends.toCollection().modify({upgraded: true});
});
```

*It might seem unsafe to pick the table from the global db instance when you really wanted to access the transaction, but dexie keeps track of the currently ongoing transaction by using its own [zone system](Promise.PSD). Multiple transaction can still execute in parallell and you'll still be able to access your specific transaction in each zone.*

## [Transaction.tables](https://github.com/dfahlander/Dexie.js/wiki/Transaction#tables--object)
Deprecated since v1.5.0

Will go obsolete in: v3.0.0

Reason: Collection of tables are no longer bound to given transaction. It might seem unsafe to pick the table from the global db instance when you really wanted to access the transaction, but dexie keeps track of the currently ongoing transaction by using its own [zone system](Promise.PSD). Multiple transaction can still execute in parallell and you'll still be able to access your specific transaction in each zone.

Workaround: See code snipped below:

```js
trans.storeNames.map(name => db.table(name))
```

Note: The workaround returns Array<WriteablTable> whilst Transaction.tables property contained a map between
table names and instances.

