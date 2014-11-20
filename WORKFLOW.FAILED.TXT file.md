[jobjson]: Job-Json
WORKFLOW.FAILED.txt file
========================

This file is written by the workflow to inform calling application or service that an error was encountered and workflow could **NOT** complete.  The file should be in all **capital letters** with the exception of the suffix **.txt** ex: **WORKFLOW.FAILED.txt** so that any user downloading the results of a workflow job will see the file.  

   Put the file in **$CWS_outputdir** directory

This file follows the java properties file format:

    KEY=VALUE

The workflow developer should add two **KEY** values to inform other applications about the failure.  

* **simple.error.message**
  * Should be set to a human readable high level message describing the error

* **detailed.error.message**
  * Should be set to a more detailed technical message describing the error

**Example:**

    simple.error.message=Unable to create CHM Train job
    detailed.error.message=Non zero exit code received from $createCHMTrainJob \
     See $CWS_outputdir/$createchmtrainout for more information.

## How to view this from REST Service

When a Job completes processing the Service looks for **WORKFLOW.FAILED.txt** file above and if encountered the following fields in the [Job][jobjson] are updated:

```JSON
    "error": "Unable to create CHM Train job"
    "detailedError": "Non zero exit code received from $createCHMTrainJob See $CWS_outputdir/$createchmtrainout for more information."
```