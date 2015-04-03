# DeleteWorkspaceFileReport Json

Below is an example of a DeleteWorkspaceFileReport.  Under the example is a description of every field.

```Json
{
  "id":1231324123,
  "reason":"WorkspaceFile (5629499534213120) not found",
  "successful":false
}
```

# Description of fields

### id

Id of WorkspaceFile that was being interacted with.

### reason

This field will contain a string describing the reason of the failure and should only contain data if **successful** field is set to **false**

### successful

**true** for successful deletion **false** otherwise.