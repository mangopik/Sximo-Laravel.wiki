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
		
		"detail" 		: "1 = show , 0 = Hide",
		"field"			: "fieldname",
		"alias"			: "table source of this field ",
		"label"			: "label / caption ",
		"view"			: " 1 = show , 0 = Hide ",
		"sortable"		: "1 = allowed to sort , 0 = Not allowed to sort ",
		"search"		: "1 = searchable , 0 = Not searchable ",
		"download"		: "label / caption ",
		"conn"		: [ {
						"valid"	: " 1 = active , 0 = Not active",
						"db"	: " lookup to table name ",
						"key"	: " lookup relation to  field ",
						"display"	: "Field to display ",

					} ],
		"attribute"	: 	[

							"hyperlink" : 
							{
								"active"	: "1 = field are active as link , 0 = no active ",
								"link"		: " link href ",
								"target"	: " target open ",
								"html"		: " additional attribute ",

							},
							"image" : 
							{
								"active"	: "1 = field are active as link , 0 = no active ",
								"path"		: " path to file ",
								"size_x"	: " dimension width ",
								"size_y"	: " dimension height",

							},

						]		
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


