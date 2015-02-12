This function used for quick lookup database table, usually used for dropdown select . the function only able accesed via ajax request and available for all controllers .

**Usage**
```html
http://yourapp/yourmodule/comboselect?filter=table|key|fieldtodisplay
```
Filter are separated by (|) mark and have 3 arguments 
```php
table|primarykeyfield|fieldtodisplay
```

**Option**

You can make conditional query by adding get limit parameter
```html
http://yourapp/yourmodule/comboselect?filter=table|key|fieldtodisplay&limit=WHERE:status:=:active
```
limit are separating by (:) mark and have 4 arguments
```php
statment:field:operator:value
```


###Example Usage
```html
<select name="groups" id="group_id"></select> 

$(document).ready(function() { 
	$("#group_id").jCombo("{{ URL::to('users/comboselect?filter=tb_groups:group_id:name')}}",
	{  selected_value : '' });	 
});
```

For complete documentation , please refference to [https://github.com/cardeol/jCombo](https://github.com/cardeol/jCombo)


Not work limit.
In Basemodel method getComboselect( $params , $nested = array()) 
params $nested not used!

