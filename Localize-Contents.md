## Configure your localizations.
All the localizations are stored in JSON files that you can create by yourself. The **path** where those JSON files will be stored has to be defined in `config.json` or by a `$this->core->config->set();` php call. The var is called:

* localizeCachePath: the path has to be writable.

An example in `config.json':
```
  "production: For Prod env.": {
    "localizeCachePath":"gs://{google-bucket}/cache/localize"
  },
  "development: For dev env.": {
    "localizeCachePath":"{{rootPath}}/buckets/tmp/cache/localize"
  }
```

An example in php:  
```
if($this->core->is->development())
    $this->core->config->set('localizeCachePath', $this->core->system->root_path.'/buckets/tmp/cache/localize');
else
    $this->core->config->set('localizeCachePath', 'gs://{google-bucket}/cache/localize');
```

Where {google-bucket} is the the name of the Google [bucket](https://cloud.google.com/storage/docs/creating-buckets) to store the info.

## Other config variables
* `localizatonDefaultLang`: set the default lang for localization (in empty the default is 'en')
* `localizatonAllowedLangs`: set what other languages are allowed (by default `empty` or string '{lang1},{lang2}')
* `localizatonFieldParamName`: set the field allowed to change the language by URL

# Using localization
## The language activated
The localization is based on the language defined by  `$this->core->config->getLang()`. This value can be change by `$this->core->config->setLang($lang)`. This last method can be affected by `localizatonAllowedLangs` config var.

## Change the lang by URL

If you want to allow to change the lang by a parameter passed in a URL you have to define the name of the variable in: `localizatonFieldParamName`. An example in `config.json':
```
    "localizatonFieldParamName":"lang"
```
If in a web page and you pass the variable, the system will execute `$this->core->config->setLang($_GET[$this->core->config->get('localizatonFieldParamName')])` and store the value in `_CloudFrameWorkLang_` session var: `$this->core->session->set('_CloudFrameWorkLang_', $_GET[$this->core->config->get('localizatonFieldParamName')]);`

Define `localizatonFieldParamName` implies that your app will active session capabilities. 

## Using localization in PHP
The way to use localization in php we will use object `$this->core->localization`:

* `$this->core->localization->get($log_file,$tag)` show the $tag stored in `{$this->core->config->getLang()}_Core_{$log_file}.json` file
* `$this->core->localization->set($log_file,$tag,$content)` store $content using the $tag in `{$this->core->config->getLang()}_Core_{$log_file}.json` file


### Caching the localization
To avoid reading JSON files in every call, those files are cached by default. 

## Testing you localization environment
* browse into: `http://localhost:{port}/h/api/_test?Localization` to see if the configuration is right.
* if you have defined `localizatonFieldParamName` try passing `&{localizatonFieldParamName}={lang}`

## Special params in an URL;
* **_reloadDics**: refresh dictionaries reading from the json files instead to read from cache. This is useful when you are developing and you have changed contents in the .json files

# Localize your contents (not only translate them)
Localize contents is better than translate, and CloudFrameWork helps on it connecting with external services like WAPPLOCA.


