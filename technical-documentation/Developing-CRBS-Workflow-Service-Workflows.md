[1]: technical-documentation/workflows/example.kar.gz
[2]: /CAMERA/cws/wiki/Rectangle
[3]: https://kepler-project.org/
[4]: /CAMERA/cws/wiki/Annotation
[5]: http://en.wikipedia.org/wiki/Headless_computer
[6]: /CAMERA/cws/wiki/Create-Hello-World-Workflow-Tutorial
[7]: /CAMERA/cws/wiki/Special-Kepler-Canvas-Parameters

CRBS Workflow Service Workflows are [Kepler][3] Workflows built following a set of conventions to enable them to be run on ["headless"][5] (no graphical user display) compute nodes in a cluster.  This document provides a tutorial on how to successfully build a Kepler Workflow that can be uploaded and run in the CRBS Workflow Service (CWS) as well as documents the conventions to follow when building Kepler Workflows

Download [Kepler here][3]


### [Create Hello World Workflow Tutorial][6]


### Conventions

* There are several [Special Canvas Parameters][7] set when the Workflow runs.
* [How to let CRBS Workflow Service know the job has failed](WORKFLOW.FAILED.TXT-file)
* **NOT COMPLETED** [How to let CRBS Workflow Service know the current status of job](workflow.status-file)
* **NOT COMPLETED** [How to provide **methods** documentation for given job](workflow.methods.tex-file)



### Example Workflow

Screenshot of [example.kar][1] *(Be sure to gunzip file before opening file in [Kepler][3])* workflow which uses a combination of [Rectangles][2],[Annotations][4], and **Parameters**
to describe and denote parameters that the user should set and see from CRBS Workflow Service (CWS)

![Example Workflow](technical-documentation/images/example_wf_zoomedout.png)