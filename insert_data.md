### Input paramters

Name | ? | Value
-----|---|------
`id` | required | Dataset ID to insert/update
`email` | required | Email address
`mobile_number` | optional | Mobile number
`col_1` | optional | Data for column 1
`col_{X}` | optional | Data for column *X* where *X* is an integer from 1 - 25

### Notes 

* At least 1 `col_{X}` value is required.
* Data string length must not exceed 250 characters. 
* If column the field type has been set to date, the format must be `YYYY/MM/DD`, `date('Y/m/d')`.

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.

### Example call
```php
$result = $GraphicMailApi->call('insert_data',[
   'id' => '12345',
   'email' => 'email@address.com',
   'col_1' => $column_1_data,
   'col_2' => $column_2_data,
   'col_3' => $column_3_data,
// ... any other column data up to 25
]);
```


### Example result

A successful [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) will return a group of nested objects including...

```
(
   status => OK,
   data => (
      insert => 1,
      update => 0
   )
)
```

`insert` and `update` will be `1` and `0` or `0` and `1` respectively depending on whether the data was inserted or updated.