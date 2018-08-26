# DataStore Class
This class has been created to handle DataStore entities in an easy way inside Google Platform.
The source code can be found in: [/src/class/DataStore.php](https://github.com/CloudFramework-io/appengine-php-core/blob/master/src/class/DataStore.php).

This class has been optimised for Google:
* Google DataStore: [https://cloud.google.com/datastore/](https://cloud.google.com/datastore)
* Field limits in data store: [https://cloud.google.com/datastore/docs/concepts/limits](https://cloud.google.com/datastore/docs/concepts/limits) 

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
$dsEntities = $this->core->loadClass('DataStore',["<entity_name>","<space_name>",(array)"<entity_schema>]))); 
```
## entity_schema
Has to be an array with the following structure:
```
{
  "field_name_1":["type","options"],
  "field_name_2":["type","options"]
  ...
}
```
### types
* **key**: the automatic numeric key assigned by Datastore
* **keyname**: a manual key assigned in the programming
* **string**: String type. This string can be indexed in the options
* **integer**: Integer type
* **float**: Float type
* **list**: array of values. Indexed by default
* **emails**: Actually a list type but validating the emails in the programming
* **geo**: Geo type
* **date**: Actually a datetime UTC but transformed by the class
* **datetime**: datetime UTC
* **datetimeiso**: Actually a datetime UTC but transformed by the class
* **bool**: Boolean type
* **boolean**: alias of bool
* **json**: Actually a no indexed string (max 1Mb) but treated as JSON
* **zip**: Actually a no indexed string (max 1Mb) but zipped when it is stored
* **txt**: Actually a no indexed string (max 1Mb) stored in plain txt

### options
* null or empty: there is no options
* **index**: specify that the property has to be indexed (apply for string types)
* **{others_options}**: other options can be those specified in Validation Class to verify its content.