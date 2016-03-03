### Input paramters

Name | ? | Value
-----|---|------
`data_set_id` | required | The data set ID


### Gotchas

**!** Only named columns are returned with this call, even if there is data assigned to the column. (See GraphicMail's admin area for modifying data sets.) This also affects returned column counts. For example, if columns 1-10 are named, 11-15 are not and 16-25 are named then the returned data will show columns 1-20. This is because columns 11-15 have been omitted and 16-25 have been re-named as 11-20. To avoid confusion make sure all columns (even unused ones) are named.

**!** Date fields may be returned in different formats. I have seen dates returned as `YYYY/MM/DD` and `YYYY-MM-DD`. A `str_replace()` will keep this consistent. Possible cause - data submitted via the API seems to be stored using a `/` separator and dates entered via GraphicMail's admin area uses a `-` separator... awesome!


### Notes 

Use this function with the [call()](call()) method.  


### Example call

```php
$result = $GraphicMailApi->call('get_data_set',[
   'data_set_id' => '12345',
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...

```
(
   status => OK,
   data => (
      valid_id => 1,
      name     => Data set name,
      row => (
         0 => (
            email         => email@address.com,
            mobile_number => 07123456789,
            password      => ,
            col_1         => Joe,
            col_2         => Bloggs,
            // etc...
         ),
         1 => (
            email         => another@email.com,
            mobile_number => ,
            password      => ,
            col_1         => Freda,
            col_2         => Smith,
            // etc...
         ),
         // etc...
      )
   )
)
```

If data set is empty, the data field `row` will be `NULL`. 

If an invalid data set ID is submitted, `valid_id` = `0` and `name` = `NULL`.