This class controls the API `<code>` under CloudFrameWork. Your end points `<server-url>/{{confVar:core.api.urls}}/{end-point-name}` will be a php file written in `<document-root>/{{appPath}}/api/{end-point-name}.php` and the `<code>` structure will be:

```
<?php
class API extends RESTful
{
    public function __codes() {
        $this->addCodeLib('my-codes', 'my-codes-description',{3XX..5XX});
        ...
    }
    public function main() {
        // your code
    }
``` 
### Allow CORS calls
`$this->sendCorsHeaders('{Allowed methods separated by ,}']);`

example:
```
        $this->sendCorsHeaders('GET,POST,PUT,DELETE'); // Allow AJAX connection
```

### Initialize

Parameters: $core, $apiURL= '/h/api'

Basic Auth: `$this->core->security->existBasicAuth()` ([Core.Security](https://github.com/CloudFramework-io/appengine-php-core/wiki/Class-Core.Security))

Load Parameters sent through GET/POST on `$this->formParams`

URL Split to get:
- Main url `$this->url`
- URL parameters `$this->params`
- API service: `$this->service`
- API service params: `$this->serviceParam`

### sendCorsHeaders($methods, $origin)

Set the headers for ajax connections:
- Origin: identify and set it.
- Methods: set allowed methods (default: GET,POST,PUT).
- Headers: list of allowed headers to be sent.

### checkMethod($methods, $msg)

Checks if method/s are supported.

### useFunction($method)

Excute a method if $method (name of the method) is defined.

### checkFormParamsFromModel(&$model,$_check_all_fields=true)
Allows to validate input data in `$this->formParams` based on a model of field validations.
```
$model = '{
      "tipo_vivienda": {  "type": "string", "validation": "values:habitual,2avivienda,mejorar,agrupar" }
      ,"valor": {  "type": "integer", "validation": "range:10000,100000000" }
      }';
$model_array = json_decode($model,true);
if(!$this->checkFormParamsFromModel($model_array,false)) return;
```

