This wiki page contains the API Changelog for each Framesoc release introducing API changes.

# v1.0.2
* The Framesoc configuration file is **no more** in the user home. Its current path is `<eclipse_installation_directory>/configuration/fr.inria.soctrace.lib.utils/soctrace.conf`.

# v1.0.1
* `IFramesocTool.canLaunch()` method now returns a `ParameterCheckStatus` instead of a simple `boolean`.
This object contains a `boolean` and a message for the user.
* `addEventProducerColors()` and `addEventTypeColors()` methods have been added to `FramesocColorManager`. 
These methods allow an importer to specify default values for colors unknown to the system.