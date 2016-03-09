### Input paramters

Name | ? | Value
-----|---|------
`email` | required | The email address to get details for


### Gotchas

**!** Data set column date fields may be returned in different formats. I have seen dates returned as `YYYY/MM/DD` and `YYYY-MM-DD`. A `str_replace()` will keep this consistent. Possible cause - data submitted via the API seems to be stored using a `/` separator and dates entered via GraphicMail's admin area uses a `-` separator... awesome!

**!** Any mailing lists with a name begining `Deleted_` will be ignored from the returned results. When retrieving results via the API, I've seen mailing lists included that the subscriber has been deleted from with the name changed to something like `Deleted_6_3_2_2016 10:14:06 AM`. The only work around I've got is to ignore list names begining `Deleted_`. 


### Notes 

Use this function with the [call()](call()) method.  

If `email` does not exist on any mailing lists or in any data sets, `status` will be `OK` and data fields `mailing_list` and `data_set` will be `NULL`.

Returned dates are as expected by GraphicMail. Mailing list date appears to be `DD/MM/YYYY HH:MM` where day, month, hour and minute are always 2 characters (leading 0s if needed). Data set date appears to be `D/M/YYYY H:MM:SS AM` where day, month and hour are integers and minutes and seconds are always two characters (with leading 0s if needed).


### Example call
```php
$result = $GraphicMailApi->call('get_subscriber_email', [
   'email' => 'email@address.com'
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...
```
(
   status => OK,
   data   => (
      mailing_list => (
         0 => (
            id     => 123456,
            name   => Mailing list name,
            email  => email@address.com,
            status => S,
            date   => 02/03/2016 04:54  // DD/MM/YYYY HH:MM
         ),
         // etc...
      )
      data_set => (
         0 => (
            id            => 12345,
            name          => Data set name,
            last_saved    => 3/9/2016 3:55:32 AM,  // D/M/YYYY H:MM:SS AM
            mobile_number => 01234567890,
            col_1 => (
               name  => Column name,
               value => Column value
            ),
            col_2 => (
               name  => First name,
               value => John
            ),
            // ...
            col_25 => (
               name  => Favourite animal,
               value => Giraffe
            )
         ),
         // etc...
      )
   )
)
```

If email address doesn't exist on any mailing lists then `mailing_list` will be `NULL` and if email address doesn't exist in any data sets then `data_set` will be `NULL`.