If you want to get the value of query string parameter from a url, we can use the **search** method of **$location** service, for example if you want to read the param from below url, 

`http://example.com/#/some/path?foo=bar&baz=xoxo` 

use the below angular code to return the parameters with value,

`var searchObject = $location.search();`

the above code will return the value as 

`{foo: 'bar', baz: 'xoxo'}`

You could access this value directly with `$location.search().foo`