This function used for insert or update data into database . 

**Usage**
```php
$data = array(
'FirstName'=>'Mario',
'LastName' =>'Teguh'
);
$this->model->insertRow( $data , 1 );
```

params
* $data = array();
* $id = primarykey values . if they empty then insert new row , if exists then update current row
