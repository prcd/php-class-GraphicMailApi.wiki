### Input paramters

Name | ? | Value
-----|---|------
`username` | required | The subaccount's username (an email address)


### Notes 

Use this function with the [call()](call()) method.


### Example call

```php
$result = $GraphicMailApi->call('get_sub_account_id',[
   'username' => 'email@address.com',
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...

```
(
   status => OK,
   data => (
      username_exists => 1,
      id              => 123456
   )
)
```

`username_exists` will be `1` or `0` depending if the username exists or not. `id` will be `NULL` if the username does not exist.