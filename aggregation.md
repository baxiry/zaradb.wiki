we will appely aggregation on this data:
 
```javascript
{ 
  collection: "products",
  action: "insertMany",
  data: [
	{ "item" : "Americanos", "price" : 5, "size": "Short", "quantity" : 22 },
	{ "item" : "Cappuccino", "price" : 6, "size": "Short","quantity" : 12 },
	{ "item" : "Lattes", "price" : 15, "size": "Grande","quantity" : 25 },
	{ "item" : "Mochas", "price" : 25,"size": "Tall", "quantity" : 11 },
	{ "item" : "Americanos", "price" : 10, "size": "Grande","quantity" : 12 },
	{ "item" : "Cappuccino", "price" : 7, "size": "Tall","quantity" : 20},
	{ "item" : "Lattes", "price" : 25,"size": "Tall", "quantity" : 30 },
	{ "item" : "Americanos", "price" : 10, "size": "Grande","quantity" },
	{ "item" : "Cappuccino", "price" : 10, "size": "Grande","quantity" },
	{ "item" : "Americanos", "price" : 8, "size": "Tall","quantity" }
  ]
}
```
####  `$min` `$max` `$count` `$avg` `$sum` examples:
```js
{
  collection: "products",
  action: "aggregate",  
  group: {
      _id: 'item',
      averageAmount: { $avg: 'quantity'},
    },
}

{
  collection: "products",
  action: "aggregate",  
  group: {
      _id: 'name',
      averageAmount: { $avg: { $multiply: ['quantity', 'price']}},
    },
}

