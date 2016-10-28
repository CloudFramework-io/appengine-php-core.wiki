Welcome to the appengine-php-core wiki!

# Security
CloudFramework-io has different layers of security depending the purpose you are looking for. Let's describe the different methods you can implement in a very easy way. You have the following security methods:
* Based in `Authorization` header: `$this->core->security->checkBasicAuthWithConfig()`
