# Query an array

qArray.js facilitates item selection from an array in JavaScript by using "Linq" like methods.

**Note:** To access qArray you have to use the qA() function and to select the result of an operation you have to invoke the ". toArray()" method.

Examples:

**where()** - Filter the result of an array using an anonymous function with a condition.

```javascript
  
        var users = [{ firstName: 'Joe', lastName: 'Flacco', age: 29 }, 
                     { firstName: 'George', lastName: 'Costanza', age: 40 },
                     { firstName: 'Leo', lastName: 'Messi', age: 27 },
                     { firstName: 'Willie', lastName: 'Nelson', age: 81 }];

        var younger = qA(users).where(function (o) { return o.age < 30; }).toArray();

        qA(younger).forEach(function (o) {

            console.log(o.firstName + ' ' + o.lastName);
         
        }); 
 
```

**select()** - Select elements of an array in a new format.
```javascript
     var users = [{ firstName: 'Joe', lastName: 'Flacco', age: 29 },
                         { firstName: 'George', lastName: 'Costanza', age: 40 },
                         { firstName: 'Leo', lastName: 'Messi', age: 27 },
                         { firstName: 'Willie', lastName: 'Nelson', age: 81 }];

            var younger = qA(users).where(function (o) { return o.age < 30; })
                                   .select(function (o) { return o.firstName + ' ' + o.lastName + '('+o.age+')'; })
                                   .toArray();

            qA(younger).forEach(function (o) { 
                console.log(o); 
            });
```
