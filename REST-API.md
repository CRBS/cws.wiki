[1]: /CAMERA/cws/wiki/Workflow-Json
# REST API

The CRBS Workflow Service REST API provides methods to create workflows and tasks as well as obtain a list of those objects.


## Create a Workflow

Creates a new Workflow.  Upon success a [Json][1] representation of the Workflow is returned with **id** set.  

##### Method: `POST`   
##### Path: `/rest/workflows`
##### Content-Type: `application/json`
##### Return: `Json representation of Workflow with id set`
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:

``` bash
curl -X POST -H "Content-Type: application/json" \
-d '{"name":"wf9","id":9,"parameters":[{"type":null,"hidden":false,"displayName":"displayP","required":false,"valueMap":null,"help":null,"delimiterValue":null,"validationType":null,"advanced":false,"validationHelp":null,"maxValue":0.0,"minValue":0.0,"maxLength":0,"validationRegex":null,"maxFileSize":0,"name":"pname","value":"theValue"},{"type":null,"hidden":false,"displayName":"displayP2","required":false,"valueMap":null,"help":null,"delimiterValue":null,"validationType":null,"advanced":false,"validationHelp":null,"maxValue":0.0,"minValue":0.0,"maxLength":0,"validationRegex":null,"maxFileSize":0,"name":"pname2","value":"theValue2"}],"description":"workflow 9"}' \ 
https://crbsworkflow.appspot.com/rest/workflows
```

Response is a json representation of the **Workflow** with the **Id** set as shown below:

``` JSON
{
  "name" : "Example Workflow",
  "id" : 5722646637445120,
  "parameters" : [ {
    "name" : "examplenumberparam",
    "value" : "25",
    "type" : "number",
    "displayName" : "Example Number Param",
    "valueMap" : null,
    "isAdvanced" : false,
    "isRequired" : false,
    "delimiterValue" : null,
    "validationType" : "digits",
    "validationHelp" : "Must be set to a whole number between 1 and 50000",
    "maxValue" : 50000.0,
    "minValue" : 1.0,
    "maxLength" : 0,
    "validationRegex" : null,
    "maxFileSize" : 0,
    "help" : "Sets the upper limit on number of database  sequences to show alignments. Maximum allowed value is 50,000."
  }, {
    "name" : "examplestringparam",
    "value" : "false",
    "type" : "text",
    "displayName" : "Example String Param",
    "valueMap" : null,
    "isAdvanced" : false,
    "isRequired" : false,
    "delimiterValue" : null,
    "validationType" : "string",
    "validationHelp" : null,
    "maxValue" : 0.0,
    "minValue" : 0.0,
    "maxLength" : 0,
    "validationRegex" : "^false|true$",
    "maxFileSize" : 0,
    "help" : "With this option set to true you can cut and paste a FASTA sequence in \nupper case characters and denote areas you would like filtered with lower case. \nThis allows you to customize what is filtered from the sequence during the \ncomparison to the BLAST databases"
  } ],
  "version" : 1,
  "description" : "This is an example workflow that can be used as a template\n\nThe Blue text in the \"Workflow Name\" box sets the name of the workflow.\n\nThe Blue text in the \"Release Notes\" box sets release notes for the workflow.\n\nThis text is the description for the workflow.  \n\n\n",
  "parentWorkflow" : null,
  "createDate" : 1400178114235,
  "releaseNotes" : "-- Some new feature\n\n-- Fixes here"
}

```


### Get a Workflow

Use the following **GET** call to get a single Workflow

```
curl -X GET \ 
https://crbsworkflow.appspot.com/rest/workflows/1
```

Returns this JSON which represents the Workflow

```JSON
{"name":"wf1",
 "id":1,
 "parameters":[{"type":null,
                "hidden":false,
                "displayName":"displayP",
                "required":false,
                "valueMap":null,
                "help":null,
                "delimiterValue":null,
                "validationType":null,
                "advanced":false,
                "validationHelp":null,
                "maxValue":0.0,
                "minValue":0.0,
                "maxLength":0,
                "validationRegex":null,
                "maxFileSize":0,
                "name":"pname",
                "value":"theValue"},
               {"type":null,
                "hidden":false,
                "displayName":"displayP2",
                "required":false,
                "valueMap":null,
                "help":null,
                "delimiterValue":null,
                "validationType":null,
                "advanced":false,
                "validationHelp":null,
                "maxValue":0.0,
                "minValue":0.0,
                "maxLength":0,
                "validationRegex":null,
                "maxFileSize":0,
                "name":"pname2",
                "value":"theValue2"}],
 "description":"workflow 1"
}
```


## Get a list of Workflows

```
curl -X GET https://crbsworkflow.appspot.com/rest/workflows
```

``` JSON
[{
  "id" : 10,
  "name" : "workflowname",
  "createDate" : 1400194264631,
  "version" : 2,
  "description" : "Contains description of workflow displayable to the user",
  "releaseNotes" : "Contains release notes for this release of Workflow",
  "parameters" : [ {
    "name" : "foo",
    "value" : "initial value to put in text field",
    "type" : "text",
    "displayName" : "Example text field parameter",
    "help" : "Tooltip information goes here.\nThis Parameter is a basic html text field.\nDisplayName is the label that should be shown\nto the user\n",
    "maxLength" : 50,
    "validationHelp" : "Text to display to user if validation fails",
    "validationType" : "string",
    "validationRegex" : "^cheese|wine$",
    "maxValue" : 0.0,
    "minValue" : 0.0,
    "isAdvanced" : false,
    "isRequired" : false,
    "delimiterValue" : null,
    "maxFileSize" : 0,
    "valueMap" : null
  }, {
    "name" : "bar",
    "value" : "7",
    "type" : "number",
    "displayName" : "Bar",
    "help" : "Tooltip goes here.  This is just a number field",
    "maxLength" : 0,
    "validationHelp" : null,
    "validationType" : null,
    "validationRegex" : null,
    "maxValue" : 100.0,
    "minValue" : 0.0,
    "isAdvanced" : false,
    "isRequired" : false,
    "delimiterValue" : null,
    "maxFileSize" : 0,
    "valueMap" : null
  } ],
  "parentWorkflow" : null
}]
```


## Create a Task

## Update a Task

## Get a Task

## Get a list of Tasks