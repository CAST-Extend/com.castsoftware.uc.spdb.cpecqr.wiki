Welcome to the com.castsoftware.uc.spdb.cpecqr wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license

# Table of Content
* [Introduction](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#introduction)
* [In what situation should you install this extension?](https://github.com/CAST-Extend/com.castsoftware.uc.spdb.cpecqr/wiki#in-what-situation-should-you-install-this-extension)
* CAST AIP versions compatibility
* Supported DBMS servers## 
* Configuration instructions
* Operation instructions
* Analysis processing
* Checks to be performed upon analysis
* What results can you expect?
* Known issues
* Limitations and potential enhancements
* Versions
* Release Notes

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

## What results can you expect?
This extension contains a set of rules which will be run against the Schema of an application and the output will be captured in dashboard.


## Known issues
none reported. Please report the issues to tooling team

## Limitations and potential enhancements
add any if known enhancement

## Versions
Version 1.0.0

## Release Notes
SPDB Custom Quality rules - C, pc, ec



***