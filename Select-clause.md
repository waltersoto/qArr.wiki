# qA().select()

The select cluase produces a copy of the array and specifies type of each returned element; it can transform each element in the collection.

Ex.

```js
var accounts = [{ id:1, email:'email1@email.com' }, { id:2, email:'email2@email.com' }, { id:3, email:'email3@email.com' }];

var ids = qAr(accounts).select(function(x){ return x.id; }).toArray();

//ids will be transformed to [1,2,3]

```