### Input paramters

Name | ? | Value
-----|---|------
`data_set_id` | required | ID of data set to copy
`new_data_set_name` | required | New data set name (cannot match an existing data set)
`copy_data` | optional | Copy data with data set? `true` or `false`, default is `false`
`sub_account_id` | optional | Submit a valid ID if data set is to be copied to a sub account


### Notes 

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.  
If an invalid data set ID is submitted, returned status is `ERR`.


### Example call
```php
$result = $GraphicMailApi->call('copy_data_set', [
   'data_set_id'       => '123456',
   'new_data_set_name' => 'My new data set',
]);
```

### Example result
A successful [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) will return a group of nested objects including...
```
(
   status => OK,
   data => (
     id => 456789
   )
)
```
The new data set's ID is returned.