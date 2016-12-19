### Initialize

Parameters: $core, $apiURL= '/h/api'

Basic Auth: `$this->core->security->existBasicAuth()` ([Core.Security](https://github.com/CloudFramework-io/appengine-php-core/wiki/Class-Core.Security))

Load Parameters sent through GET/POST on `$this->formParams`

URL Split to get:
- Main url `$this->url`
- URL parameters `$this->params`
- API service: `$this->service`
- API service params: `$this->serviceParam`

