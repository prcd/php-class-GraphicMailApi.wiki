### Input paramters

Name | Required | Value
-----|:--------:|------
`id`       | **Y** | Mailing list ID to copy
`new_name` | **Y** | New mailing list name (cannot match an existing list)
`id`       | **N** | [Mailing list status code](https://github.com/prcd/php-class-GraphicMailApi/wiki/Mailing-list-status-codes) to copy (if omitted, complete list is copied)

### Returns

No data is returned from this call. If status is `OK` the data field will be `NULL`.

### Gotchas

GraphicMail's API returns an error if the mailing list being copied is empty. A new mailing list is created despite the error. There is no way of knowing the cause of the error so this function will return the status `ERR` if the mailing list being copied is empty.

### Notes 

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.

GraphicMail’s API does not return the ID of the newly created mailing list. One way to get the ID is to request all mailing lists and then search the results for the newly created mailing list’s name.

### Example call
```php
$GraphicMailApi->call('copy_mailing_list', [
   'id'       => '12345',
   'new_name' => 'My new mailing list',
]);
```

### Example response
The data field is always `NULL` for this function.
```php
Object(
   status => OK,
   data   => NULL
)
```