This function used for retrieve data detail with spesific id (int) .

**Usage**
```php
$row = $this->model->getRow(1); 
// or
$row = Modulename::getRow(1);
``` 

**Output**
the result is in object format 
```php
{
  "fieldname":"value",
  "fieldname2":"value"
}
or 
$row->fiedname

```