# where() clause

It is used to retrieve a subset of elements in an array filtered by the criteria in the where clause.

Ex.

```js
var list = [1,2,3,4,5,6,7,8,9];

var evenList = qA(list).where(function(x){ return x % 2 == 0; }).toArray();
```

