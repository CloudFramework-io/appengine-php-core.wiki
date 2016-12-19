### main 
Basic Checks:
- Allow Ajax calls: `$this->sendCorsHeaders();` (RESTful)
- Set available methods:`if(!$this->checkMethod('GET,POST')) return;` (RESTful)
- Check Security: `$this->checkSecurity(true)` (BBAPI)
- Redirect to specific EndPoint: `$this->useFunction('ENDPOINT_'.$this->params[0])` (RESTful)

### _codes 

Set here the list of error codes for the endpoints

