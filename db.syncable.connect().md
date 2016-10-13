### Syntax

    db.syncable.connect (protocol, url, options);

### Parameters

<table>
<tr><td width=200>protocol : String</td><td>Name of protocol. An Implementation of [ISyncProtocol](Dexie.Syncable.ISyncProtocol) must have been registered using [Dexie.Syncable.registerProtocol()](Dexie.Syncable.registerProtocol())</td></tr>
<tr><td>url : String</td><td>URL to connect to</td></tr>
<tr><td>options : Object</td><td>Options that the registered protocol can handle. Options are specific to each ISyncProtocol implementation</td></tr>
</table>

### Return Value

[Promise](Promise)

### Description

Connect to given URL using given protocol and options. Returned Promise will resolve when [sync-protocol](Dexie.Syncable.ISyncProtocol) has called its [onSuccess()](Dexie.Syncable.ISyncProtocol#onsuccess--function-continuation) callback. If [sync-protocol](Dexie.Syncable.ISyncProtocol) calls [onError()](Dexie.Syncable.ISyncProtocol#onerror--error-again), the returned promise will reject but the underlying framework may continue to try connecting in the background. If you want to stop this, call [db.syncable.disconnect (url)](db.syncable.disconnect()) in your catch clause.

Once connected, you will never have to call connect() again. Not even after a reboot. The framework will keep in sync forever with this node until a call to disconnect(), delete() happens, or if an irrepairable error occur on the node (not network down, but a fatal error).

The very first time that connect() is called upon an URL, the framework will start syncing the entire indexedDB database towards the sync protocol implementation. If this is not desired, supply option `{initialUpload: false}` in your connect call (requires Dexie version 1.3.0, not yet released).

Calling connect() when the node is already connected, will not generate any sync operation but result in an immediate resolve of returned Promise.



