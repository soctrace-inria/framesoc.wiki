# Summary

This page describes how to install a standalone version of Framesoc using the update site. The procedure described has been tested under Eclipse Kepler. 

# Requirements 
- Java JRE 7
- [optional] MySQL server (optional, since Framesoc uses by default SQLite, which
  is an embedded DBMS)

# Procedure
- Download Eclipse and extract the corresponding archive (http://www.eclipse.org/downloads/)
- Install Framesoc features:
  - From the Eclipse main menu: Help -> Install New Software
  - Type the following address in the text field "Work with:"
    `http://soctrace-inria.github.io/updatesite/`
  - Select the feature(s) you want to install
  - Press "Next" and follow the wizard (accept the license and finish the installation).