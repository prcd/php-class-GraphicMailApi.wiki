### Input paramters

Name | ? | Value
-----|---|------
`username` | required | New account username (an email address)
`password` | required | New account password
`name` | optional | Account holder first name
`surname` | optional | Account holder surname
`organisation` | optional | Account holder organisation
`address_1` | optional | Account holder address line 1
`address_2` | optional | Account hoolder address line 2
`postcode` | optional | Account holder postcode
`country_id` | optional | Account holder country ID (see function get_countries)
`contact_number` | optional | Account holder phone number
`website_url` | optional | Account holder website
`api_password` | optional | Password for API access (if omitted `password` will be used)
`buy_credits` | optional | Can the account buy credits directly from GraphicMail? `0` or `1`
`drag_and_drop_enabled` | optional | Can the account use the drag and drop editor? String, `true` or `false`
`emails_not_viewable` | optional | Can account view email addresses? String, `true` or `false`
`normal_email_credits` | optional | How many non-expire normal credits to move from main account
`replenish_credits` | optional | Can sub account automatically replensh credits from main account? String, `true` or `false`
`select_templates` | optional | Can sub account select templates? String, `true` or `false`
`share_api_ips` | optional | Share main account's list of trusted API IPs? String, `true` or `false`
`share_data_sets` | optional | Share data sets with main account? String, `true` or `false`
`share_footer` | optional | Inherit main account's footer? String, `true` or `false`
`share_images` | optional | Share images with main account? String, `true` or `false`
`share_lists` | optional | Share mailing lists with main account? String, `true` or `false`
`share_templates` | optional | Share templates with main account? String, `true` or `false`
`show_profile` | optional | Can sub account edit their profile? String, `true` or `false`
`sms_enabled` | optional | Enable SMS messaging? String, `true` or `false`
`stats_only` | optional | Only allow sub account to view stats? String, `true` or `false`



### Notes 

Use this function with the [call()](call()) method.  
GraphicMails's documentation does not provide default values for the optional parameters.



### Example call
```php
$result = $GraphicMailApi->call('create_sub_account', [
   'username' => 'email@address.com',
   'password' => 'TopSecret',
]);
```


### Example result

A successful [call()](call()) will return a group of nested objects including...
```
(
   status => OK,
   data   => NULL
)
```
Data field is always `NULL` for this call, no details are returned. In order to get the newly created sub account's ID, use function [get_sub_account_id](get_sub_account_id).