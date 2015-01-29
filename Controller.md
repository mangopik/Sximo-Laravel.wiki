Controller Class structure 

```php
<?php
class YourmoduleController extends BaseController {

	
	public function __construct() {
		parent::__construct();

				
	} 

	
	public function getIndex()
	{
		// displaying data 
	}		
	

	function getAdd( $id = null)
	{
		// edit or add new row
			
	}
	
	function getShow( $id = null)
	{
		// view detail selection row
	}	
	
	function postSave( $id =0)
	{
		// save or update current row
	}
	
	public function postDestroy()
	{
		// removew current row	
	}
			
		
}

```