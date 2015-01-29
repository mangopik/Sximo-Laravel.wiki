Get all configuration info for building CRUD function . this is only available for module created via **Code Builder** 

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
	config: all field table name and fields form name   
}
```

Get table setting 
```php
$this->info['config']['grid']
```
Get Form setting 
```php
$this->info['config']['forms']
```


