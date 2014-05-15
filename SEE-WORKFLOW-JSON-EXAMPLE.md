``` JSON
{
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
}
```