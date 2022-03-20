### 0.2.0 - March 20, 2022
- Added new Generate menu item for the Resources window and Resources menu item
- Added ability to generate screenspace quad vertices, vertex buffer, vertex buffer view, and input layout
- Added ability to generate unit cube vertices, vertex buffer, vertex buffer view, and input layout
- Added more descriptive log message errors for failed PSO creation
- Added validation to SubresourceData
- Fixed shader editor font not being set properly
- Fixed crash when serializing a Sampler with no DescHeap set
- Fixed crash caused by deleting Resources from the Resources Window
- Fixed UpdateSubresources serialization & deserialization
- Fixed SubresourceData serialization & deserialization
- Fixed infinite loops caused by changing the InputLayout SemanticName
- Fixed VertexBufferView not getting updated when the backing Resource changed
- Fixed the changing of the selected InputLayout in the PSO UI not actually changing the PSO
- Fixed Save As window appending the ppln file extension strangely
- Fixed Deleting of Resources not deleting their backing files (.bin & .hlsl)
- Hid "The runtime will use a default no-op pipeline state" validation errors since they would spam the log and hide the actual error message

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