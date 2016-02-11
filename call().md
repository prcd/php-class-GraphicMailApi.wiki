```php
$GraphicMailApi->call($function_name, $params);
```

Input | ? | Notes
------|---|------
$function_name | required | Must be a valid function name from the call functions list
$params        | optional | An array of parameters, each function has its own requirments

## Description

Make a call to the GraphicMail API. See *Call functions* in the sidebar for specific details of parameters and responses. 

## Returns

An object containing the response from the call.
```php
// just an example, see the call functions list for specific cases
Object(
   status  => OK,             // if requested function is successful status will be OK, otherwise ERR
   data    => ...             // OK status outputs result here - this maybe a string or further objects
   message => ...             // ERR status includes a description of the error here
   log     => Object(
      api_url          => ... // the URL created to make the request with username and password XXX'd
      function_request => ... // the requested function
      time => Object (
         api    => ...        // how long the API took to respond
         script => ...        // how long the script took to process (excluding API response time)
         total  => ...        // total time to process
      )
   ) 
)
```

## Exceptions

Will throw an exception if function name is invalid or if parameters are missing or incorrect. 

## Notes

For debugging, use 
[setDebug()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setDebug())
to get a different response from this method.  
By default, object keys are in `snake_case`. Use
[setFormat()](https://github.com/prcd/php-class-GraphicMailApi/wiki/setFormat())
to change this.