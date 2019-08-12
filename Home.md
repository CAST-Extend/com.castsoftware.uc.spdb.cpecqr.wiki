Welcome to the com.castsoftware.uc.spdb.cpecqr wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license

# Table of Content
* [Introduction](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#introduction)
* [In what situation should you install this extension?](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#in-what-situation-should-you-install-this-extension)
* [CAST AIP versions compatibility](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#cast-aip-compatibility)
* [Supported DBMS servers](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#supported-dbms-servers) 
* [Configuration instructions](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#configuration-instructions)
* [Operation instructions](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#operation-instructions)
* * [Analysis processing](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#analysis-processing)
* * [Checks to be performed upon analysis](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki)
* [What results can you expect?](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#what-results-can-you-expect)
* [Known issues](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#known-issues)
* [Limitations and potential enhancements](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#limitations-and-potential-enhancements)
* [Versions](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#versions)
* [Release Notes](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#release-notes)

## Introduction
The extension contains SPDB customer specific quality rules for C, Header, Pc and Ec files that will detecets and report as violation. The list of the rules are defined below.

## In what situation should you install this extension?
This extension should be used compulsorily for every application which will be scanned through CAST AIP. It become more critical when the scope is Function Point.

## CAST AIP compatibility
This extension is tested on 8.3.x

## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):
CAST AIP release 	CSS 	Oracle 	Microsoft
All supported releases 	Supported 		

## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here : https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

## Operation instructions
Source preparation and analysis configuration instructions FP supported license key to be used

## Analysis processing
The extension will work at application level (after all analyzers)

## Checks to be performed upon analysis
C file analyzer should be installed.

## What results can you expect?
This extension contains a set of rules which will be run against the Schema of an application and the output will be captured in dashboard.

## Known issues
As this is customer specific rules, it is yet to be tested in customer source code.

## Limitations and potential enhancements
Below rules will not violate for all client as this implementation is specific to Client.
* Close and release file handle, heap memory, database cursor and other system resources in time to avoid system resource exhaustion attack.
* Security code to consider guarding against SQL injection vulnerabilities.

## Versions
Version 0.1.0

## Release Notes
SPDB Custom Quality rules - C, pc, ec



***