A 'config.json' file is required in the document-root of the project. The following vars will help you to describe the behaviour of your CloudFrameWork App.

## config.json structure
```
{
  "var":"value",
  "command:": {
     "var":value",
     "command:":{
       etc..
     }
  }
}
```
## Core Initial Vars
  * "core.dispatch.headers": {"header-var":"header value"} // allow to add in the response the headers defined (in all calls)
  * "core.path.templates": "path to the routes", //by default is {{appPath}}/templates
  * "core.api.urls":["/h/api"], // What are the urls considered as an api end-point
  * "core.api.extra_path": "",  // Allow to define an extra path to find the php files for the end-points
  * "restful.logs.allowed_ips": "ip1,ip2", // It will show the logs in the output only for those ips
  * "wapploca_api_url":"https://wapploca.org/h/api/wapploca",
  * "wapploca_cache_expiration_time":3600,

## General Vars
  * "--":"Comment" //use this t write comments
  * "webapp: Default dir of the webapp":"/webapp" // put the {dirname} you want to use.

## System Password
  * "SystemPassword": "{Encrypted Password}"

Encrypted password to have access certain cloudframework services remotely.. You can use [https://cloudframework.io/h/api/_crypt?s={your password}](https://cloudframework.io/h/api/_crypt?s={your password}) to generate an encrypted password.

## Decryption Password
  * "DecryptionPassword": "{Password}"

Used for the method: `$core->security->encrypt($text)` && `$core->security->decrypt($text)`. Be careful encrypting information with a `DecryptionPassword` value and changing it after..

## Assignation tags
Those tags allow to assign values to the framework.
* "set:{varname}":"{values}"
Allow to assign a config var {varname} accesible for other part of the code

## Substitution tags
You can use inside the values substitutions tags to be replaced before evaluation:
* {{rootPath}} = Document Root of the project
* {{appPath}} = Path including {{webapp}}
* {{confVar:{var}}} = get a config var previously assigned

Example:
`"core.api.extra_path":"{{rootPath}}/dir/api"`


## System Datastore spacename
  * "DataStoreSpaceName": "{name of your spacename by default}"

This var is used to read/create Datastore info from methods like: `$this->core->security->getDSToken` or `$this->core->security->setDSToken`.

## System DB Connection configuration
  * "dbServer": "127.0.0.1",  // Server IP. If not defined default value in 127.0.0.1
  * "dbPort": "3306",         // If not defined default value is 3306
  * "dbSocket": "/path/socket", // If it has a value it will be used instead dbServer 
  * "dbUser": "user",
  * "dbPassword": "password",
  * "dbName": "DATABASE_NAME",

## API Vars
You can specify and extra path where to find the API End-points PHP files. By default those files will be search in **{{appPath}}/api**, if the End-point is not found you can specify an extra route with the config var **{{core.api.extra_path}}**

Here you can find some examples:
```
"core.api.extra_path":"gs://{bucket}/dir", 
"core.api.extra_path":"{{rootPath}}/dir/api", 
```
If the End-point exists in both paths (**{{appPath}}/api** and **{{core.api.extra_path}}**) **{{appPath}}/api** will be used.

If you want to use an End-point from a bucket (gs://) don't forget to include in php.ini the directive:
* google_app_engine.allow_include_gs_buckets = "{bucket}"

## Twig Vars
If your are going to use TWIG templates you can render the templates in the filesystem (normally a writable bucket) or in memory.

* "twigCachePath":"{path to store cache}" 
* "twigCacheInMemory":(true|false) // If true, twigCachePath is ignored.

```
"development: Vars to work in development": {
    "twigCachePath": "{{rootPath}}/buckets/tmp/cache/twig",
    "twigCacheInMemory":false
  }
```
# Menu Tags
You can indicate for url-friendly-links what is the template and the logic associated. The structure is:
```
"menu: any comment": [
    {"path":"path/you want to define","template":"name_of_template.(.php,.htm,.html,twig)","logic":"name_of_file.php","extravar1":"value"
]
```
The elements in the menu are:
* path: is the value of the path. i.e.: `"/", "/dir1/page", "/dir1/{*}`. The path does not support '.' symbol.
* template: (optional if there is logic) is the file with the html or twig file. i.e.:`"file.html","file.html","file.php","file.htm.twig"`
* logic: (optional if there is template) is the file with the php logic. i.e.:`"file.php"`


    

# Conditional Tags
These are 'conditional' vars that only execute what is inside if the condition is true.

## About domain
* "indomain:{subpath}":{..vars will be read..}  // subpath is included in the domain
* "notindomain:{subpath}":{..vars will be read..} // subpath is not included in the domain
* "domain:{subpath}":{..vars will be read..} // subpath is equal to domain

## About URL
* "url:{subpath}":{..vars will be read..}  // subpath is queal to url
* "noturl:{subpath}":{..vars will be read..} // subpath is not equalto url
* "inurl:{subpath}":{..vars will be read..}  // subpath is contained in the url
* "notinurl:{subpath}":{..vars will be read..} // subpath is not contained in the url
* "beginurl:{subpath}":{..vars will be read..} // the url starts with subpath 
* "notbeginurl:{subpath}":{..vars will be read..} // the url does not starts with subpath 

## if I am in production or in development
* "development: Only it will work in development":{..vars will be read..}
* "production: Only it will work in production":{..vars will be read..}

## If a confvar has a specific value
* "confvar:{config_var}(=,<,>,<=,>=){value}":{..vars will be read..}

# Localizaton Vars
  * "localizatonAllowedLangs":"es,en",
  * "localizatonDefaultLang":"en"

# Redirection vars
## Redirect array paths "redirect:":[]
Some times you want to redirect from one route to other. Use, a direct destination url or an arrays of source:dest..
* "redirect: Use direct url": "/h/api/_version"
* "redirect: Use array of redirectors": [{"/":"/h/api/_version"},{..}]
Examples:
```
"notinurl:/h/api/": {
    "redirect:": "/h/api/_version"
  }
 ..
 ..
 "development: only for development":{
   "redirect:": [{"/":"/h/api/_version"},"*":"/error.php"]
 }
```
# CloudService Vars
If you want to use, as a client, external services created with CloudFrameWork, you have to set Id and Secret provided from the service.
* "CloudServiceId": "xxIDxx",
* "CloudServiceSecret": "xxxxxxxSECRETxxxxxxx"

If you want provide access to your services as a server you have to create special config vars with this sintax.
* "CLOUDFRAMEWORK-ID-xxIDxx": {
    "secret": "xxxxxxxSECRETxxxxxxx",
    "other vars":"other values",..
  }

After this you can use methods like $core->security->checkCloudFrameWorkSecurity(), etc..
# Google Vars
The integration with Google requires to know the Credentials. The Variables that CloudFrameWork expect are:
* "GoogleClientAPICredential": "Get you server credentials here to user services like maps"
* "GoogleServerAPICredential": "Get you server credentials here to use services like Google translatio"
* "GoogleOauth": true, // If you want to activate Oauth with Google
* "GoogleOauth_CLIENT_ID": "XXXXXXXX.apps.googleusercontent.com",
* "GoogleOauth_CLIENT_SECRET": "XXXXXXXXX",
* "GoogleOauth_SCOPE": [
      "https://www.googleapis.com/auth/plus.me",
      "https://www.googleapis.com/auth/drive",
      "https://www.googleapis.com/auth/plus.circles.read",
      "https://www.googleapis.com/auth/plus.stream.write",
      "https://www.googleapis.com/auth/plus.stream.read",
      "https://www.googleapis.com/auth/plus.media.upload",
      "email",
      "profile"
    ],


