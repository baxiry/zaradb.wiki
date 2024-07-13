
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
    { name: "jalal", age: 23 },
    { name: "akram", age: 30 },
    { name: "hasna", age: 35 },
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
    name: "adam",
  },
}
```

find objects matching specific conditions:

```javascript
{
  action: "findMany",
  collection: "users",
  match: {
    name: "adam",
    age: { $gt: 12 }, // Greater than 12
  },
}
```

Supported comparison operators:

 `$eq` equal

 `$nq` not equal

 `$lt` less than

 `$gt` greater than

 `$ge` greater than or equal to

 `$le` less than or equal to

find objects matching any value in list:

```javascript
// Number list:
{
  action: "findMany",
  collection: "users",
  match: {
    age: { $in: [12, 23, 34] },
  },
}

// String list:
{
  action: "findMany",
  collection: "users",
  match: {
    name: { $in: ["Hohn", "Zaid"] },
  },
}
```

Select objects that do not match any value in list:

```javascript
// Number list:
{
  action: "findMany",
  collection: "users",
  match: {
    age: { $nin: [12, 23, 34] },
  },
}

// String list:

{
  action: "findMany",
  collection: "users",
  match: {
    name: { $nin: ["akram", "zaid"] },
  },
}
```

find objects matching any conditions by $or operator:

```javascript
{
  action: "findMany",
  collection: "users",
  match: {
    $or: [
      { name: { $eq: "akram" } },
      { age: { $gt: 13 } },
    ],
  },
}
```

find objects that matching all conditions by $and operator:

```javascript
{
  action: "findMany",
  collection: "users",
  match: {
    $and: [
      { name: { $eq: "akram" } },
      { age: { $gt: 13 } },
    ],
  },
}
```

#### Sub Query: 

```javascript
{
  action:"findMany",
  collection:"test",
  match:{age:{$lt:30}},
  subQuery:{
      collection:"users",
      match:{age:{$lt:50}}
  }
}
```
nested more of subqueries

```javascript
{
  action:"findMany",
  collection:"test",
  match:{age:{$lt:30}},
  subQuery:{
      collection:"users",
      match:{age:{$lt:50}},
      subQuery:{
         collection:"emples",
         match:{name:{$c:"a"}},
  }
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
    name: "hosam",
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
    age: 10,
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
