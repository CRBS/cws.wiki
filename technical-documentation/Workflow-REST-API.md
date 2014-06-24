[1]: /CAMERA/cws/wiki/Workflow-Json
[2]: /CAMERA/cws/wiki/Task-Json
[3]: http://en.wikipedia.org/wiki/Unix_time
[4]: /CAMERA/cws/wiki/WorkspaceFile-Json
[5]: /CAMERA/cws/wiki/WorkspaceFile-REST-API

## Create a Workflow

Creates a new Workflow.  Upon success a [Json][1] representation of the Workflow is returned with **id** set.  

##### Method: `POST`   
##### Path: `/rest/workflows?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>`
##### Content-Type: `application/json`
##### Content: 

[Json][1] representation of workflow.  If version is 0 or less it is set to 1.  If workflow has id then a lookup is done to see if it exists already.  If the workflow already exists this workflow is given a new id and the old id is set as parent.  The version is also incremented by one.  If create date is not set, it is set to time of insert.

##### Return: `Json representation of Workflow with id set` [Example return][1]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X POST -H "Content-Type: application/json" \
-d '{"name":"wf9","id":9,"parameters":[{"type":null,"hidden":false,"displayName":"displayP","required":false,"valueMap":null,"help":null,"delimiterValue":null,"validationType":null,"advanced":false,"validationHelp":null,"maxValue":0.0,"minValue":0.0,"maxLength":0,"validationRegex":null,"maxFileSize":0,"name":"pname","value":"theValue"},{"type":null,"hidden":false,"displayName":"displayP2","required":false,"valueMap":null,"help":null,"delimiterValue":null,"validationType":null,"advanced":false,"validationHelp":null,"maxValue":0.0,"minValue":0.0,"maxLength":0,"validationRegex":null,"maxFileSize":0,"name":"pname2","value":"theValue2"}],"description":"workflow 9"}' \ 
https://crbsworkflow.appspot.com/rest/workflows?userlogin=bob&usertoken=23490fsdf890sdf0
```

## Get a Workflow

Obtains a single Workflow in [Json][1] format

##### Method: `GET`   
##### Path: `/rest/workflows/<WORKFLOW ID>?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>`
##### Content-Type: `application/json`
##### Return: `Json representation of Workflow` [Example return][1]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X GET \ 
https://crbsworkflow.appspot.com/rest/workflows/1?userlogin=bob&usertoken=23490fsdf890sdf0
```

## Get a list of Workflows

Gets a list of Workflows in [Json][1] format.  

##### Method: `GET`   
##### Path: `/rest/workflows?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>`
##### Content-Type: `application/json`
##### Return: `Json representation of Workflows` [Example return][1]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X GET \ 
https://crbsworkflow.appspot.com/rest/workflows?userlogin=bob&usertoken=23490fsdf890sdf0
```

