### Input paramters

Name | ? | Value
-----|---|------
`email` | required | The email address to unsubscribe


### Notes 

Use this function with the [call()](call()) method.


### Example call
```php
$result = $GraphicMailApi->call('unsubscribe_all',[
   'email' => 'email@address.com',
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