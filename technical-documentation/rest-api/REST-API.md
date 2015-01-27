[5]: /CAMERA/cws/wiki/WorkspaceFile-REST-API
[6]: /CAMERA/cws/wiki/Workflow-REST-API
[7]: /CAMERA/cws/wiki/Job-REST-API
[8]: /CAMERA/cws/wiki/Authentication
# REST API

The CRBS Workflow Service REST API provides methods to create workflows, jobs, and workspace files as well as obtain a list of those objects.

## [Authentication][8]



### [Workflows][6]

### [Jobs][7]

### [WorkspaceFiles][5]

|  [WorkspaceFiles][5]                       | Example URL         |
|------------------------------|---------------------|
|[Get a list of Workspace Files](WorkspaceFile-REST-API#get-a-list-of-workspace-files)| /rest/workspacefiles <br/> /rest/workspacefiles?synced=true&owner=bob |
|[Get a Workspace File](WorkspaceFile-REST-API#get-a-workspace-file)| /rest/workspacefiles/1234 |
|[Create WorkspaceFile](WorkspaceFile-REST-API#create-workspacefile)| /rest/workspacefile |
|[Update WorkspaceFile](WorkspaceFile-REST-API#update-workspacefile)| /rest/workspacefiles/1234?size=2222 |
