Every generated modules has they own model .  

### Model Structure

```php
<?php
class Employee extends BaseModel  {
	
	protected $table = 'employee';
	protected $primaryKey = 'EmployeeId';

	public function __construct() {
		parent::__construct();
		
	}

	public static function querySelect(  ){
		
		
		return "  SELECT employee.* FROM employee  ";
	}
	public static function queryWhere(  ){
		
		return " WHERE employee.EmployeeId IS NOT NULL   ";
	}
	
	public static function queryGroup(){
		return "  ";
	}
	

}

```
As you can see , they only have 3 function inside model . This is inheriet class , so all parent class are will automate available in this model class .

Please reffer to BaseModel class list . 