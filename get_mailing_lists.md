### Input paramters

Name | ? | Value
-----|---|------
`count` | optional | An integer (*x*), return the *x* most recently created mailing lists

### Notes 

Use this function with the [call()](call()) method.

### Example call
```php
$result = $GraphicMailApi->call('get_mailing_lists',[
   'count' => '5',
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...

```
(
   status => OK,
   data => (
      0 => (
         id   => 12345,
         name => Mailing list name
      ),
      1 => (
         id   => 54321,
         name => Another mailing list
      ),
      2 => (
         id   => 98765,
         name => And another one
      ),
      // etc...
   )
)
```

If no mailing lists exist, the data field will be `NULL`.