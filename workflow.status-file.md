The **workflow.status** file lets the workflow developer inform the service of the current status of the workflow.  

 Put the file in **$CWS_outputdir** directory

This file follows the java properties file format:

    KEY=VALUE

The workflow developer can set values for the following **KEYS**  

    #Time this file was updated
    time = unix time of event ie seconds since 1969 aka `date +%s`
 
    # This is the wall time the workflow will take to run
    estimated.total.cpu.seconds = # seconds this workflow will take
    estimated.total.cpu.seconds.help =
 
    total.number.subjobs =
    total.number.subjobs.help =
 
    number.subjobs.running =
    number.subjobs.running.help =
 
    number.subjobs.remaining =
    number.subjobs.remaining.help =
 
    # Total number of seconds consumed on any cluster
    # for workflow
    cpu.seconds.consumed =
    cpu.seconds.consumed.help =
 
    percent.complete =
    percent.complete.help =
 
    phase =
    phase.help =
 
    phase.list =
    phase.list.help =
 
    #
    # the format of this field is clustername:seconds,clustername:seconds
    #
    cpu.seconds.consumed.per.cluster.list=
    cpu.seconds.consumed.per.cluster.list.help=
 
    disk.space.consumed =
    disk.space.consumed.help =
 
 
    estimated.total.diskspace =
    estimated.total.diskspace.help =

**Example:**

    one=Unable to create CHM Train job
    two=Non zero exit code received from $createCHMTrainJob \
     See $CWS_outputdir/$createchmtrainout for more information.