CloudFrameWork include $this->core->models as class of *CoreModel*. It has been created to facilitate the interaction with Database tables and Datastore entities.

Normally you define the models in a JSON file with the following structure:
```
{
   "DataBaseTables": {
      "<table1_name>":{
         "model": {
           "field1":["<field_type>","<field_options>"],
           "field2":["<field_type>","<field_options>"],
           ...
           }
      }
   },
   "DataStoreEntities": {
      "<entity1_name>":{
         "model": {
           "field1":["<field_type>","<field_options>"],
           "field2":["<field_type>","<field_options>"],
           ...
           }
      }
   }
}
```
And you can read this model with the following sentence:
```
   $this->core->model->readModels('path_to_json_file');
   if($this->core->model->error) print_r($this->core->model->errorMsg);
```
or
```
   $file_data = json_decode(file_get_contents('path_to_json_file'),true);
   $this->core->model->processModels(file_data);
   if($this->core->model->error) print_r($this->core->model->errorMsg);
```
## Datastore
To handle DataStore entities you have to define the model, process it and then create a Datastore object to handle the entity.

### Defining the model
```
{
   "DataStoreEntities": {
      "<entity1_name>":{
         "model": {
           "field1":["<field_type>","<field_option1>|<field_option2>.."],
           "field2":["<field_type>"],
           ...
           }
      }
   }
}
```

**"<field_type>"** can be:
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

**"<field_options>"** can not be present, but if it is you have to separate the options by '|' symbol:
* **index**: specify that the property has to be indexed (apply for string types)
* **{others_options}**: other options can be those specified in Validation Class to verify its content.

### Creating the object
Once you have read the models then you can create a DataStore Object:
```
// be sure you have a config var with the space name where to store data.
$this->core->config->set('DataStoreSpaceName',"<space_name_value>");
/** @var DataStore $dsEntities*/
$dsEntities = $this->core->model->getModelObject("<entity1_name>");
if ($this->core->model->error) { print_r ($this->core->model->errorMsg); exit; }
```
Now you have a Datastore object to handle the entities. This object is of [Class DataStore](https://github.com/CloudFramework-io/appengine-php-core/wiki/Class-DataStore)
 
### More info
* Google DataStore: [https://cloud.google.com/datastore/](https://cloud.google.com/datastore)
* Field limits in data store: [https://cloud.google.com/datastore/docs/concepts/limits](https://cloud.google.com/datastore/docs/concepts/limits)