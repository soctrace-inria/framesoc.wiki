### [PAGE UNDER CONSTRUCTION]

This wiki page contains the API Changelog for each Framesoc release introducing an API change.

# v1.0.1
* `IFramesocTool.canLaunch()` method now returns a `ParameterCheckStatus` instead of a simple `boolean`.
This object contains a `boolean` and a message for the user.
* `addEventProducerColors()` and `addEventTypeColors()` methods have been added to `FramesocColorManager`. 
These methods allow an importer to specify default values for colors unknown to the system.