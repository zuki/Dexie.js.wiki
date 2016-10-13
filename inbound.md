A primary key is considered inbound if it's included in the stored objects.

#### Examples of inbound primary key

```js
db.version(1).stores({
    friends: "id"
});
```

```js
db.version(1).stores({
    friends: "id,name"
});
```

```js
db.version(1).stores({
    friends: "++id,name"
});
```


#### Example of non-inbound primary key

```js
db.version(1).stores({
    friends: ""
});
```

```js
db.version(1).stores({
    friends: ",name"
});
```

```js
db.version(1).stores({
    friends: "++,name"
});
```
