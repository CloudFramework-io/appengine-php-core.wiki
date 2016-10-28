CloudFramework-io has different layers of security depending the purpose you are looking for. Let's describe the different methods you can implement in a very easy way.

# testing checkBasicAuthWithConfig
You can check remotely the health of your Cloudframework-io App through the url: `{host}/h/api/_test`. When you are developing locally is not required any security but when you access into production is required a kind of security. If not the following message will appear:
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
You can add in your /config.json the following var
```
"authorizations": {
   "{user}": {
     "password":"{encrypted_password}",
     "ips":"{* or ips separated by ,} "
    }
}
```
The Basic Authorization (user:password) can be configured under "authorizations" config var. You define the user and the password and also you can restrict what IPs can use this authorization. 

To get the encrypted password you can use the following service:
* `https://cloud.bloombees.com/h/api/_crypt?s={your_password_in_plain_mode}` and you can copy/paste the result into the {encrypted_password}.
Now you can test if the authorization is well configured calling:
* `{host}/h/api/_test?_forceBasicAuth` and it will force your browser to ask for basic authorization.
* `{host}/h/api/_test?_forceBasicAuth=0` to reset the authorization or clean it up.