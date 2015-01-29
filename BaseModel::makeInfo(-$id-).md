get all configuration info for building CRUD function .

**usage**
```php
$this->info = $this->model->makeInfo( 'module_name');
```

**Output**

The result will contain array info 
```php
{
	id :  Module ID
	title : Title of module 
	note : module note
	table : primary database table uses for crud transaction 
	key : primary key table
	field : all field table name  
}
```


