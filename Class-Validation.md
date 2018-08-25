# Validation Class
This class allows to validate information (even to transform it) taking an array `$model` for the validation and an array `$data` with information to validate it. The normal way is to keep the models en JSON Files and use them for the validations.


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
DataValidation::validateModel(array $mode,array &$data,array $dictionaries=null,$all=true))
```

* if `$all` is `true`,  the validation will be applied for those fields that exist in $model allowing missing fields in $data if those fields have `optional` in validation.

* If `$all` is `false`, the validation only will be applied for those fields that exist in $data or for those that are `mandatory` in the model.


 or for those that are `mandatory` in the model

## Types for validations
Each field has to define a 'type' attribute with the following types: 
```
    case "string": return is_string($data);
    case "integer": if(strval(intval($data))===strval($data)) $data=intval($data);return is_integer($data);
    case "float": if(strval(floatval($data))===strval($data)) $data=floatval($data);return is_float($data);
    case "model": return is_array($data) && !empty($data);
    case "json": return is_string($data) && is_object(json_decode($data));
    case "name": return $this->validateName($key,$data);
    case "ip": return filter_var($data,FILTER_VALIDATE_IP);
    case "url": return filter_var($data,FILTER_VALIDATE_URL);
    case "email": return is_string($data) && $this->validateEmail($key,"email",$data);
    case "emails": return is_array($data) && $this->validateEmail($key,"email",$data);
    case "phone": return is_string($data);
    case "zip": return is_string($data);
    case "keyname": return is_string($data);
    case "date": return $this->validateDate($data);
    case "datetime": return $this->validateDateTime($data);
    case "datetimeiso": return $this->validateDateTimeISO($data);
    case "currency": return is_float($data);
    case "boolean": return is_bool($data);
    case "array": return is_array($data);
    case "list": return is_array($data);
```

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
* `regex_match:{value}`: validate data based in the regular expression
* `allownull`: allow null|empty values for a specific field
 
