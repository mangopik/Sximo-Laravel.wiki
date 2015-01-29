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

**Get table setting** 
When you done make configuration via visual table editor , then you can grab all setting  
```php
$tables = $this->info['config']['grid']
```
All Result are in array format 
```php
[
	{
		'show'		: "1 = show , 0 = Hide",
		"detail" 	: "1 = show , 0 = Hide",
		"field"		: "fieldname",
		"label"		: "label / caption ",
	},
]
```


**Get Form setting** 
```php
$this->info['config']['forms']
```
All Result are in array format 
```php
[
	{
		'show'		: "1 = show , 0 = Hide",
		"detail" 	: "1 = show , 0 = Hide",
		"field"		: "fieldname",
		"label"		: "label / caption ",
	},
]
```


