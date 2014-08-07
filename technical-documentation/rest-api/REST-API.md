[5]: /CAMERA/cws/wiki/WorkspaceFile-REST-API
[6]: /CAMERA/cws/wiki/Workflow-REST-API
[7]: /CAMERA/cws/wiki/Job-REST-API
[8]: http://en.wikipedia.org/wiki/Basic_access_authentication
# REST API

The CRBS Workflow Service REST API provides methods to create workflows, jobs, and workspace files as well as obtain a list of those objects.

## Authentication

CRBS Workflow Service REST API authenticates each request by validating a **user login** and **user token** passed with each request.  These values can be passed via [Basic HTTP Authentication][8] or by Query Parameters.  Both approaches are described below.

### Basic HTTP Authentication **(Not implemented yet!!!)**
  In this mode the **user login** is extracted from the **user** part of the [Basic HTTP Authentication][8] string and the **user token** is extracted from the **password** part.  This mode is checked first and if
found no attempt is made at **Query Parameter Authentication**

### Query Parameter Authentication
  In this mode the **user login** and **user token** are set via query parameters appended to the URL. If
**Query Parameter Authentication** is used then the following two parameters must be set:

* *userlogin* -- Your login
* *usertoken* -- A unique token string

#### Running on behalf of another user

Every REST call can also optionally take the following query parameter which lets the caller perform an operation on behalf of another user.

 * *runasuser* -- login of user to perform the operation as.  The authentication still relies on values of **userlogin** and **usertoken**.  This is useful for web gateways running jobs for other users.  

**NOTE:** If *runasuser* is added as a query param, but the user is not authorized to perform tasks as that user, all service calls will fail


### [WorkspaceFiles][5]

### [Workflows][6]

### [Jobs][7]


