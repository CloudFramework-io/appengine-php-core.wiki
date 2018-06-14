CloudFrameWork include $this->core->models as class of *CoreModel*. It has been created to facilitate the interaction with Database tables and Datastore entities.

Normally you define the models in a JSON file with the following structure:
```
{
   "DataBaseTables": {
      "<table1_name>":{
         "model": {...}
      }
   },
   "DataStoreEntities": {
      "<entity1_name>":{
         "model": {...}
      }
   }
}
```
And you can read this model with the following sentence:
```
   $this->core->model->readModels('path_to_json_file');
   if($this->core->model->error) print_r($this->core->model->errorMsg);
```