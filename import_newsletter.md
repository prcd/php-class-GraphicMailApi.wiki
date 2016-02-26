### Input paramters

Name | ? | Value
-----|---|------
`html_url` | required | The URL of the HTML newsletter
`type` | required | Creating a new newsletter or updating existing? Accepts `New` or `Existing`
`id` | optional | Newsletter ID to update, required if `type` = `Existing`
`name` | optional | New newsletter name, required if `type` = `New`. Cannot match an existing newsletter
`replace_images` | optional | Replace relative image paths with complete URL? Accepts strings `true` or `false`
`replace_links` | optional | Replace relative link paths with complete URL? Accepts strings `true` or `false`
`text_url` | optional | The URL of the text newsletter

### Notes 

* If `type` is `New` then `name` is required and `id` must be omitted.
* If `type` is `Existing` then `id` is required and `name` must be omitted.
* The default string for `replace_images` and `replace_links` is `false`.

Use this function with the [call()](call()) method.

### Example call
```php
$result = $GraphicMailApi->call('import_newsletter',[
   'html_url' => 'http://www.domain.com/newsletter.php',
   'type'     => 'New',
   'name'     => 'My newsletter',
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...

```
(
   status => OK,
   data => (
      id => 12345,
   )
)
```

If a newsletter is updated the data field will be `NULL`.