```php
$GraphicMailApi->setPassword($password);
```

Input | ? | Notes
------|---|------
$password | required | The GraphicMail API password

### Description

Set the password to use when calling the API.

### Returns

`true` on success.

### Exceptions

Will throw an exception if input is not a string.

### Notes

Password can also be set with 
[__construct()](https://github.com/prcd/php-class-GraphicMailApi/wiki/__construct())
and
[setUserPass()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setUserPass()).