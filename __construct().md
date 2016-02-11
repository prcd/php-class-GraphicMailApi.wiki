```php
$GraphicMailApi = new GraphicMailApi($username, $password, $format);
```

Inputs | . | Notes
--- | --- | ---
`$username` | optional | `NULL` or an input as expected by [setUsername()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setUsername())
`$password` | optional | `NULL` or an input as expected by [setPassword()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setPassword())
`$format`   | optional | `NULL` or an input as expected by [setFormat()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setFormat())

## Description

Create a new instance of the GraphicMailApi class.

## Returns

`null`

## Exceptions

Will throw an exception if invalid inputs are submitted.

### Notes

`$username`, `$password` and `$format` can be set independantly using 
[setUsername()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setUsername()),
[setPassword()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setPassword()),
[setUserPass()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setUserPass())
and
[setFormat()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setFormat()).
`$username` and `$password` must be set before 
[call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call())
can be used.
