You can use Twig templates in CloudFramework normally with the extension: `.htm.twig`

This Twig templates follow the sintax defined in [twig.symfony.com](https://twig.symfony.com/doc/2.x/) and also there are extra features to interact with the CloudFrameworkPlatform

# Twig extra features
* `getConf('varname'), setConf('varname')`: read or set config vars.
* `session('varname')`: show session var name
* `system('varname')`: show system var name
* `isAuth()`: true if the user is Authenticated
* `l('dic_name','key_name')`: get the key_name form the dic name in the language defined. It requires to store a JSON file under `localize` directory with the name {LANG}_Core_{dic_name}.json and include inside `{"key_name":"localized value"}`
* `getLang()`: show the current lang active
* `setLang('lang')`: set the current lang active
* `getDataKey('varname')`: show a varname value previously assigned from logic with setDataKey('varname','value').
* `getAuthVar('varname')`: show a varname value previously assigned from logic with setAuthVar('varname','value').


