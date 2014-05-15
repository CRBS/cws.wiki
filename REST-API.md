# REST API

### Create a Workflow

To create a Workflow make a **POST** command to *URL*/rest/workflows setting the **Content-Type** to **application/json**

Example **CURL** call:

```
curl -X POST -H "Content-Type: application/json" \
-d 'SEE WORKFLOW JSON EXAMPLE' \ 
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


### Get a list of Workflows

### Create a Task

### Update a Task

### Get a Task

### Get a list of Tasks