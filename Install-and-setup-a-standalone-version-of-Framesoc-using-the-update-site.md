# Summary

This page describes how to install a standalone version of Framesoc using the update site. The procedure described has been tested under Eclipse Kepler. 

# Requirements 
- Java JRE 7
- [optional] MySQL server (optional, since Framesoc uses by default SQLite, which
  is an embedded DBMS)

# Install
- Download Eclipse and extract the corresponding archive (http://www.eclipse.org/downloads/)
- Install Framesoc features:
  - From the Eclipse main menu: _Help > Install New Software..._
  - Type the following address in the text field _Work with:_
    - http://soctrace-inria.github.io/updatesite/
  - Select the feature(s) you want to install
  - Press _Next_ and follow the wizard (accept the license and finish the installation).
  - At the end of the installation, Eclipse will ask for restart.

# Setup
- After the restart following a fresh installation, a configuration wizard will automatically pop up to perform the initial configuration.
- If no wizard is shown (because, for example, you already had a `soctrace.conf` configuration file in your Eclipse installation directory), do the following:
  - Launch the Framesoc perspective: _Windows > Open Perspective > Other... > Framesoc_
  - Launch the wizard: _Framesoc > Management > Initialize System_

## Java Heap Issue
You might need a bigger amount of memory than the default to be able to use version of Framesoc. However, in order to have better performance, it is recommended to set a higher value (we recommend at least 4096 MB) in the maximal quantity of memory available to Eclipse. To do this, you need to open the _eclipse.ini_ file in the root directory of your eclipse installation, look for the following line: 

`-Xmx####m` (where #### is the current value of maximal memory in megabytes, the default should be 512m, but we recommend to replace it by at least 4096m)

and change the value with the new one.