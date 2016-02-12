```php
$GraphicMailApi->setFormat($option);
```

Input | ? | Notes
---|---|---
`$option`|required|Must be a string, `PascalCase`, `camelCase` or `snake_case`

## Description

Set the format that object keys will be returned in from 
[call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()).

## Returns

`true` on success.

##Exceptions

Will throw an exception if `$option` is not a valid string.

## Notes

You can also set the format on [__construct()]((https://github.com/prcd/php-class-GraphicMailApi/wiki/__construct())). When submitting function names and parameter keys to 
[call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call())
, you may use any format, the method will know what you mean.
