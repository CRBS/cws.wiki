[1]: /CAMERA/cws/wiki/Workflow-Json
[2]: /CAMERA/cws/wiki/Task-Json
[3]: http://en.wikipedia.org/wiki/Unix_time
[4]: /CAMERA/cws/wiki/WorkspaceFile-Json
[5]: /CAMERA/cws/wiki/WorkspaceFile-REST-API
[6]: /CAMERA/cws/wiki/Workflow-REST-API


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

