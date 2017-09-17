In real web application , displaying columns table will have more option on how to display and what to display .

### Displaying all columns
to display all columns , its simple without have to add additional line code
```
$CrudEngine->table('employees')
           ->render();
```
Above line code will automatic displaying all columns as in database table

### Displaying selected columns
to display only spesific columns  , its can be done by add additional `display()` method as line code as bellow
```
$CrudEngine->table('employees')
           ->display('firstName,lastName,email,officeCode')
           ->render();
```
### Remove columns
to remove spesific columns  , its can be done by add additional `unset()` line code as bellow
```
$CrudEngine->table('employees')
           ->unset('officeCode,photos')
           ->render();
```

### Display View Detail columns
Sometime you need to display more columns on view details . it can be done using `display_view()` method as line code below
```
$CrudEngine->table('employees')
           ->display_view('firstName,lastName,email,officeCode,reportsTo,photos')
           ->render();
     