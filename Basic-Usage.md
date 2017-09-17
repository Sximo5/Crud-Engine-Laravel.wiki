### Initialize CrudEngine Class
At the begining line code you need to call CrudEngine class in your controller , it can be done by line code as bellow
```
$crudEngine = new CrudEngine();
```

### Retrieving All Rows From A Table

You may use the `table` method to begin a query. The table method returns a fluent query builder instance for the given table
```
$crudEngine= new CrudEngine();
$crud = $crudEngine->table('yourTableName')->render()
```

#### Example controller

```
<?php namespace App\Http\Controllers;
use Illuminate\Http\Request;
use App\Library\CrudEngine;

class CrudController extends Controller
{
	public function __construct()
	{
           $this->data = array();
        }

	public function index()
	{
           $crudEngine= new CrudEngine();
           $crud = $crudEngine->table('yourTableName')->render()
           
           return view('template',['crud'=>$crud]);
        }

}

```
