to formating rows value from database and displaying in table grid columns can be done using `format()` methods
`Crud Engine` have several default formatter 
* Link
* Image
* Lookup
* option
* function

***

### Link
```
$CrudEngine->table('empoyees)
           ->format(['email'=>'link|mailto'])
           ->render();
```

***

### Image
```
$CrudEngine->table('empoyees)
           ->format(['photos'=>'upload|path.to.upload'])
           ->render();
```

***

### Lookup
```
$CrudEngine->table('empoyees)
           ->format(['reportsTo'=>'lookup|employees:employeeNumber:firstName-lastName'])
           ->render();
```

***

### Option
```
$CrudEngine->table('empoyees)
           ->format(['reportsTo'=>'lookup|employees:employeeNumber:firstName-lastName'])
           ->render();
```

***

### Function
```
$CrudEngine->table('empoyees)
           ->format(['reportsTo'=>'lookup|employees:employeeNumber:firstName-lastName'])
           ->render();
```