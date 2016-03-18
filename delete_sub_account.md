### Input paramters

Name | ? | Value
-----|---|------
`sub_account_id` | required | The sub account ID to delete


### Notes 

Use this function with the [call()](call()) method.  


### Example call
```php
$result = $GraphicMailApi->call('delete_sub_account', [
   'sub_account_id' => '12345',
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...
```
(
   status => OK,
   data => (
      sub_account_deleted => 1
   )
)
```
Data field `sub_account_deleted` will be `0` or `1`. If the sub account existed then it will have been deleted (`1`) otherwise no action occured (`0`). 

An invalid email address and/or mailing list ID will return a status `OK` with data field `email_deleted` as `0`.