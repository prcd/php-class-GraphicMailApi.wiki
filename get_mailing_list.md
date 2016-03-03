### Input paramters

Name | ? | Value
-----|---|------
`id` | required | The mailing list ID
`status` | optional | A specific subscripiotn status to return


### Gotchas

**!** There is no way of distinguishing between a result for an empty mailing list and a result for a mailinglist ID that does not exist. Both situations will return `NULL` in the data field. To check for valid mailing list IDs use function [get_mailing_lists](get_mailing_lists).


### Notes 

Use this function with the [call()](call()) method.  
Results are ordered by email addresses ascending.  
See [Mailing list status codes](Mailing-list-status-codes) for list of all valid codes.  
The returned data item, ID is the email ID which appears to be the same for identical email addresses accross different mailing lists.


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
      12345670 => (
         id         => 12345670
         email      => another@email.com
         date       => 2016/02/26 10:48:06
         status     => U
         ip_address =>
      ),
      12345678 => (
         id         => 12345678
         email      => email@address.com
         date       => 2016/02/26 12:48:06
         status     => S
         ip_address =>
      ),
      // etc...
   )
)
```

If the mailing list was empty (or the mailing list ID was invalid), the data field will be `NULL`.

Each data object contains a duplicate of `email` named `email_address` for backwards compatibility, use `email`.