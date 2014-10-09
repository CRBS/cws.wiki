``` Json
{
  "id" : null,
  "name" : "some job",
  "owner" : "someuser",
  "status" : "Running",
  "createDate" : 1406140514438,
  "submitDate" : 1406140514438,
  "startDate" : 1406140514438,
  "finishDate" : 1406140514438,
  "deleted" : false,
  "downloadURL" : "http://foo.com/asdflkj",
  "error" : null,
  "estimatedCpuInSeconds" : 5345,
  "estimatedDiskInBytes" : 234234234,
  "estimatedRunTime" : 334343,
  "hasJobBeenSubmittedToScheduler" : false,
  "parameters" : [ {
    "name" : "param1",
    "value" : "some value",
    "workflowParameter" : null,
    "isWorkspaceId" : false
  } ],
  "parametersWithErrors" : null,
  "schedulerJobId" : "12322",
  "workflow" : {
    "id" : 10,
    "name" : "workflowname",
    "createDate" : 1406140514439,
    "version" : 2,
    "description" : "Contains description of workflow displayable to the user",
    "releaseNotes" : "Contains release notes for this release of Workflow",
    "deleted" : false,
    "owner" : null,
    "parameters" : null,
    "parentWorkflow" : null,
    "workflowFileUploadURL" : null
  }
}

```

# Description of fields

## Parameters

Within each Job is optionally a list of Parameters.  This section describes the fields for each Parameter.

### name

### value

### workflowParameter

### isWorkspaceId
