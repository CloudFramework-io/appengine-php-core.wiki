Welcome to the appengine-php-core wiki! The framework created to develop amazing projects over Google Appengine and other platforms.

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
