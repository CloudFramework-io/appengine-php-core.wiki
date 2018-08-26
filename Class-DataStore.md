# DataStore Class
This class has been created to handle DataStore entities in an easy way inside Google Platform.
The source code can be found in: [/src/class/DataStore.php](https://github.com/CloudFramework-io/appengine-php-core/blob/master/src/class/DataStore.php).

## Creating a DataStore object
You can create it through [Core.Models](https://github.com/CloudFramework-io/appengine-php-core/wiki/Class-Core.CoreModel)
```
// be sure you have a config var with the space name where to store data.
$this->core->config->set('DataStoreSpaceName',"<space_name_value>");
/** @var DataStore $dsEntities*/
$dsEntities = $this->core->model->getModelObject("<entity1_name>");
if ($this->core->model->error) { print_r ($this->core->model->errorMsg); exit; }
```
or directly using `$this->core->loadClass`.
```
$dsEntities = $this->core->loadClass('DataStore',["<entity_name>","<space_name>",(array)"<entity_structure>]))); 
```