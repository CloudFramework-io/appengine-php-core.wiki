Welcome to the appengine-php-core wiki!

# Security
CloudFramework-io has different layers of security depending the purpose you are looking for. Let's describe the different methods you can implement in a very easy way.

# testing checkBasicAuthWithConfig
You can check remotely the health of your Cloudframework-io App through the url: `{host}/h/api/_test`. When you are developing locally is not required any security but when you access into production ir requires a kind of security. If not the following message will appear:
```
{
    "success": false,
    "status": 401,
    "code": "security-error",
    "url": "http://localhost:9085/h/api/_test",
    "method": "GET",
    "ip": "localhost",
    "errors": [
        "security-error [Required right Authorization header. Add in config {\"authorizations\":{\"{{your user}}\":{\"password\":\"{{your password}}\"}}]"
     ]
}
```
You can configure in your /config.json 