Represents a writeable collection of database objects. Note that it will not contain any objects by itself. Instead, it yields a preparation for how to execute a DB query. A query will be executed when calling methods like [toArray()](Collection.toArray()), [each()](Collection.each()), [eachKey](Collection.eachKey()), [eachUniqueKey()](Collection.eachUniqueKey()), [keys()](Collection.keys()) and [uniqueKeys()](Collection.uniqueKeys()).

### Inheritance Hierarchy

* [Collection](Collection)
  * WriteableCollection

### Construction

WriteableCollection constructor is private. Instances are returned from the [WhereClause](WhereClause) methods and some of the [WriteableTable](WriteableTable) methods.

### Sample

    // Execute a query that makes all "david" get a canonical casing "David":
    db.friends.where("name").equalsIgnoreCase("david").modify({name: "David"});

### Methods

#### [delete()](WriteableCollection.delete())
Delete all objects in the collection

#### [modify()](WriteableCollection.modify())
Modify all objects in the collection with given properties or function.

### Methods derived from [Collection](Collection)

#### [and()](Collection.and())
Add JS based criteria to collection

#### [count()](Collection.count())
Get the number of items in the collection

#### [desc()](Collection.desc())
Sort in descending order

#### [distinct()](Collection.distinct())
Remove duplicates of items with same primary key

#### [each()](Collection.each())
Execute query and call a function for each item

#### [eachKey()](Collection.eachKey())
Execute query on the index or primary key being used and call a function for each key

#### [eachUniqueKey()](Collection.eachUniqueKey())
Execute query on the index or primary key being used and call a function for each unique key

#### [first()](Collection.first())
Get the first item in the collection

#### [keys()](Collection.keys())
Retrieve an array containing all keys of the collection (index or primary key depending on where() clause)

#### [last()](Collection.last())
Get the last item in the collection

#### [limit()](Collection.limit())
Limit the result to given number of items

#### [offset()](Collection.offset())
Ignore N items before given offset and return the rest

#### [or()](Collection.or())
Logical OR operation

#### [reverse()](Collection.reverse())
Reverse the order of items.

#### [sortBy()](Collection.sortBy())
Execute query and get an array with the results sorted by given property

#### [toArray()](Collection.toArray())
Execute query and get an array with the results sorted by the index used in the where() clause

#### [uniqueKeys()](Collection.uniqueKeys())
Retrieve an array containing all unique keys of the collection (index or primary key depending on where() clause)

#### [until()](Collection.until())
Ignores items occurring after given filter returns true.
