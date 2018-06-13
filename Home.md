Welcome to the appengine-php-core wiki! The framework created to develop amazing projects over Google Appengine and other platforms.

We are assuming you have experience with [Google PHP Appengine](https://cloud.google.com/appengine/docs/standard/php/configuration-files)

Add the following `composer.json` to include this framework:

```
{
  "name": "your project",
  "description": "your description",
  "repositories": [
    { "type": "git", "url": "https://github.com/CloudFramework-io/appengine-php-core.git"}
  ],
  "require": {
    "cloudframework-io/appengine-php-core": "dev-master"
  }
  "minimum-stability": "dev"
}

```
* Execute: `php composer.phar install``
* Modify [app.yaml](https://cloud.google.com/appengine/docs/standard/php/config/appref) and in handlers:

```
handlers:

# Root of the project
- url: /$
  script: vendor/cloudframework-io/appengine-php-core/src/dispatcher.php
  secure: optional

# Security about the read config json config vars.
- url: /((.+|)config\.json)$
  script: vendor/cloudframework-io/appengine-php-core/src/foo.json

# Serve html & php  as script and /
- url: /(.+\.(html|php))$
  script: \1
  secure: always
  
# Serve images as static resources.
- url: /(.+\.(gif|png|jpg|css|ico|txt|htm|js|ttf|woff|eot|svg|woff2|json|html|xml|mp4|ogg|webm|m4v|3gp|pdf|otf))$
  static_files: \1
  upload: .+\.(gif|png|jpg|css|ico|txt|htm|js|ttf|woff|eot|svg|woff2|json|html|xml|mp4|ogg|webm|m4v|3gp|pdf|otf)$
  application_readable: true
  secure: optional

- url: /(.*\.(twig))
  mime_type: text/html
  static_files:  \1
  upload: static/(.*\.(twig))
  secure: optional


- url: /(.+)$
  script: vendor/cloudframework-io/appengine-php-core/src/dispatcher.php
  secure: always
``` 

Now you need also to create `config.json`
```
"webapp: Default dir of the webapp":"/webapp",
"menu: public pages": [
    {"path":"/test","logic":"test.php","template":"test.php"}
  ]
```
It will specify your first test program looking the files inside <DocumentRoot>/webapp/logic/test.php and also will include the template <DocumentRoot>/webapp/template/test.php

# Introduction
This framework is the result of more than 15 years of experience working in more that 1200 projects. The structure and the implementation maybe is not following the standards of the industry in different ways, but there is a reason. **Some time follow the tendency is a big mistake**. 

This framework will help you in minutes to deploy your:
* APIs with a security layer
* Create Web pages
* Manage multi-languages
* etc..

Let's start.

# [Security](https://github.com/CloudFramework-io/appengine-php-core/wiki/Security)
CloudFramework-io has different layers of security depending the purpose you are looking for. Let's describe the different methods you can implement in a very easy way. You have the following security methods:
* Based in `Authorization` header: `$this->core->security->checkBasicAuthWithConfig()`
