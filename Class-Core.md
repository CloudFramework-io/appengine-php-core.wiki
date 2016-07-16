# Core Class System 
The main Class and other basic classes are hosted in Core.php file. Core includes several objects inside to facilitate the application developments.

This Core class normally is accessed as `$this->core` and core includes several objects

Those objects are:
 * $this->core->__p  = new Performance();
 * $this->core->session  = new Session();
 * $this->core->system  = new System($root_path);
 * $this->core->logs  = new Loggin();
 * $this-core->errors= new Loggin();
 * $this->core->is = new Is();
 * $this->core->cache = new Cache();
 * $this->core->security = new Security($this);
 * $this->core->user = new User($this);
 * $this->core->config = new Config($this, __DIR__ . '/config.json');
 * $this->core->request = new Request($this);
 * $this->core->localization = new Localization($this);


## Methods
This class support the following methods.
### $core->system->urlRedirect($url,$dest='')
It sends a header("Location: $dest") passing the URI from the URL. 
```
If $dest=='' Then
 if the current URL != $url then redirect to $url
If $dest!='' Then
 if the current URL == $url then redirect to $dest
```
_The redirection pass the GET vars.. ?var1=value1&var2=value2..._