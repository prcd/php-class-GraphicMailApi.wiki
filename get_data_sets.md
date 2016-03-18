### Input paramters

none


### Notes 

Use this function with the [call()](call()) method.


### Example call
```php
$result = $GraphicMailApi->call('get_data_sets');
```


### Example result

A successful [call()](call()) will return a group of nested objects including...

```
(
   status => OK,
   data => (
      0 => (
         id   => 12345,
         name => Data set name
      ),
      1 => (
         id   => 54321,
         name => Another data set
      ),
      2 => (
         id   => 98765,
         name => And another one
      ),
      // etc...
   )
)
```

GraphicMail does not allow an account to have no data sets so there will always be at least one result.