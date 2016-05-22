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
  * "webapp: Default dir of the webapp":"/webapp"

## Localizaton Vars
  * "LocalizatonAllowedLangs":"es,en",
  * "LocalizatonDefaultLang":"en"