## Localize your contents (not only translate them)
Localize contents is better than translate, and CloudFrameWork helps on it connecting with external services like WAPPLOCA.

## Configure your localizations.
All the localizations are stored in JSON files that you can create by yourself. The **path** where those JSON files will be stores has to be defined in `config.json` or by a `$this->core->config->set();` php method. The var is called:

* localizeCachePath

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
* LocalizatonDefaultLang: set the default lang for localization (by default 'en')
* LocalizatonAllowedLangs: set what other languages are allowed (by default `empty`)

## Testing you localization environment
browse into: `http://localhost:{port}/h/api/_test?Localization` to see if how is configured your environment.
