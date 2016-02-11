```php
$GraphicMailApi->setUsername($username);
```

Input | ? | Notes
------|---|------
$username | required | The GraphicMail API username

### Description

Set the username to use when calling the API.

### Returns

`true` on success.

### Exceptions

Will throw an exception if input is not a string.

### Notes

Username can also be set with 
[__construct()](https://github.com/prcd/php-class-GraphicMailApi/wiki/__construct())
and
[setUserPass()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setUserPass()).