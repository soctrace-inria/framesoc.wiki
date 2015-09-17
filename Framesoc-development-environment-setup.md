# Summary

This page describes how to configure a working Eclipse Plugin Development Environment for Framesoc. The procedure described has been tested under Eclipse Kepler and Luna. For other versions of Eclipse, some changes could be necessary.

# Requirements 

* Java JDK 7 or 8
  *  You can download it from: http://www.oracle.com/technetwork/java/javase/downloads/index.html
* [optional] MySQL server (optional, since Framesoc uses by default SQLite, which
  is an embedded DBMS)

# System setup

After [cloning](https://help.github.com/articles/cloning-a-repository/) the [git repository](https://github.com/soctrace-inria/framesoc), follow these steps:

* Install the latest version of '_Eclipse for RCP and RAP Developers_' ([**version Luna 4.4.2 recommended**](http://www.eclipse.org/downloads/packages/release/luna/sr2)) 
  * Download the package suitable for your architecture at http://www.eclipse.org/downloads/
  * Extract it
  * Go in the `eclipse` folder and launch the executable
    * The first time you launch Eclipse, a _Welcome_ page is displayed. You can simply close it as any other view or click on _Workbench_ (top right).

* Install the Tycho m2e connector
  * _Window -> Preferences -> Maven -> Discovery_
  * Press the Open Catalog button
  * Activate the Tycho Configurator
  * Click on Finish and follow the installation instructions

  If the Tycho Configurator is not present in the Catalog, you can still install it using the update site:
  * From the Eclipse main menu: _Help > Install New Software..._
  * Type the following address in the text field _Work with:_
    - http://repo1.maven.org/maven2/.m2e/connectors/m2eclipse-tycho/0.8.0/N/LATEST/
  * Select the Tycho Configurator
  * Press _Next_ and follow the wizard (accept the license and finish the installation).
  * At the end of the installation, Eclipse will ask for restart.

  
* Import in the Eclipse workspace all the plugins contained in the repository `src` directory
  * Launching Eclipse for the first time you will be asked to set a workspace: 
    * Choose a folder which is outside the repository
  * Import the Framesoc plugins
    * _File -> Import -> General -> Existing Projects into Workspace_
    * Set the repository `src` as root directory
    * Be sure that all projects folders are checked
    * Do **not** check _Copy projects into workspace_
    * Press Finish

* Also import in the Eclipse workspace the plugins available in the [framesoc.importers](https://github.com/soctrace-inria/framesoc.importers) repository
   * clone [this](https://github.com/soctrace-inria/framesoc.importers) repository
   * do the same as before to import the plugins in the Eclipse workspace
      * note that the `framesoc.importers` plugins are directly in the repository root directory: there is no intermediate `src` directory. 
 
* Build all the plugins
  * _Project -> Clean..._ (be sure that Build Automatically is checked)
  * Choose _Clean all projects_
  * Press Ok

* Launch the Framesoc Eclipse Application
  * Right click on the `fr.inria.soctrace.framesoc.core` plugin
  * _Run As -> Eclipse Application_

## Java Heap Issue
In order to be able to use Framesoc, you might need to increase the maximum amount of memory available for the JVM, setting it to at least 4096 MB for best performance. To do this, you need to: 
- Go to _Run -> Run Configurations..._ 
- Select the entry on the left corresponding to the _Eclipse Application_ launch configuration you created when launching Framesoc for the first time. 
- Select the _Arguments_ tab.  
- Add (or modify) the `-Xmx` argument in the _VM arguments_ text box, with the following: 
  `-Xmx4096m`  

## Using Eclipse working sets
Having to work with several plugins from different repositories (`framesoc`, `framesoc.importers`) it could be useful to use the [working sets](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fguide%2FwrkAdv_workingsets.htm) in the _Project Explorer_. A convenient configuration could be to create one working set for each repository.

# Start Developing
The [wiki](https://github.com/soctrace-inria/framesoc.tutorials/wiki) of the [Framesoc tutorials](https://github.com/soctrace-inria/framesoc.tutorials) repository offers several tutorials and examples explaining how to develop a tool plugin for Framesoc.