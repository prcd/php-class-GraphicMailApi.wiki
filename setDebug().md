```php
$GraphicMailApi->setDebug($option);
```

Input | ? | Notes
---|---|---
`$option`|required|Must be a string, `params`, `response` or `off`

## Description

For use when debuging, default is `off`. When set,
[call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call())
will return the data below,  
`params` - An array of parameters after processing (ready to be sent to GraphicMail)  
`response` - The original string returned by GraphicMail

## Returns
`true` on success.

##Exceptions

Will throw an exception if `$option` is not a valid string.