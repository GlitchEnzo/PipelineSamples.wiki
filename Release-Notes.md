### 0.1.0 - March 6, 2022
- Added Settings window
- Added Resources menu item to Create/Import resources
- Added sorting of Resources in the Resources Window
- Added preliminary Matrix support to BufferData (it still needs a lot of work)
- Added ability to include shaders, either through "raw" files, or through "friendly" names that get mapped to GUID-based file names
- Added new Include shader stage to flag shaders to not compile since they will be included in other shaders and compiled then
- Fixed hangs and crashes resulting from calling CommandList::Close() before CommandList::Reset()
- Fixed project path not being stored when loading a project from file
- Fixed Root Signature deserialization
- Fixed PipelineStateObject deserialization
- Fixed some egregious memory leaks involving char* names being allocated every frame and never freed
- Fixed current working directory to be the exe path, instead of the opened project path
- Fixed IASetIndexBuffer crashing due to a null index buffer
- Fixed MovingTriangle template not saving the Constant Buffer correctly
- Changed Shaders and BufferData resources to serialize to separate files using the GUID as the filename
- Removed filepath from BufferData UI
- Disabled collapsing behavior on all remaining windows
- Lightened the property grid border for Corporate Grey theme

### 0.0.1 - February 8, 2022
- Initial Release