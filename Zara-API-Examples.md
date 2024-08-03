
## API Documentation

> [!NOTE]
> Zara receives queries in JSON format. However, you can use JavaScript objects through the web interface provided by Zara via: `localhost:1111`

#### Insert
insert one object:

```javascript
{
  action: "insert",
  collection: "users",
  data: {
    name: "adam",
    age: 23,
  },
}
```

Insert many data objects (bulk):

```javascript
{
  action: "insertMany",
  collection: "users",
  data: [
    { name: "Jalal", age: 23 },
    { name: "Alex", age: 30 },
    { name: "Adam", age: 35 },
  ],
}
```
#### Find & match

find one object:

```javascript
{
  action: "findOne",
  collection: "users",
  match: {
    name: "adam",
  },
}
```

find objects matching conditions:

```javascript
{
  action: "findMany",
  collection: "users",
  match: {
    name: "Adam",
  },
}
```

Order by & reverse or DISC:

```javascript
{
  action: "findMany",
  collection: "users",
  orderBy:"name",
  reverse:1 // will be change
}
```
#### Update

Update by ID:

```javascript
{
  action: "updateById",
  collection: "users",
  _id: 3,
  data: {
    name: "Alex",
    age: 10,
  },
}
```

Update one or more documents matching criteria:

```javascript
{
  action: "updateOne",
  collection: "users",
  match: { _id: { $gt: 33 } }, // greater than 33
  data: {
    name: "hosam",
    age: 20,
  },
}
```

#### Delete

Delete the first document matching conditions:

```javascript
{
  action: "deleteOne",
  collection: "users",
  match: {
    name: "adam",
    age: { $gt: 12 },
  },
