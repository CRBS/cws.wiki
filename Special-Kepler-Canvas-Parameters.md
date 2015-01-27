[1]: https://kepler-project.org/
[2]: /CAMERA/cws/wiki/Create-Hello-World-Workflow-Tutorial#step-7----add-parameter
[3]: /CAMERA/cws/wiki/Job-Json#name
[4]: /CAMERA/cws/wiki/Job-Json
[5]: /CAMERA/cws/wiki/Job-Json#id
[6]: /CAMERA/cws/wiki/Job-Json#owner
[7]: /CAMERA/cws/wiki/Job-REST-API#create-a-job

This page describes five **special** [Kepler][1] canvas [parameters][2] that are set when the Workflow runs.

**NOTE** To utilize these variables they must be set on the canvas of the [Kepler][1] Workflow.  

## CWS_outputdir

This is set to a full directory path where the output for the [Job][4] should be written to.  This should also be the current working directory for the job when it runs.

## CWS_jobname

Set to [name][3] of [Job][4].

## CWS_jobid

Set to [id][5] of [Job][4].

## CWS_user

Set to [owner][6] of [Job][4].

## CWS_notifyemail

Set to email of [owner][6] to optionally use for notification of status changes during Workflow run.  

**NOTE:** Service will by default send email notification upon job start and completion.


