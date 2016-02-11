#__construct()

```php
$GraphicMailApi = new GraphicMailApi($username, $password, $format);
```

Inputs | .
--- | ---
`$username` | optional 
`$password` | optional
`$format`   | optional

## Description

Create a new instance of the GraphicMailApi class.

## Returns

`null`

## Exceptions

Will throw an exception if invalid inputs are submitted.

### Notes

`$username`, `$password` and `$format` can be set independantly using `setUsername()`, `setPassword()`, `setUserPass()` and `setFormat()`. `$username` and `$password` must be set before `call()` can be used.
