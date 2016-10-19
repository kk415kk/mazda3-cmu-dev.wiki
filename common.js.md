# Overview
The majority of shared components, such as the loading of the background and right chrome, or transitions, live in this JavaScript file.

# Context Changes
When the context changes, `Common.prototype.getCommonTransitionData(template)` is called, where `template` is the new template being loaded.


