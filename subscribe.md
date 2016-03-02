### Input paramters

Name | ? | Value
-----|---|------
`email` | required | The email address to subscribe
`id`    | required | The mailing list ID to subscribe to


### Notes 

Use this function with the [call()](call()) method.


### Example call

```php
$result = $GraphicMailApi->call('subscribe',[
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
      already_subscribed => 1,
      email_id => 123456
   )
)
```

`already_subscribed` will be `1` or `0` depending on the subscription status prior to the call. `email_id` is the ID that GraphiMail has assigned to the email. This can be used in some calls in place of an email address.