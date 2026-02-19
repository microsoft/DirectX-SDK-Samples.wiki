![DirectX Logo](https://raw.githubusercontent.com/wiki/Microsoft/DXUT/Dx_logo.GIF)

# DirectX SDK Legacy Samples

This repository contains an archive of DirectX samples that shipped in the legacy DirectX SDK. They have been updated to build with Visual Studio 2019 or later, require only the current Windows SDK, and make use the [Microsoft.DXSDK.D3DX](https://www.nuget.org/packages/Microsoft.DXSDK.D3DX) NuGet package.

:warning: *THIS REPOSITORY IS ONLY FOR EDUCATIONAL AND HISTORICAL REFERENCE. Use of the legacy DirectX SDK, D3DX9, D3DX10, D3DX11, DXUT, and/or FX11 is not recommended for new projects.*

Copyright (c) Microsoft Corporation.

## Disclaimer

The DirectX SDK itself is deprecated and legacy per [Microsoft Docs](https://learn.microsoft.com/windows/win32/directx-sdk--august-2009-), along with D3DX9, D3DX10, D3DX11, XACT, Managed DirectX 1.1, XInput 1.1-1.3, and XAudio 2.0-2.7. These samples are provided here for developer education, but new projects are *strongly encouraged* to seek out supported alternatives to these legacy components. They also have known security issues and bugs as well.

|Technology|Notes|
|--|--|
|DirectX 12|See [DirectX-Graphics-Samples](https://github.com/microsoft/DirectX-Graphics-Samples), [DirectX-Headers](https://github.com/microsoft/DirectX-Headers), [DirectXShaderCompiler](https://github.com/microsoft/DirectXShaderCompiler), and the [DirectX 12 Agility SDK](https://aka.ms/directx12agility).|
|Microsoft GDK</br>Xbox Development| See [Xbox-GDK-Samples](https://github.com/microsoft/Xbox-GDK-Samples) and [Xbox-ATG-Samples](https://github.com/microsoft/Xbox-ATG-Samples).|
|Universal Windows Platform (UWP)| See [Windows-universal-samples](https://github.com/microsoft/Windows-universal-samples).|
|DXUT for Direct3D 11| See [DXUT](https://github.com/microsoft/DXUT/).|
|Effects for Direct3D 11| See [FX11](https://github.com/microsoft/FX11).|
|XNAMath| See [DirectXMath](https://github.com/microsoft/DirectXMath).|
|DirectX Capabilities Viewer| See [DxCapsViewer](https://github.com/microsoft/DxCapsViewer).|https://github.com/walbourn/directx-sdk-legacy-samples.git
|UVAtlas isochart texture atlas| See [UVAtlas](https://github.com/Microsoft/UVAtlas).

# Content

The bulk of the samples are just updated versions of the original samples that shipped in the legacy DirectX SDK. Specific differences are noted in the description of the samples provided below.

* C++
  * [[Direct3D]]
  * [[Direct3D10]]
  * [[Direct3D11]]
  * [[DirectInput]]
  * [[DirectSound]]
  * [[Misc]]
  * [[XAudio2]]
  * [[XInput]]

# Porting Notes

When using "DXUT" or "DXUT11", you must add the files ``dxerr.h`` and ``dxerr.cpp`` to the project and remove the reference to ``dxerr.lib``, in addition to adding the `Microsoft.DXSDK.D3DX` NuGet package. See [this blog post](https://walbourn.github.io/wheres-dxerr-lib/).

The "DXUT11.1" project requires additional porting changes which can be found [here](https://github.com/microsoft/DXUT/wiki/DXUT#differences-from-the-original-dxut11).

# Visual Studio 2022

All the projects can be upgraded to Visual Studio 2022 **v143** Platform Toolset. You can also build them with VS 2022 using the VS 2019 toolset by installing *MSVC v142 - VS 2019 C++ x64/x86 build tools (v14.29)* (``Microsoft.VisualStudio.ComponentGroup.VC.Tools.142.x86.x64``).

