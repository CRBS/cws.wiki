[htmlinputlink]: http://www.w3schools.com/tags/att_input_type.asp
This page describes how to map Task Parameters to HTML Input fields.  


Below is a Task Parameter extracted from a Task in JSON format.  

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

## Description of each field in Task Parameter

#### **type**
```JSON
{
    "type" : "text|number|file|hidden",
}
```
The **type** field defines the type of input the parameter requires.  

Currently supported types and what they mean:
* **text**  is a html input control of type [text][htmlinputlink]



* **number** is a html input control of type [number][htmlinputlink] 



* **file**



* **hidden**

