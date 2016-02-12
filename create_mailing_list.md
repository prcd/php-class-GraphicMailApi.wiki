### Input paramters

Name | Required | Value
-----|:--------:|------
`name` | **Y** | New mailing list name (cannot match an existing list)

### Notes

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.

### Example call
```php
$result = $GraphicMailApi->call('create_mailing_list', [
   'name' => 'My new mailing list',
]);
```

### Example result
```php
Object(
   status => OK,
   data   => Object(
      id => 12345  // new mailing list ID
   )
)
```