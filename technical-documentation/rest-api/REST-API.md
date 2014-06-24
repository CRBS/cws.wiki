[1]: /CAMERA/cws/wiki/Workflow-Json
[2]: /CAMERA/cws/wiki/Task-Json
[3]: http://en.wikipedia.org/wiki/Unix_time
[4]: /CAMERA/cws/wiki/WorkspaceFile-Json
[5]: /CAMERA/cws/wiki/rest-api/WorkspaceFile-REST-API
[6]: /CAMERA/cws/wiki/rest-api/Workflow-REST-API
[7]: /CAMERA/cws/wiki/rest-api/Task-REST-API
# REST API

The CRBS Workflow Service REST API provides methods to create workflows and tasks as well as obtain a list of those objects.

**Every REST call below requires the following 2 query parameters to be appended to the URL as part of the authentication.**
* *userlogin* -- Your login
* *usertoken* -- A unique token string

**Every REST call can also optionally take this query parameter which lets the caller perform an operation on behalf of another user.**

 * *runasuser* -- login of user to perform the operation as.  The authentication still relies on values of **userlogin** and **usertoken**.  This is useful for web gateways running jobs for other users


### [WorkspaceFiles][5]

### [Workflows][6]

### [Tasks][7]


