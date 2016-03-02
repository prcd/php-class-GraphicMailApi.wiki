### Input paramters

Name | ? | Value
-----|---|------
`id` | required | The mailing list ID
`status` | optional | A specific subscripiotn status to return


### Notes 

Use this function with the [call()](call()) method.  
See [Mailing list status codes](Mailing-list-status-codes) for list of all valid codes.


### Example call

```php
$result = $GraphicMailApi->call('get_mailing_list',[
   'id' => '12345',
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

If the mailing list was empty, the data field will be `NULL`.