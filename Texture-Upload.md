## D3D11
D3D11 has two methods for uploading textures: UpdateSubresource or Map + CopySubresourceRegion.

[RenderCompositorD3D11SWGL::TileD3D11::Map](https://searchfox.org/mozilla-central/search?q=symbol:_ZN7mozilla2wr25RenderCompositorD3D11SWGL9TileD3D113MapENS0_5Box2DIiNS0_11DevicePixelEEES5_PPvPi&redirect=false) supports 4 different upload strategies: UpdateSubresource via Upload_Immediate and a couple of variants of Map + CopySubresourceRegion via Upload_Staging, Upload_StagingNoBlock, and Upload_StagingPooled. The current default is Upload_StagingPooled.

The documentation for [UpdateSubresource](https://docs.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-updatesubresource) suggests that it shouldn't block waiting for the GPU but https://share.firefox.dev/3zWf1ZA is evidence that it does.