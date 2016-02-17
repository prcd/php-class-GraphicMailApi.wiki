### Input paramters

Name | ? | Value
-----|---|------
`count` | optional | An integer (*x*), return the *x* most recently created mailing lists

### Notes 

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.

### Example call
```php
$result = $GraphicMailApi->call('get_mailing_lists',[
   'count' => '5',
]);
```


### Example result

A successful [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) will return a group of nested objects including...

```
Object(
   status => OK,
   data => Object(
      0 => Object(
         id   => 12345,
         name => Mailing list name
      ),
      1 => Object(
         id   => 54321,
         name => Another mailing list
      ),
      2 => Object(
         id   => 98765,
         name => And another one
      ),
      // etc...
   )
)
```

If no mailing lists exist, the data field will be `NULL`.