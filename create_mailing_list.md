### Input paramters

Name | ? | Value
-----|---|------
`name` | required | New mailing list name (cannot match an existing list)


### Notes

Use this function with the [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) method.


### Example call
```php
$result = $GraphicMailApi->call('create_mailing_list', [
   'name' => 'My new mailing list',
]);
```


### Example result

A successful [call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()) will return a group of nested objects including...

```
Object(
   status => OK,
   data   => Object(
      id => 12345  // new mailing list ID
   )
)
```