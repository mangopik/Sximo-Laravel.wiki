This function/method used for validating post before saving into database . All configuration are can be done via visual editor  at **Form Editor** column required/mandatory . 

**Usage**
```php
$rules = $this->validateForm();
```

**Overide validate post using your own validating **
you can use all validation rules from laravel http://laravel.com/docs/4.2/validation

**Example Usage**
```php
$rules = $this->validateForm();
$rules['fieldname'] = 'required|numeric';
```


