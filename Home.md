Welcome to the com.castsoftware.labs.dataflow.for.keycloak wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
   - [Customization of SQL query](#Customization)
- [What results can you expect?](#expect)
  - [Dataflow quality rules enabled](#Dataflow) 
  - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release notes](#ReleaseNotes)

<a name="introduction"></a>
# Introduction 
This extension provides an automation for the creation of alternate SQL-target methods for applications using Keycloak as IAM.    

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application include Keycloak open source identity and access management solution, and you want to enable User Input Data Flow Security analyzer.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from **8.2.0** and above.        


<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 2.0 | CSS 3.0 | Oracle | Microsoft |
| -----------------------|:-------:|:-------:|:------:|:---------:|
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **alternate_sql_target_for_keycloak** has been loaded correctly  
around line 10 :       
2018-06-07 17:28:48,647 INFO  CastIL.Application **AddBlackbox Adding blackbox**  2018-06-22 22:38:17,983 INFO  SecurityAnalyzer.Processor LoadBlackboxesForApplication Load custom blackbox files     
2018-06-22 22:38:17,987 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\8.3\blackboxes\alternate_sql_target_for_keycloak.blackbox.xml      
2018-06-22 22:38:17,997 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating alternate_sql_target_for_keycloak**      
...    

in other circumstance , the following message could also be found :
2018-06-07 15:12:52,755 DEBUG CastIL.Logger.LogWrapper DebugFormat **Adding document TOBE**    

2) Check in **ApplicationExtensions.log** that the extension processed correctly (no error) and that a decent number of methods have been defined as SQL target.      

Typical successful log snippet as follow:     

 2018-06-22 00:15:46,947 	INFO	MODULMSG ; Body	Running plugin com.castsoftware.labs.dataflow.for.apache.struts...    
 2018-06-22 00:15:46,947 	INFO	MODULMSG ; Body	CAST BLACKBOX BUILDER 1.0 (Jun 2018)    
 2018-06-22 00:15:47,276 	INFO	MODULMSG ; Body    	********************************************************************************    
 2018-06-22 00:15:47,277 	INFO	MODULMSG ; Body	**Final summary : generated SQL target blackboxes for 546 methods of 90 classes.**    
 2018-06-22 00:15:47,277 	INFO	MODULMSG ; Body     	********************************************************************************    
...    
 2018-06-22 00:15:47,388 	INFO	MODULMSG ; Body	Done running plugin com.castsoftware.labs.dataflow.for.apache.struts.    


Typical log with **no method defined as SQL target**:   

 2018-06-22 13:21:55,200 	INFO	MODULMSG ; Body	Running plugin com.castsoftware.labs.dataflow.for.keycloak...    
 2018-06-22 13:21:55,201 	INFO	MODULMSG ; Body	CAST BLACKBOX BUILDER 1.0 (Jun 2018)    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body    	********************************************************************************    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body	**Final summary : generated SQL target blackboxes for 0 methods of 0 classes.**    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body    	 ********************************************************************************    
...     
 2018-06-22 13:21:55,361 	INFO	MODULMSG ; Body	Done running plugin     com.castsoftware.labs.dataflow.for.keycloak.    

**This is a problem**, the application architecture need to be reviewed and the SQL query adapted to fetch some rows.    

<a name="Customization"></a>
## Customization of the SQL query

not required.    

<a name="expect"></a>
# What results can you expect?

<a name="Dataflow"></a>
## Dataflow quality rules enabled

Flaw search will be enabled for JEE applications using Keycloak as IAM tool.   
   

<a name="rules"></a>
## List of quality rules

none (this extension does not bring new QR, but it allow standard QRs computed by Dataflow to be accurate thanks to defined sql target methods).


<a name="KnownIssues"></a>
# Known issues

none   

<a name="Limitations"></a>
# Limitations and potential enhancements

- Only focus is generation Target SQL blackbox   
- Presentation layer must be addressed separately, if needed at all.    


<a name="ReleaseNotes"></a>
## Release Notes

## Version 1.0.1 Release Notes
* Initial release
* SQL already OK, so good to run     



