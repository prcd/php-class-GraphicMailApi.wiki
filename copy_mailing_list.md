### Input paramters

Name | ? | Value
-----|---|------
`id`       | required | Mailing list ID to copy
`new_name` | required | New mailing list name (cannot match an existing list)
`status`   | optional | [Mailing list status code](https://github.com/prcd/php-class-GraphicMailApi/wiki/Mailing-list-status-codes) to copy (if omitted, complete list is copied)

### Gotchas

**!** GraphicMail's API returns an error if the mailing list being copied is empty. A new mailing list is created despite the error. There is no way of distinguishing this type of error so this function will return the status `ERR` if the mailing list being copied is empty.

### Notes 

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.

GraphicMail’s API does not return the ID of the newly created mailing list. One way to get the ID is to request all mailing lists and then search the results for the newly created mailing list’s name.

### Example call
```php
$result = $GraphicMailApi->call('copy_mailing_list', [
   'id'       => '12345',
   'new_name' => 'My new mailing list',
]);
```

### Example result
A successful [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) will return a group of nested objects including...
```
(
   status => OK,
   data   => NULL
)
```
The data field is always `NULL` for this function.