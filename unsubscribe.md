### Input paramters

Name | ? | Value
-----|---|------
`email` | required | The email address to unsubscribe
`id`    | required | The mailing list ID to unsubscribe from


### Notes 

Use this function with the [call()](call()) method.

### Example call
```php
$result = $GraphicMailApi->call('unsubscribe',[
   'email' => 'email@address.com',
   'id'    => '12345',
]);
```

### Example result

A successful [call()](call()) will return a group of nested objects including...

```
(
   status => OK,
   data => (
      already_unsubscribed => 1
   )
)
```

`already_unsubscribed` will be `1` or `0` depending on the subscription status prior to the call.