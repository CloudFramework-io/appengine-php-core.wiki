### main 
Basic Checks:
- Allow Ajax calls: ```$this->sendCorsHeaders();``` ([RESTful](https://github.com/CloudFramework-io/appengine-php-core/wiki/Class-Core.RESTful#sendcorsheadersmethods-origin))
- Check available methods:`if(!$this->checkMethod('GET,POST')) return;` ([RESTful](https://github.com/CloudFramework-io/appengine-php-core/wiki/Class-Core.RESTful#checkmethodmethods-msg)))
- Check Security: `$this->checkSecurity(true)` (BBAPI)
- Execute the EndPoint: `$this->useFunction('ENDPOINT_'.$this->params[0])` ([RESTful](https://github.com/CloudFramework-io/appengine-php-core/wiki/Class-Core.RESTful#usefunctionmethod))

### _codes 

Set here the list of error codes for the service

