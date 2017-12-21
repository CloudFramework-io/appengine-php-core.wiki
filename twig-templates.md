CloudFramework supports [twig templates](https://twig.symfony.com/). Beside the common tags CloudFrameWork adds the following tags:
* `getConf('varname'), setConf('varname')`: read or set config vars.
* `session('varname')`: show session var name
* `system('varname')`: show system var name
* `isAuth()`: true if the user is Authenticated
* `l('dic_name','key_name')`: get the key_name form the dic name in the language defined. It requires to store a JSON file under `localize` directory with the name {LANG}_Core_{dic_name}.json and include inside `{"key_name":"localized value"}`
* `getLang()`: show the current lang active
* `setLang('lang')`: set the current lang active
* `getDataKey('varname')`: show a varname value previously assigned from logic with setDataKey('varname','value').
* `getAuthVar('varname')`: show a varname value previously assigned from logic with setAuthVar('varname','value').






