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
