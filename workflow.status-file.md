# NOTE:  Service is currently NOT parsing this output, but there is a plan to do it (https://support.crbs.ucsd.edu/browse/CS-137)

The **workflow.status** file lets the workflow developer inform the service of the current status of the workflow. 



 Put the file in **$CWS_outputdir** directory

This file follows the java properties file format:

    KEY=VALUE



The workflow developer can set values for the following **KEYS** 

* **time**
 * Current time of update in seconds since epoch since 1969

* **estimated.total.cpu.seconds** & **..help**
 * If known estimated amount of CPU in seconds this job will consume.  This is different then the walltime.  It is the the total amount of compute this workflow will consume. The **estimated.total.cpu.seconds.help** field lets caller set information about the estimate that can be displayed to the user. 

* **estimated.total.diskspace** & **..help**
 * If known, estimated amount of disk in bytes this job will consume.  The **estimated.total.diskspace.help** field lets caller set information about the estimate that can be displayed to the user.

* **total.number.subjobs** & **..help**
 * If known and/or appropriate, states the number of subjobs that this workflow needs to run.  The **total.number.subjob.help** field lets caller set information about these subjobs that will be displayed to the user

* **number.subjobs.running** & **..help**
 * If known and/or appropriate, states the number of subjobs that are currently running.  The **number.subjobs.running.help** field provides information about these subjobs to the user


## Example:


    #Time this file was updated
    time = # unix time of event ie seconds since 1969 aka `date +%s`
 
    # This is the wall time the workflow will take to run
    estimated.walltime.seconds = # 
    estimated.walltime.seconds.help =

    # This is the wall time the workflow will take to run
    estimated.total.cpu.seconds = # seconds of cpu time this workflow will consume
    estimated.total.cpu.seconds.help =
 
    # Estimated total disk space for job.  
    estimated.total.diskspace =
    estimated.total.diskspace.help =

    # If applicable, this sets the total number of subjobs that will be run for this job
    total.number.subjobs =
    total.number.subjobs.help =
 
    # If applicable, this sets the current number of running subjobs
    number.subjobs.running =
    number.subjobs.running.help =
 
    # If applicable, this sets the number of sub jobs remaining
    number.subjobs.remaining =
    number.subjobs.remaining.help =
 
    # Total number of seconds actually consumed on any cluster
    # for workflow
    cpu.seconds.consumed =
    cpu.seconds.consumed.help =
 
    # Estimated completion of job as percentage 100 means 100% 0 equals 0% done
    percent.complete =
    percent.complete.help =
 
    # Denotes current phase of processing, should be a phase in phase.list below
    phase =
    phase.help =
 
    # Lists the phases that this workflow runs through
    phase.list =
    phase.list.help =
 
    #
    # the format of this field is clustername:seconds,clustername:seconds
    #
    cpu.seconds.consumed.per.cluster.list=
    cpu.seconds.consumed.per.cluster.list.help=
 
    # actual disk space consumed by workflow
    disk.space.consumed =
    disk.space.consumed.help =