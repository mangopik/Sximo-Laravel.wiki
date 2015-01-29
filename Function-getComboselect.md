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





