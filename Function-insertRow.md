This function used for insert or update data into database . 

**Usage**
```php
$this->model->insertRow( array() , id );
```

params
* $data = array();
* $id = primarykey values . if they empty then insert new row , if exists then update current row