To get started check out 
[__construct()](https://github.com/prcd/php-class-GraphicMailApi/wiki/__construct())
and 
[call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call()),
they are the main methods in this class. The *Call functions* list shows all the options to use with
[call()](https://github.com/prcd/php-class-GraphicMailApi/wiki/call())
and what you can expect to get back.

Once you've checked out those pages, use the sidebar to learn more.

## Some examples
#### Get all mailing lists for an account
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
   echo $res->message; // this will be a description of the error
}
```
#### Unsubscribe someone from a mailing list
```php
$GraphicMailApi = new GraphicMailApi($api_username, $api_password);

$res = $GraphicMailApi->call('unsubscribe',[
   'email' => $email_address_to_unsubscribe
   'id'    => $mailing_list_id
]);

if ($res->status == 'OK') {
   // if an OK status is returned then the email address is no longer subscribed to the mailing list

   if ($res->data->already_unsubscribed == '1') {
      // the email address was already unsubscribed from the mailing list
   }
   else {
      // up until just now, the email address was subscribed
   }
}
else {
   echo $res->message; // this will be a description of the error
}
```