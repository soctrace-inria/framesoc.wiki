This wiki page contains the API Changelog for each Framesoc release introducing API changes.

# v1.0.2
* `IFramesocTool.launch()` method now takes as input an instance of `IFramesocToolInput`. The prototype is now: `void launch(IFramesocToolInput input)`.
* `IFramesocTool.canLaunch()` method now takes as input an instance of `IFramesocToolInput`. The prototype is now: `ParameterCheckStatus canLaunch(IFramesocToolInput input)`.
* The extension point `fr.inria.soctrace.framesoc.core.tool` has now an additional required `id` parameter. This `id` should be a string having the format `this.is.my.tool.id`. Each tool must have a unique `id`. Note: this `id` has nothing to do with the database `ID` column of `TOOL` table.
* The Framesoc configuration file is **no more** in the user home. Its current path is `<eclipse_installation_directory>/configuration/fr.inria.soctrace.lib.utils/soctrace.conf`.

# v1.0.1
* `IFramesocTool.canLaunch()` method now returns a `ParameterCheckStatus` instead of a simple `boolean`.
This object contains a `boolean` and a message for the user.
* `addEventProducerColors()` and `addEventTypeColors()` methods have been added to `FramesocColorManager`. 
These methods allow an importer to specify default values for colors unknown to the system.