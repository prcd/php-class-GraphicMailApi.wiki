To get started check out 
[`__construct()`](https://github.com/prcd/php-class-GraphicMailApi/wiki/__construct())
and 
[`call()`](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()),
they are the main methods in this class. The *Call functions* list shows all the options to use with
[`call()`](https://github.com/prcd/php-class-GraphicMailApi/wiki/call())
and what you can expect to get back.

Once you've checked out those pages, use the sidebar to find what you're looking for.

## A quick example
```php
$GraphicMailApi = new GraphicMailApi($api_username, $api_password);

$res = $GraphicMailApi->call('get_mailing_lists');

if ($res->status == 'OK') {
   $mailing_lists = $res->data;

   foreach ($mailing_lists as $list) {
      echo $list->id;
      echo ' : ';
      echo $list->name;
      echo PHP_EOL;
   }
}
else {
   echo $res->message; // if status is not OK, this will be a description of the error
}
```