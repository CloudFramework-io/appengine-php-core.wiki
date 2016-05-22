# Configuration files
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
## General Vars
  * "--":"Comment" //use this t write comments
  * "webapp: Default dir of the webapp":"/webapp" // put the {dirname} you want to use.

## Localizaton Vars
  * "LocalizatonAllowedLangs":"es,en",
  * "LocalizatonDefaultLang":"en"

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