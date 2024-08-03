
## API Documentation

> [!NOTE]
> Zara receives queries in JSON format. However, you can use JavaScript objects through the web interface provided by Zara via: `localhost:1111`

### Insert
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

***Insert many data objects (bulk):***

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
### Find & match
***find objects matching specific conditions:***

```javascript
{
  action: "findMany",
  collection: "users",
  match: {
    name: "adam",
    age: { $gt: 18 }, // Greater than 18
  },
}
```

***Operators works with str & number:***

 `$eq` equal

 `$ne` not equal

 `$lt` less than

 `$gt` greater than

 `$ge` greater than or equal to

 `$le` less than or equal to

***Operators that works with Str only:***

 `$st` starts with

 `$ns` not starts with

 `$en` ends with

 `$nen` not ends with

 `$c` contains

 `$nc` not contain

***Contain Str Operators that works with lists:***

 `$can` str contain any

 `$nca` str not contain any

 `$cal` str contain all

 `$nca` str not contain all

***Start Str Operators that works with lists:***

 `$san` str starts with any

 `$nsa` str not starts with any

 `$ean` str ends with any

 `$nea` str not ends with any

***find objects matching any value in list:***

```javascript
// Number list:
{
  action: "findMany",
  collection: "users",
  match: {
    age: { $in: [12, 23, 34] },
  },
}
```
```javascript
// String list:
{
  action: "findMany",
  collection: "users",
  match: {
    name: { $in: ["Hohn", "Zaid"] },
  },
}
```

***Select objects that do not match any value in list:***
find any object whose age does not match any value in the list.
```javascript
{
  action: "findMany",
  collection: "users",
  match: {
    age: { $nin: [12, 23, 34] },
  },
}
```
find any object whose name does not match any value in the list.
```javascript
{
  action: "findMany",
  collection: "users",
  match: {
    name: { $nin: ["akram", "zaid"] },
  },
}
```

***find objects matching any conditions by `$or` operator:***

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

***find objects that matching all conditions by `$and` operator:***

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

***find one object:***

```javascript
{
  action: "findOne",
  collection: "users",
  match: {
    name: "adam",
  },
}
```

***find objects matching conditions:***

```javascript
{
  action: "findMany",
  collection: "users",
  match: {
    name: "Adam",
  },
}
```

***Order by & reverse result:***

```javascript
{
  action: "findMany",
  collection: "users",
  orderBy:"name",
  reverse:1 // will be change
}
```
### Update

***Update by ID:***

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

***Update one or more documents matching criteria:***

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

### Delete

***Delete the first document matching conditions:***

```javascript
{
  action: "deleteOne",
  collection: "users",
  match: {
    name: "adam",
    age: { $gt: 12 },
  }
}
```