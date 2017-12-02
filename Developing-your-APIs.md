# Creating you own APIs
CloudFrameWork focus its first objective to facilitate the creation of RESTFull APIs. The default URL to access the API is:

* /h/api/{endpoint} (for PHP endpoints)
* /p/api/{endpoint} (for Python endpoints)

Of course, you can create an API in whatever URL you desire, but this specific URLs have been designed to work with as less effort as possible.

To know if CloudFrameWork is well installed you can try to access: **{your_server}/h/api/_version**

# Directories to create your End-points
When you want to offer an End.point {your_server}/h/api/**{end-point}**, CloudFrameWork will looking for a php file **{end-point}.php**. By default this have to stored under:
* $core->config->get('webapp').'/api/h/{end-point}.php';

But if you want to store the API files in other directory, you can create an [config var in config.json indicating other directory.](/CloudFramework-io/appengine-php-core/wiki/config.json#api-vars) call {{apiPath}} 

# Basic structure of an API
To create an End-point you will create a .php file containing an extended class of RESTful class.
```
file: {{apiPath}}/ok.php
<?php
class API extends RESTful
{
    function main()
    {
        $this->addReturnData('OK');
    }
}
```
This example will return:
```
calling: {your server}/h/api/ok
{
"success": true,
"status": 200,
"url": "{your server}/h/api/ok",
"method": "GET",
"data": "OK",
"_totTime": "0.03309 secs",
"_totMemory": "1.06379 Mb"
}
```
# Methods for your API
Here you can use:
## checkMethod
