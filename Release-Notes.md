### 0.5.0 - December 29, 2025
- Added shader reflection tabs
- Added button to automatically generate a Root Signature from shader reflection data
- Updated ImGui from 1.89 WIP (Nov 8, 2022) to 1.92.6 WIP (19255) (Dec 18, 2025)
- Updated DirectX Agility SDK from 1.606.4 to 1.614.0 to 1.615.1 to 1.618.5
- Updated GameInput from Microsoft.GDK.PC 230300.10.0.22621.3049 to standalone Microsoft.GameInput 3.1.26100.6879
- Switched DXC from standalone installation to NuGet package 1.8.2505.32
- Updated DirectXMesh and DirectXTex from 2022.10.18.1 to 2024.6.5.1 to 2025.3.25.2 to 2025.10.28.1
- Updated PugiXML from 1.12.0 to 1.15.0
- Added DirectXTK 2025.10.28.1 to get SimpleMath
- Renamed "Resources" to "Assets" to prevent confusion with ID3D12Resource
- Projects that no longer exist will be removed from the Recent Projects list when attempting to load them
- Added "Save & Compile" button to shader editor
- Added Clear context menu to the Log window
- Added User Comment and Error Text to base Object
- The .ppln project file will now be saved deterministically
- Added Torus Knot procedural mesh generation
- Added 2D Compute Shader Drawing template and HLSL helper functions
	- This includes Hershey font rendering in HLSL
- Added display of shader compilation errors to the shader editor window
- Updated project from VS 2019 to VS 2022
- Added Options12 through Options21 to the Graphics Features window
- Added Common shaders that are shipped with Pipeline
- Added lots of validation and safety checks to have better stability
- Began MAJOR effort to auto-generate all of the enum wrapper, serialization, and ImGui code for every DX12 data type by directly parsing d3d12.h

### 0.4.0 - July 4, 2023
- Added Mouse and Keyboard input support for shaders
	- Uses the new [GameInput](https://learn.microsoft.com/en-us/gaming/gdk/_content/gc/input/overviews/input-overview) API from Microsoft (which replaces XInput)
- Added the _Format Feature Support_ window to show all of the DXGI formats and their support on the current PC/GPU
- Added simple hex editor for Buffer Data
- Added visualization for Descriptor Heaps that shows what descriptors (views) are claiming which heap slots
- Added support for tracking recent projects including an option in the _Settings_ to auto-open the most recent project by default
- Added Screenspace Quad template project for fullscreen pixel shader projects
- Added new Actions
	- SetGraphicsRootConstantBufferView
	- SetGraphicsRootShaderResourceView
	- SetGraphicsRootUnorderedAccessView
- Significantly improved UnorderedAccessView (UAV) support
- Added DepthStencil support to ResourceClearValue
- Optimized BufferData updating (with time and input)
- Exposed shader Entry Point to the user via the UI
- Added Windows DPI Awareness to prevent Windows from auto-scaling the window
- Added ability to scale the UI in the _Settings_ to allow users to zoom the GUI in/out as desired
- Fixed several widget style scaling & resizing issues
- Fixed minor font pathing issue (when launching on Linux via Proton)
- Updated third party dependencies
	- Updated DirectXMesh
	- Updated DirectXTex
	- Updated D3D12 Agility SDK to 1.606.4
	- PugiXML

### 0.3.0 - May 23, 2022
- Added Init Events window to allow for Events that are only run once, before the Event Loop is run
- Added Group Events that are used to contain other events, including child Group Events
	- Group Events have custom user-editable names to provide descriptive text for what the Group is doing
- Improved Event drag and drop 
	- There are no longer tiny drop targets between Events that are hard to hit 
	- Events can be dragged and dropped between the Event Loop and Init Events windows
	- Drag and drop works with Groups
- Improved serialization by outputing NULL for any null objects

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