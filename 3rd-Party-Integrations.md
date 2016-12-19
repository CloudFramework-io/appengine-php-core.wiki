### main 
Auth Checks:
- Allow Ajax calls: 
`$this->sendCorsHeaders();`
- Set available methods:
`if(!$this->checkMethod('GET,POST')) return;`
 