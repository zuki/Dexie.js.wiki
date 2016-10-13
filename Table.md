The Table class represents an IDBObjectStore.

### Inheritance Hierarchy

* Table
  * [WriteableTable](WriteableTable)

### Properties

#### [name](Table.name)
The name of the object store represented by this Table instance.

#### [schema](Table.schema)
The table schema of this object store.

### Events

#### [hook('creating')](Table.hook('creating'))
Atomic CRUD hook called when object is about to be created in db.

#### [hook('reading')](Table.hook('reading'))
Atomic CRUD hook called when object has been read from db and is about to be delivered to caller.

#### [hook('updating')](Table.hook('updating'))
Atomic CRUD hook called when object is about to be modified in db.

#### [hook('deleting')](Table.hook('deleting'))
Atomic CRUD hook called when object is about to be deleted from db.

### Methods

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
Get a [Collection](Collection) containing all objects in store.

#### [orderBy()](Table.orderBy())
Returns a Collection instance ordered by given index.

#### [reverse()](Table.reverse())
Returns a Collection instance with reversed order of the primary key.

#### [mapToClass()](Table.mapToClass())
Map this table to javascript constructor function.

#### [defineClass()](Table.defineClass())
Define a javascript constructor function and map to this table.

### See Also
#### [Collection](Collection)

#### [WriteableTable](WriteableTable)