### Input paramters

Name | ? | Value
-----|---|------
`email` | required | The email address to unsubscribe
`id`    | required | The mailing list ID to unsubscribe from


### Notes 

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.

### Example call
```php
$result = $GraphicMailApi->call('unsubscribe',[
   'email' => 'email@address.com',
   'id'    => '12345',
]);
```

### Example result
```php
Object(
   status => OK,
   data => Object(
      already_unsubscribed => 1
   )
)
```
`already_unsubscribed` will be `1` or `0` depending on the subscription status prior to the call.