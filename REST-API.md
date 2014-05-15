# REST API

### Create a Workflow

```
curl -X POST -H "Content-Type: application/json" \
-d 'See Workflow JSON' \ 
https://crbsworkflow.appspot.com/rest/workflows
```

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
  }, {
    "name" : "CWS_outputdir",
    "value" : "/tmp",
    "type" : "hidden",
    "displayName" : "CWS_outputdir",
    "valueMap" : null,
    "isAdvanced" : false,
    "isRequired" : false,
    "delimiterValue" : null,
    "validationType" : null,
    "validationHelp" : null,
    "maxValue" : 0.0,
    "minValue" : 0.0,
    "maxLength" : 0,
    "validationRegex" : null,
    "maxFileSize" : 0,
    "help" : null
  }, {
    "name" : "CWS_user",
    "value" : "user",
    "type" : "hidden",
    "displayName" : "CWS_user",
    "valueMap" : null,
    "isAdvanced" : false,
    "isRequired" : false,
    "delimiterValue" : null,
    "validationType" : null,
    "validationHelp" : null,
    "maxValue" : 0.0,
    "minValue" : 0.0,
    "maxLength" : 0,
    "validationRegex" : null,
    "maxFileSize" : 0,
    "help" : null
  }, {
    "name" : "CWS_taskname",
    "value" : "taskname",
    "type" : "hidden",
    "displayName" : "CWS_taskname",
    "valueMap" : null,
    "isAdvanced" : false,
    "isRequired" : false,
    "delimiterValue" : null,
    "validationType" : null,
    "validationHelp" : null,
    "maxValue" : 0.0,
    "minValue" : 0.0,
    "maxLength" : 0,
    "validationRegex" : null,
    "maxFileSize" : 0,
    "help" : null
  }, {
    "name" : "examplefileparam",
    "value" : "/somepath",
    "type" : "file",
    "displayName" : "Example File Param",
    "valueMap" : null,
    "isAdvanced" : false,
    "isRequired" : true,
    "delimiterValue" : null,
    "validationType" : "NUCLEOTIDEFASTA",
    "validationHelp" : "Must be set to an uncompressed file less then 20 megabytes\n in size in a fasta format compatible with\n blastn: http://www.ncbi.nlm.nih.gov/blast/fasta.shtml",
    "maxValue" : 0.0,
    "minValue" : 0.0,
    "maxLength" : 0,
    "validationRegex" : null,
    "maxFileSize" : 20000000,
    "help" : "Query sequence(s) in fasta format to be used for a BLAST seach."
  } ],
  "version" : 1,
  "description" : "This is an example workflow that can be used as a template\n\nThe Blue text in the \"Workflow Name\" box sets the name of the workflow.\n\nThe Blue text in the \"Release Notes\" box sets release notes for the workflow.\n\nThis text is the description for the workflow.  \n\n\n",
  "parentWorkflow" : null,
  "createDate" : 1400178114235,
  "releaseNotes" : "-- Some new feature\n\n-- Fixes here"
}

```

### Get a Workflow

### Get a list of Workflows

### Create a Task

### Update a Task

### Get a Task

### Get a list of Tasks