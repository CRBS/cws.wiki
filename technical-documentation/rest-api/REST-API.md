[5]: /CAMERA/cws/wiki/WorkspaceFile-REST-API
[6]: /CAMERA/cws/wiki/Workflow-REST-API
[7]: /CAMERA/cws/wiki/Job-REST-API
[8]: /CAMERA/cws/wiki/Authentication
[9]: http://en.wikipedia.org/wiki/Basic_access_authentication
[10]: http://en.wikipedia.org/wiki/Transport_Layer_Security
[kepler]: https://kepler-project.org/
# REST API

The CRBS Workflow Service REST API provides methods to create workflows, jobs, and workspace files as well as obtain a list of those objects.

### [Workflows][6]

[Workflows][6] represent [Kepler][kepler] workflows which are basically programs that perform some action.  To run a [Workflow][6] one creates a [Job][7].  

| Call | Example URL |
|------|-------------|
|[Create a Workflow](Workflow-REST-API#create-a-workflow) |  /rest/workflows |
|[Get a Workflow](Workflow-REST-API#get-a-workflow) | /rest/workflows/1234 |
|[Get a list of Workflows](Workflow-REST-API#get-a-list-of-workflows) | /rest/workflows |


### [Jobs][7]

A run of a [Workflow][6].  

| Call | Example URL |
|------|-------------|
|[Creates a Job](Job-REST-API#creates-a-job)| /rest/jobs |
|[Update a Job](Job-REST-API#update-a-job)| /rest/jobs/12345?status=Error |
|[Get a Job](Job-REST-API#get-a-job)| /rest/jobs/1234 |
|[Get a list of Jobs](Job-REST-API#get-a-list-of-jobs)| /rest/jobs |


### [WorkspaceFiles][5]

Represents a file or directory of data on the system.  These can be created directly or are output from a [Job][7]

|  Call                      | Example URL         |
|------------------------------|---------------------|
|[Get a list of Workspace Files](WorkspaceFile-REST-API#get-a-list-of-workspace-files)| /rest/workspacefiles <br/> /rest/workspacefiles?synced=true&owner=bob |
|[Get a Workspace File](WorkspaceFile-REST-API#get-a-workspace-file)| /rest/workspacefiles/1234 |
|[Create WorkspaceFile](WorkspaceFile-REST-API#create-workspacefile)| /rest/workspacefile |
|[Update WorkspaceFile](WorkspaceFile-REST-API#update-workspacefile)| /rest/workspacefiles/1234?size=2222 |

## [Authentication][8]

CRBS Workflow Service uses [Basic HTTP Authentication][9] over [SSL][10] for authentication.  Please [click here][8] for more information.