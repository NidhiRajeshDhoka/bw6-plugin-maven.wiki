# **Running Test Assertions in BusinessWorks**

##  **Introduction**

This document provides demo instructions for running Test Assertions in BusinessWorks 6.5 with the BusinessWorks Maven Plugin.
The test assertions feature provides the capability to run unit tests within BusinessWorks 6.5.  Unit tests focus on testing small “units” of work, which in BusinessWorks maps to individual sub-processes.  Ideally this is done in a standalone manner, with no touchpoints with or dependencies on other components or interfaces. This is distinct from interface or system testing which would test the service/operation as a whole.  Interface tests could be run using other tools such as SOAP UI.

By design, BusinessWorks test assertions don’t test the top-level process – they only test sub-processes. For example, if you had an EMS receiver as the start of a top-level process this would require an interface to EMS to run the tests which creates a dependency.

While test assertions have been available in previous versions of BusinessWorks, these instructions are specific to BW 6.5 which introduced the ability to run unit tests in isolation, i.e. just test individual sub-processes using Maven without having to start the whole service.  BW 6.5 also introduces new capability around unit test reporting and test coverage reporting.

## **Pre-requisites**
•	BW 6.5.0 (with no HFs) – there is a known issue with BW 6.5.0 HF3 (and possibly HF1 and HF2).  If HF3 is currently installed it is possible to temporarily move the contents of <TIBCO HOME>\bw\6.5\system\hotfix to another directory to run this demo

•	Maven:
https://maven.apache.org/download.cgi

•	BusinessWorks Maven Plugin – follow instructions here:
https://github.com/TIBCOSoftware/bw6-plugin-maven

•	UnitTestDemo.zip downloaded in an accessible location

##  **Opening Demo Project and Overview of Processes**

1.	Open Business Studio for BusinessWorks and create a new Workspace
2.	Go to File -> Import -> General -> Existing Studio Projects Into Workspace and hit Next:

[[images/import_studio_project1.png]]

3.	Select the “Select archive file” radio button and browse to the supplied UnitTestDemo.zip file then hit Finish:

[[images/import_archive_project2.png]]

4.	In the Project Explorer window drill down through the Processes in the demo project and open the UnitsService Process.  This is the top level process which offers two REST calls to retrieve distance unit and temperature unit:

[[images/studio_bwp_process3.png]]
