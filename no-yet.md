### sub queries
```javascript
 {
   action:"findMany",
   collection:"test", 
   match:{
       name:{sub:{op:"$in", action:"findMany", collection:"users",match:{name:"adam"}}},
       age:{sub:{op:"$in", action:"findMany", collection:"users", match:{age:18}}}
   },
}
```