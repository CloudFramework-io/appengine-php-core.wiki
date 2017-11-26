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

