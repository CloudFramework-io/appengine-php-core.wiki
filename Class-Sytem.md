# Class System 
This Class is in Core.php file and it exists to facilitate the interaction with the system.
You can access to this class through $core->system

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