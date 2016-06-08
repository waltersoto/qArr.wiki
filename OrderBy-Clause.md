# qA().orderBy()

The orderby clause will produce an array sorted according to the default comparer for the type being sorted.

Ex.
```js
 var list = [{ id: 3, name: 'name3' },
                        { id: 1, name: 'name1' },
                        { id: 2, name: 'name2' }];


 qA(list).orderBy(function (x) {
              return x.id;
          }).forEach(function (x) {
              console.log(x.name);
          });
```
