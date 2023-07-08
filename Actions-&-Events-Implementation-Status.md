#### CommandList
- [ ] BeginEvent (Used by PIX only. Shouldn't be called directly.)
- [ ] BeginQuery (Need to create a QueryHeap resource first.)
- [x] ClearDepthStencilView
- [x] ClearRenderTargetView
- [x] ClearState
- [ ] ClearUnorderedAccessViewFloat
- [ ] ClearUnorderedAccessViewUint
- [x] Close
- [x] CopyBufferRegion
- [x] CopyResource
- [x] CopyTextureRegion
- [ ] CopyTiles
- [ ] DiscardResource (Need to create a DiscardRegion resource first, or perhaps have the entire struct exposed on the Action.)
- [x] Dispatch
- [x] DrawIndexedInstanced
- [x] DrawInstanced
- [ ] EndQuery (Needs BeginQuery to be exposed first.)
- [ ] ExecuteBundle
- [ ] ExecuteIndirect (Needs a CommandSignature resource first.)
- [x] IASetIndexBuffer
- [x] IASetPrimitiveTopology
- [x] IASetVertexBuffers
- [ ] OMSetBlendFactor
- [x] OMSetRenderTargets
- [ ] OMSetStencilRef
- [x] RSSetScissorRects
- [x] RSSetViewports
- [x] Reset
- [ ] ResolveQueryData
- [ ] ResolveSubresource
- [x] ResourceBarrier
- [ ] SetComputeRoot32BitConstant
- [ ] SetComputeRoot32BitConstants
- [x] SetComputeRootConstantBufferView
- [x] SetComputeRootDescriptorTable
- [x] SetComputeRootShaderResourceView
- [x] SetComputeRootSignature
- [x] SetComputeRootUnorderedAccessView
- [x] SetDescriptorHeaps
- [ ] SetGraphicsRoot32BitConstant
- [ ] SetGraphicsRoot32BitConstants
- [x] SetGraphicsRootConstantBufferView
- [x] SetGraphicsRootDescriptorTable
- [x] SetGraphicsRootShaderResourceView
- [x] SetGraphicsRootSignature
- [x] SetGraphicsRootUnorderedAccessView
- [ ] SetMarker (Used by PIX only. Shouldn't be called directly.)
- [x] SetPipelineState
- [ ] SetPredication
- [ ] SOSetTargets

#### CommandList1
- [ ] AtomicCopyBufferUINT
- [ ] AtomicCopyBufferUINT64
- [ ] OMSetDepthBounds
- [ ] SetSamplePositions
- [ ] ResolveSubresourceRegion
- [ ] SetViewInstanceMask
			
#### CommandList2			
- [ ] WriteBufferImmediate

#### CommandList3     
- [ ] SetProtectedResourceSession

#### CommandList4
- [ ] BeginRenderPass
- [ ] EndRenderPass
- [ ] InitializeMetaCommand
- [ ] ExecuteMetaCommand  
- [ ] BuildRaytracingAccelerationStructure
- [ ] EmitRaytracingAccelerationStructurePostbuildInfo
- [ ] CopyRaytracingAccelerationStructure
- [x] SetPipelineState1
- [x] DispatchRays

#### CommandList5        
- [ ] RSSetShadingRate        
- [ ] RSSetShadingRateImage

#### CommandList6        
- [x] DispatchMesh

#### CommandQueue
- [ ] BeginEvent
- [ ] CopyTileMappings
- [ ] EndEvent
- [x] ExecuteCommandLists
- [ ] GetClockCalibration
- [ ] GetTimestampFrequency
- [ ] SetMarker
- [x] Signal (via Fence)
- [ ] UpdateTileMappings
- [ ] Wait