```php
$GraphicMailApi->setUserPass($username, $password);
```

Input | ? | Notes
------|---|------
$username | required | The GraphicMail API username
$password | required | The GraphicMail API password

### Description

Set the username and password to use when calling the API.

### Returns

`true` on success.

### Exceptions

Will throw an exception if either input is not a string.

### Notes

Username and password can also be set simultaneously with 
[__construct()](https://github.com/prcd/php-class-GraphicMailApi/wiki/__construct()).