[1]: /CAMERA/cws/wiki/Workflow-Json
[2]: /CAMERA/cws/wiki/Task-Json
[3]: http://en.wikipedia.org/wiki/Unix_time
[4]: /CAMERA/cws/wiki/WorkspaceFile-Json
# REST API

The CRBS Workflow Service REST API provides methods to create workflows and tasks as well as obtain a list of those objects.

**Every REST call below requires the following 2 query parameters to be appended to the URL as part of the authentication.**
* *userlogin* -- Your login
* *usertoken* -- A unique token string

**Every REST call can also optionally take this query parameter which lets the caller perform an operation on behalf of another user.**

 * *runasuser* -- login of user to perform the operation as.  The authentication still relies on values of **userlogin** and **usertoken**.  This is useful for web gateways running jobs for other users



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

## Create a Task

Creates a Task

##### Method: `POST`   
##### Path: `/rest/tasks?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>`
##### Content-Type: `application/json`
##### Content:

[Json][2] representation of Task.  If create date is not set, it is set to time of insert.  A Workflow must be set in Task with at least the **id** field set.  

##### Return: `Json representation of Task with id set` [Example return][2]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X POST -H "Content-Type: application/json" \
-d '{
  "id" : null,
  "name" : "some task",
  "owner" : "someuser",
  "status" : "Running",
  "createDate" : 1400194264639,
  "submitDate" : 1400194264639,
  "startDate" : 1400194264639,
  "finishDate" : 1400194264639,
  "downloadURL" : "http://foo.com/asdflkj",
  "estimatedCpuInSeconds" : 5345,
  "estimatedDiskInBytes" : 234234234,
  "estimatedRunTime" : 334343,
  "hasJobBeenSubmittedToScheduler" : false,
  "jobId" : "12322",
  "parameters" : [ {
    "name" : "param1",
    "value" : "some value"
  } ],
  "workflow" : {
    "id" : 10,
    "parentWorkflow" : null
  }
}' \ 
https://crbsworkflow.appspot.com/rest/tasks?userlogin=bob&usertoken=23490fsdf890sdf0
```

## Update a Task

Updates a Task using Query Parameters attached to end of URL.  

##### Method: `POST`   
##### Path: `/rest/tasks/<TASK ID>?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>&status=[]&estcpu=[]&estruntime=[]&estdisk=[]&submitdate=[]&startdate=[]&finishdate=[]&submittedtosched=[]&jobid=[]`
##### Content-Type: `application/json`
##### Content:

Just pass **{}** since the **id** of the Task is passed in the URL.  

##### Query Parameters:

* **status** Sets status of Task
* **estcpu** Sets estimated CPU in seconds needed to complete this task
* **estruntime** Sets estimated walltime of task in seconds
* **estdisk**  Sets estimated disk that will be consumed in bytes
* **submitdate** Sets Task submit date.  Should be milliseconds since [Epoch][3]
* **startdate** Sets Task start date.  Should be milliseconds since [Epoch][3]
* **finishdate** Sets Task Finish date.  Should be milliseconds since [Epoch][3]
* **submittedtosched** Set to true if Task has been submitted to cluster or false if not.
* **jobid** Sets the cluster job id
* **downloadurl**

##### Return: `Json representation of Task with changes` [Example return][2]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X POST -H "Content-Type: application/json" \
-d '{}' \ 
https://crbsworkflow.appspot.com/rest/tasks/123234?userlogin=bob&usertoken=23490fsdf890sdf0&status=Error&estcpu=123&estruntime=4444&estdisk=234234&submitdate=1400201297000&startdate=1400201297000&finishdate=1400201297000&submittedtosched=true&jobid=34545
```

## Get a Task

Obtains a single Task in [Json][2] format by **id**

##### Method: `GET`   
##### Path: `/rest/tasks/<TASK ID>?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>`
##### Content-Type: `application/json`
##### Return: `Json representation of Task` [Example return][2]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X GET \ 
https://crbsworkflow.appspot.com/rest/tasks/1?userlogin=bob&usertoken=23490fsdf890sdf0
```

## Get a list of Tasks

Obtains a list of Tasks in [Json][2] format.  The list can be filtered by parameters added to the URL.

##### Method: `GET`   
##### Path: `/rest/tasks/<TASK ID>?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>&status=[]&owner=[]&noparams=[]&noworkflowparams=[]&notsubmittedtoscheduler=[]`
##### Content-Type: `application/json`
##### Query Parameters:
* **status** Only return tasks matching status
* **owner** Only return tasks matching owner
* **noparams** If set to true omit Parameters for Task
* **noworkflowparams** If set to true omit Parameters in Workflow
* **notsubmittedtoscheduler** If set to true return Tasks that have **NOT** been submitted to cluster for processing

##### Return: `Json representation of Task` [Example return][2]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X GET \ 
https://crbsworkflow.appspot.com/rest/tasks/1?userlogin=bob&usertoken=23490fsdf890sdf0&status=Running&owner=bob&noparams=true&noworkflowparams=true&notsubmittedtoscheduler=true
```

## Get a list of Workspace Files

Obtains a list of WorkspaceFiles in [Json][4] format.  

##### Method: `GET`   
##### Path: `/rest/workspacefiles?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>&synced=[]`
##### Content-Type: `application/json`
##### Query Parameters:

* **synced**  If set to **true** returns only [WorkspaceFiles][4] that have been synchronized to cluster (valid values **true**|**false**)

##### Return: `Json representation of WorkspaceFiles [Example return][4]`
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X GET \ 
https://crbsworkflow.appspot.com/rest/workspacefiles?userlogin=bob&usertoken=23490fsdf890sdf0&synced=true
```

## Get a Workspace File

Obtains a single WorkspaceFile in [Json][4] format.  An optional parameter causes inclusion of upload URL that can be used to a upload a file, see **Query Parameters** below.

##### Method: `GET`   
##### Path: `/rest/workspacefiles/<WORKSPACEFILE ID>?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>&adduploadurl=[]`
##### Content-Type: `application/json`
##### Query Parameters:

* **adduploadurl** Set to **true** will result in **uploadurl** to be set in resulting [Json][4] which can be **POSTED** to for file upload

##### Return: `Json representation of WorkspaceFile [Example return][4]`
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X GET \ 
https://crbsworkflow.appspot.com/rest/workspacefiles/1?userlogin=bob&usertoken=23490fsdf890sdf0&adduploadurl=true
```
