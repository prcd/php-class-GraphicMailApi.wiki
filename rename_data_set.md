### Input paramters

Name | ? | Value
-----|---|------
`data_set_id` | required | ID of data set to copy
`new_name` | required | New data set name (cannot match an existing data set)


### Notes 

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.  
If an invalid data set ID is submitted, returned status is `ERR`.


### Example call
```php
$result = $GraphicMailApi->call('rename_data_set', [
   'data_set_id' => '123456',
   'new_name'    => 'Phillip',
]);
```


### Example result

A successful [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) will return a group of nested objects including...

```
(
   status => OK,
   data   => NULL
)
```

No data is returned from this call.