### Input paramters

Name | ? | Value
-----|---|------
`email` | optional | Required if `email_id` is not set
`email_id` | optional | Required if `email` is not set
`mailing_list_id` | required | The mailing list ID to delete the email from


### Notes 

Use this function with the [call()](call()) method.  

If either the email or mailing list ID are not valid, `status` will be `OK` and data field `email_deleted` will be `0`.


### Example call
```php
$result = $GraphicMailApi->call('delete_email', [
   'email'           => 'email@address.com',
   'mailing_list_id' => '12345',
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...
```
(
   status => OK,
   data   => (
      email_deleted => 1
   )
)
```
Data field `email_deleted` will be `0` or `1`. If the email address was subscribed to the submitted mailing list then it will have been deleted (`1`) otherwise no action occured (`0`). 

An invalid email address and/or mailing list ID will return a status `OK` with data field `email_deleted` as `0`.