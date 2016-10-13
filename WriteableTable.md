The WriteableTable class represents an IDBObjectStore opened from an "rw" transaction or retrieved from [Dexie.table()](Dexie.table())

### Inheritance Hierarchy

* [Table](Table)
  * WriteableTable

### Properties

#### [name](Table.name)
The name of the object store represented by this Table instance.

#### [schema](Table.schema)
The table schema of this object store.

### Methods

#### [add()](WriteableTable.add())
Insert an object into store.

#### [update()](WriteableTable.update())
Apply given changes to an existing object.

#### [put()](WriteableTable.put())
Replace or insert object.

#### [delete()](WriteableTable.delete())
Delete an object from store.

#### [bulkAdd()](WriteableTable.bulkAdd())
Same as add() but takes array arguments and is optimized for adding a large number of objects.

#### [bulkPut()](WriteableTable.bulkPut())
Same as put() but takes array arguments and is optimized for putting a large number of objects.

#### [bulkDelete()](WriteableTable.bulkDelete())
Same as delete() but takes and array of keys and is optimized for deleting a large number of objects.

#### [clear()](WriteableTable.clear())
Clear all objects in store.

### Methods derived from [Table](Table)

#### [get()](Table.get())
Retrieve object by primary key.

#### [where()](Table.where())
Retrieve objects using a query.

#### [filter()](Table.filter())
Apply javascript filter on all items in the object store

#### [count()](Table.count())
Count all objects.

#### [offset()](Table.offset())
Return a Collection ordered by primary key, where the first N items in the table are ignored.

#### [limit()](Table.limit())
Return a Collection ordered by primary key, limited to N items.

#### [each()](Table.each())
Iterate all objects in store.

#### [toArray()](Table.toArray())
Get an array containing all objects in store.

#### [toCollection()](Table.toCollection())
Get a [Collection](WriteableCollection) containing all objects in store.

#### [orderBy()](Table.orderBy())
Returns a Collection instance ordered by given index.

#### [reverse()](Table.reverse())
Returns a Collection instance with reversed order of the primary key.

#### [mapToClass()](Table.mapToClass())
Map this table to javascript constructor function.

#### [defineClass()](Table.defineClass())
Define a javascript constructor function and map to this table.
