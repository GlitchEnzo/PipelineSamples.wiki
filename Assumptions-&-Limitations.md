#### Pipeline is NOT a Game Engine
Pipeline should be seen more like Visual Studio than Unity, Unreal, or Godot. It's even closer to older programs like [RenderMonkey](https://gpuopen.com/archived/rendermonkey-toolsuite/) and [FX Composer](https://developer.nvidia.com/fx-composer). It isn't meant to abstract away the graphics API to make it easier to use. It essentially does the _opposite_ and hands you direct access to all of the lowest-level pieces of the DirectX API.

Another way to view it is as something akin to [RenderDoc](https://renderdoc.org/) or [PIX](https://devblogs.microsoft.com/pix/introduction/), but *fully editable*. It allows you to see _and edit_ all of the render events, the bound GPU resources, render target outputs, data buffers, etc. 

As such, when you import an asset like a model or a texture, it only creates a Pipeline buffer from that file's data and forgets that that source asset file ever existed. Pipeline doesn't have an "asset viewer" where you get to see and open the original source asset file. There is no file watcher to react to changes to asset files and re-import them. Importing is intended to be a _manual_ step that is done deliberately by a user. If you want to update your data buffer, re-import the asset yourself. The original source assets don't "live" with a Pipeline project, only the generated binary data buffer files do.

#### Automatic Device and Swapchain Creation
Since the entire application UI is presented via ImGui, the graphics device, window, rendering context, and swapchain are all automatically created and handled for you. There is currently no way to change their behavior in any way (some options _may_ be exposed in the future). The intention is for you to create a render target and render into that, which is then presented in an ImGui window via Pipeline.

#### Pipeline Subobjects
In original/traditional DX12, you would use `D3D12_GRAPHICS_PIPELINE_STATE_DESC` with `CreateGraphicsPipelineState()` and `D3D12_COMPUTE_PIPELINE_STATE_DESC` with `CreateComputePipelineState()` to create your Pipeline State Object. With the advent of Mesh Shaders, it became necessary to use the pipeline subobject system, which is much more flexible and merges Compute, Graphics, and Mesh into one single structure. This uses `D3D12_PIPELINE_STATE_STREAM_DESC` with `CreatePipelineState()` to construct a unique PSO using the user's choice of subobjects. You can look at the `D3D12_PIPELINE_STATE_SUBOBJECT_TYPE` enumeration to better understand the options available and what Pipeline (this app) exposes to the user.

#### Shader Resource Views (SRVs) are Exposed to ImGui
In order for ImGui to be able to display SRVs as images in the UI, SRVs are automatically exposed to ImGui. A separate Descriptor Heap is created and used by ImGui. ImGui-only SRVs are created on this Descriptor Heap using the same backing resource as the normal Pipeline SRV.

#### ImGui SRVs are automatically created for Render Target Views (RTVs)
Similar to above, whenever a normal Pipeline RTV is created, an SRV is created on the ImGui Descriptor Heap in order to display the RTV as an image in the UI.

#### The "Latest & Greatest" Everything is Used
When creating and initializing the device, the latest and greatest of everything is assumed.  This is to ensure that the latest features are available to users, but prevents someone from purposefully targeting an older version of something. This list includes:
- Graphics Device
- Shader Model
- And more...

Open the *Graphics Features* window to see what the current/available versions of everything are for your machine.

#### No Custom CPU Code
While you can freely write shaders to run on the GPU, there is currently no mechanism for controlling the CPU outside of the render loop actions. There is no scripting system or way to inject your own custom C++ code. This means that most algorithms need to be "ported" or moved over to the GPU. This will be less efficient for most algorithms, but it greatly simplifies the tool. At some point in the future, some sort of scripting system may be added, but the main intention of this tool is to fiddle around with GPU solutions, even at the expense of performance.

#### No Undo/Redo
Outside of the shader code editor, there is currently no undo/redo support. The intention is to add this support in the future, but how this would be implemented is still unknown. Great care must be taken to ensure it behaves as most users would expect and not cause any loss of data. The current idea is to rely on temporary serialization and to roll back and forth between different files, but this may prove to be too costly for hard drive space and undo/redo speed and performance. Perhaps storing a list of undo/redo commands with only the deltas is better, but is much more complicated. As for now, it is being completely ignored in order to add in more raw graphics functionality.