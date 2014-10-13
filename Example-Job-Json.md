[1]: /CAMERA/cws/wiki/Job-REST-API#create-a-job
[2]: /CAMERA/cws/wiki/Authentication#running-on-behalf-of-another-user

### Minimal Example Job Json
This JSON is the absolute minimum parameters that can be submitted.  It assumes the caller is running a Workflow that has **no** parameters

``` JSON
{
  "name":"blah",
  "owner":"smith",
  "workflow":{
    "id":12345
  }
}
```
At a minimum the following parameters above must be set
* **name**
 * Needs to be a non null string.  All Jobs must have a name.
* **owner**
 * All jobs need an owner and that owner when set via [create a job][1] REST call must match [runasuser][2]
* **workflow** and **id**
 * **id** under **workflow** field must be set to an existing workflow.



### Example Job Json with some parameters

Below is example JSON for a job with a few parameters.

``` JSON
{
  "name":"blah",
  "owner":"smith",
  "parameters" : [ {
    "name" :"exampletext",
    "value" : "blah"  
  }, {
    "name":"examplecheckbox",
    "value":"false"
  }, {
    "name":"examplefile",
    "value":"1234213",
    "isWorkspaceId":"true"
  } ],
  "workflow":{
    "id":12345
  }
}
```
**NOTE:** **isWorkspaceId** has a default value of **false** so it can be omitted unless it needs to be set to **true** as in the case with the **examplefile** parameter above.  