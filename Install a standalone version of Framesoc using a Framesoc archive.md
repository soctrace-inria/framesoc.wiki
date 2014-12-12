# Summary

This page describes how to install a standalone version of Framesoc using a Framesoc archive. The procedure described has been tested under Eclipse Kepler. For different versions of Eclipse some change could be necessary.

# Requirements 
- Java JRE 7
- [optional] MySQL server (optional, since Framesoc uses by default SQLite, which
  is an embedded DBMS)
- The Framesoc archive (Framesoc-*.zip), generated using the procedure described [here](Framesoc archive generation with Maven).

# Procedure
- Download Eclipse and extract the corresponding archive (http://www.eclipse.org/downloads/)
- Extract the Framesoc archive and get the feature archive contained inside (fr.inria.soctrace.maven.repository-*.zip) 
- Install Framesoc features:
  - From the Eclipse main menu: Help -> Install new software
  - Press "Add"
  - Press "Archive"
  - Select the archive containing the features (fr.inria.soctrace.maven.repository-*.zip) 
  - Press "Ok"
  - Select the feature(s) you want to install
  - Press "Next" and follow the wizard (accept the license and finish the installation).