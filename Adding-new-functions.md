To add a function to the class follow these steps...

1. [Update function list](#update-function-list)
2. [Create function folder](#create-function-folder)
3. [Declare parameters](#declare-parameters)
4. [Handle the response](#handle-the-response)
5. [Test your work](#test-your-work)


### Update function list

Open the file **GraphicMailApi/class-files/functionList.php** and add new function details to the array as instructed in the file.


### Create function folder

Create a new folder in **GraphicMailApi/class-files/** named as the key you just added to the function list.


### Declare parameters

If the function can accept parameters, create a file in your new folder called **params.php**

Here is an example script,

```php
$this->createQueryParam('name',        'NewMailinglist', true);        // a required parameter
$this->createQueryParam('notrequired', 'NotRequired');                 // an optional parameter
$this->createQueryParam(NULL,          'ReturnMailingListID', 'true'); // a forced parameter, the third argument is the value sent to GraphicMail's API
```

The method `createQueryParam($1, $2, $3)` accepts 3 arguments. 

* **`$1`** This is how you will declare the parameter with the [[call()|call()]] method. Enter the characters all lowercase and with no spaces, hyphens or underscores so that [[call()|call()]] can accept PascalCase, camelCase and snake_case. If the value is `NULL` then the parameter will be sent automatically.
* **`$2`** This is the name of the parameter as expected by GraphicMail's API.
* **`$3`** If `$1` is `NULL` this is what will be sent to GraphicMail's API otherwise, set it as `true` for a required parameter or omit it for an optional parameter.


### Handle the response

Create a file in your new folder called **handler.php**

The class variable `$this->result` holds the response from GraphicMail's API. The request you made will determine what data has been returned. When the script in this file finishes the array `$rtn` must have some data added to it. 

If there is an error,

```php
$rtn['status']  = 'ERR';
$rtn['message'] = 'A description of the error';
```

or if the request was successful,

```php
$rtn['status'] = 'OK';
$rtn['data']   = ['result' => 'An array of data holding the result'];
```

Below is a complete script example for a basic response. In this case the API returns a string `0|Error description` if an error occured or `1|AN_ID` if the request was successful.  

```php
if ($this->result == '') {
	$rtn['status']  = 'ERR';
	$rtn['message'] = 'No response from GraphicMail';
}
else if (substr($this->result, 0, 2) == '0|') {
	$rtn['status']  = 'ERR';
	$rtn['message'] = substr($this->result, 2);
}
else if (substr($this->result, 0, 2) == '1|') {
	$rtn['status']     = 'OK';
	$rtn['data']['id'] = substr($this->result, 2);
}
else {
	$rtn['status']  = 'ERR';
	$rtn['message'] = 'Unexpecetd response from GraphicMail';
}

```


### Test your work

That's it, the files and coding is done. Now test it to destruction to make sure it works - GraphicMail's API throws out some random stuff!
