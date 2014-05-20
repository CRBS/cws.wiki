This page describes how to map Task Parameters to HTML Input fields.  


Below is a Task Parameter extracted from a Task in JSON format.  Below this example is a description of each field and what the values mean.

``` JSON
{
    "type" : "text|number|file|hidden",
    "displayName" : "Text to display next to field for user",
    "help" : "Tooltip to display for user",
    "maxLength" : 0,
    "validationHelp" : "Text to display upon validation failure",
    "validationType" : "digits|string|NUCLEOTIDEFASTA",
    "validationRegex" : null,
    "maxValue" : 0.0,
    "minValue" : 0.0,
    "delimiterValue" : null,
    "isAdvanced" : false,
    "isRequired" : true,
    "maxFileSize" : 20000000,
    "valueMap" : null,
    "name" : "examplefileparam",
    "value" : "/somepath"
  }
```


#### **type** field
```JSON
{
    "type" : "text|number|file|hidden",
}
```