[4]: /CAMERA/cws/wiki/WorkspaceFile-Json

## Get a list of Workspace Files

Obtains a list of WorkspaceFiles in [Json][4] format.

##### Method: `GET`
##### Path: `/rest/workspacefiles?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>&synced=[]`
##### Content-Type: `application/json`
##### Query Parameters:

* **synced**  If set to **true** returns only [WorkspaceFiles][4] that have been synchronized to cluster (valid values **true**|**false**)

##### Return: `Json representation of WorkspaceFiles` [Example return][4]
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

##### Return: `Json representation of WorkspaceFile` [Example return][4]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X GET \
https://crbsworkflow.appspot.com/rest/workspacefiles/1?userlogin=bob&usertoken=23490fsdf890sdf0&adduploadurl=true
```

