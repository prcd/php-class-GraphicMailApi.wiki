### Input paramters

Name | ? | Value
-----|---|------
`email` | optional | Required if `email_id` is not set
`email_id` | optional | Required if `email` is not set
`mailing_list_id` | required | The mailing list ID to delete the email from


### Notes 

Use this function with the [call()](call()) method.  



### Example call
```php
$result = $GraphicMailApi->call('create_sub_account', [
   'username' => 'email@address.com',
   'password' => 'TopSecret',
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...
```
(
   status => OK,
   data   => NULL
)
```
Data field is always `NULL` for this call, no details are returned. In order to get the newly created account's ID use function get_sub_account_id.

An invalid email address and/or mailing list ID will return a status `OK` with data field `email_deleted` as `0`.