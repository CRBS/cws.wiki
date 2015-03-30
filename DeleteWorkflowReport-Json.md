# DeleteWorkflowReport Json

Below is an example of a DeleteWorkflowReport.  Under the example is a description of every field.

```Json
{
  "id":1231324123,
  "reason":"Workflow (5629499534213120) not found",
  "successful":false
}
```

# Description of fields

### id

Id of Workflow that was being interacted with.

### reason

If unsuccessful **successful** set to **false** this field will contain a string describing the reason of the failure.

### successful

**true** for successful deletion **false** otherwise.