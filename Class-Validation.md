# Validation Class
This class allows to validate information passed an array model for the validation. The normal way is to keep the models en JSON Files and use them for the validations.


Example of JSON:
```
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
/* @var $dv DataValidation */
$dv = $this->core->loadClass('DataValidation');
if(!$dv->validateModel($model,$data,$dictionaries,$all)) {
}
```