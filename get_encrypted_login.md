### Input paramters

none


### Notes 

Use this function with the [call()](call()) method.


### Example call
```php
$result = $GraphicMailApi->call('get_encrypted_login');
```


### Example result

A successful [call()](call()) will return a group of nested objects including...

```
(
   status => OK,
   data => (
      username => encryptedUSERNAMEstring,
      password => encryptedPASSWORDstring
   )
)
```
