# Query an array

qArray.js facilitates item selection from an array in JavaScript by using "Linq" like methods.

**Note:** To access qArray you have to use the qA() function and to select the result of an operation you have to invoke the ". toArray()" method.

Example:

`
<script src="Scripts/smalljs.js"></script>
<script src="Scripts/qArray.js"></script>
<script type="text/javascript">

    SmallJS.ready(function () {

        var users = [{ firstName: 'Joe', lastName: 'Flacco', age: 29 }, 
                     { firstName: 'George', lastName: 'Costanza', age: 40 },
                     { firstName: 'Leo', lastName: 'Messi', age: 27 },
                     { firstName: 'Willie', lastName: 'Nelson', age: 81 }];

        var younger = qA(users).where(function (o) { return o.age < 30; }).toArray();

        qA(younger).forEach(function (o) {

            Sj('y').appendText(o.firstName + ' ' + o.lastName)
                   .appendText('<br />');

        });

    });

</script>
 
<div id="y"></div>
`