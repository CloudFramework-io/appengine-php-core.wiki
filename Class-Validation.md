# Validation Class
This class allows to validate information passed an array model for the validation. The normal way is to keep the models en JSON Files and use them for the validations.


Example of Coding:
```
file.json
{ "FormValidationModel": 
   {
    "field1": { "type":"string","validation":"maxlength:30|minlength:2"},
    "field2": { "type":"integer","validation":"optional"}
    "field3": { "type":"model",
        "fields": {
            "address": { "type": "string", "validation": "maxlength:250|trim"},
            "city": { "type": "string", "validation": "maxlength:50|trim"},
            "zip": { "type": "string", "validation": "maxlength:14|trim"},
            "state": { "type": "string", "validation": "maxlength:50|trim"},
            "isoCountry": { "type": "string", "validation": "fixlength:2|tolowercase|dictionary:countriesISO2Codes"}
       }
   }
}
```

## 
```
Validate.php
$models = json_decode(file_get_contents('file.json'),true);
$data = ['field1'=>'Hola','field2'=>2,'field3'=>['address'='C/Feliciano','city'=>'Madrid','zip'=>'28001','state'=>'Madrod','isoCountry'=>'es']];
$dictionary['countriesISO2Codes'] = ['es'=>'Spain','fr'=>'France',...];

/* @var $dv DataValidation */
$dv = $this->core->loadClass('DataValidation');
if(!$dv->validateModel($models['FormValidationModel'],$data,$dictionaries,true)) {
    echo "error in field ".$dv->field.": ". $dv->errorMsg;
}
```
## validateModel method
```
DataValidation::validateModel(array Model,array Data $data,array $dictionaries=null,$all=true))
```

If `all` is `false`, the validation only will be applied for those fields that exist in $data or for those that are `mandatory` in the model.

## Types for validations
Each field has to define a 'type' attribute with the following types: `"string", "integer", "model", "json", "name", "ip", "url", "email", "phone", "zip", "keyname", "date", "datetime", "datetimetz", "currency", "boolean", "array", "float"`

If we need to define a submodel the `type` to use is `model` and the submodel will be defined in the attribute `fields`.

Especial contents accepted for certain types:
* `date, datetime`: accept `'now'` as a value;

If the type passed into the array of data does not match with the type of the model, the validation will not pass.

## Validations and tranformations supported
Each field also can have an optional attribute call 'validation' containing validations commands or tranformations commands separated by '|':
* `optional`: indicates that this field could be received or not..
* `mandatory`: indicates that this field always have to exist
* `maxlength:{integer}`: max length of the field content
* `minlength:{integer}`: min length of the field content
* `fixlength:{integer}`: fix length of the field content
* `excludeifexist:{fieldname}`: this field can not exist if {fieldname} is passed in the array of data
* `dictionary:{index}`: search in the array passed in the third parameter of `validateModel` method an index containing an array where exist an index with the same value than the content.
* `trim`: trim the content
* `tolowercase`: change the content to lower case
* `touppercase`: change the content to upper case
* `forcevalue:{value}`: always set this value to the field
* `defaultvalue:{value}`: set this value to the field if it is `empty` and is not `optional`

 
