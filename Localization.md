## Localize your contents (not only translate them)
Localize contents is better than translate, and CloudFrameWork helps on it connecting with external services like WAPPLOCA.

## Configure your localizations.
All the localizations are stored in JSON files that you can create by yourself. The **path** where those JSON files will be stores has to be defined in `config.json` or by a `$this->core->config->set();` php method. The var is called:

* localizeCachePath

Un example in `config.json':
```
  "production: For Prod env.": {
    "twigCachePath":"gs://europe-bloombees/cache/localize"
  },
  "development: For dev env.": {
    "localizeCachePath":"{{rootPath}}/buckets/tmp/cache/localize"
  }
```

