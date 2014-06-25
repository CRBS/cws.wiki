[4]: /CAMERA/cws/wiki/WorkspaceFile-Json
[5]: /CAMERA/cws/wiki/Posting-workspace-file-to-upload-url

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

## Create WorkspaceFile

Creates a new WorkspaceFile.  Upon success a [Json][4] representation of the WorkspaceFile is returned with **id** set and depending on **query parameters** set the **uploadURL** is also set.  The caller can then post the file to this url setting the id to workspace id. [See for example][5]

##### Method: `POST`   
##### Path: `/rest/workspacefile?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>&adduploadurl=[]`
##### Content-Type: `application/json`
##### Content: 

[Json][4] representation of WorkspaceFile.  If create date is not set it is set to time of insert.  The **id** is ignored at present

##### Return: `Json representation of WorkspaceFile with id set` [Example return][4]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X POST -H "Content-Type: application/json" \
-d '{"createDate" : null,"description" : "text about file","blobKey" : null,"md5" : null,"deleted" : false, "dir" : false, "sourceTaskId" : null, "uploadURL" : null, "owner" : "bob", "id" : null, "type" : "png", "path" : null, "name" : "foo.png", "size" : 123123}' https://crbsworkflow.appspot.com/rest/workspacefiles?userlogin=bob&usertoken=23490fsdf890sdf0
```
## Update WorkspaceFile

Updates an existing WorkspaceFile.  At the moment update lets caller update the **path** via a **query parameter**

##### Method: `POST`   
##### Path: `/rest/workspacefiles/<WORKSPACEFILE_ID>?userlogin=<LOGIN USERNAME>&usertoken=<TOKEN STRING>&path=[]`
##### Content-Type: `application/json`
##### Content: 

None

##### Query Parameters:

* **path** Set to path where file resides on cluster or null if file is not synchronized

##### Return: `Json representation of WorkspaceFile with path` [Example return][4]
##### Error: `Returns 500 Internal Service Error`

Example **CURL** call:
``` bash
curl -X POST -H "Content-Type: application/json" \
-d '{}' https://crbsworkflow.appspot.com/rest/workspacefiles/1?userlogin=bob&usertoken=23490fsdf890sdf0&path=%2Fhome%2Ffoo%2Ffoo.png
```

