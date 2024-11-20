# Miscellaneous Samples

## Autorun ()

Legacy sample which has not been updated as it largely no longer applies.

## CoreDetection (UPDATED)

This is the DirectX SDK's CoreDetection Windows desktop sample updated to eliminate all dependencies on legacy DirectX SDK content.

This sample also works around some known issues with the `GetLogicalProcessorInformation` API. See [KB932370](https://support.microsoft.com/en-us/kb/932370/).

See the [Coding For Multiple Cores on Xbox 360 and Microsoft Windows](https://docs.microsoft.com/en-us/windows/win32/dxtecharts/coding-for-multiple-cores) article for more information. 

> For AMD, particularly the Ryzen CPUs, see [GPUOpen](https://github.com/GPUOpen-LibrariesAndSDKs/cpu-core-counts).

> For Intel, particularly the new Hybrid designs with P- and E-cores, see [GameTechDev](https://github.com/GameTechDev/HybridDetect).

## ContentExporter (UPDATED)

The latest version of this tool is available from [GitHub](https://aka.ms/dxsdkcontentexporter).

## D3D11InstallHelper ()

The D3D11InstallHelper sample is designed to simplify detection of the Direct3D 11 API, automatically install the system update if applicable to an end-user's computer, and to provide appropriate messages to the end-user on manual procedure if a newer Service Pack is required.

See [Direct3D 11 deployment for game developers](https://docs.microsoft.com/en-us/windows/win32/direct3darticles/direct3d11-deployment).

## DxDiagOutput ()

## DxDiagReport ()

## DXInstall ()

Legacy DirectSetup sample which no longer applies.

## FirewallInstallHelper

The FirewallInstallHelper is a sample DLL that can be called from an installer to register an application with the Windows Firewall exception list.

See [Windows Firewall for Game Developers](https://docs.microsoft.com/en-us/windows/win32/dxtecharts/games-and-firewalls).

## GameStatisticsExample ()

Legacy Game Explorer sample which no longer applies.

## GameuxInstallHelper ()

The GameuxInstallHelper is a DLL for use with install/setup programs to handle registration of Game Definition Files (GDF) with Windows Vista, Windows 7, and Windows 8 desktop games. For Windows 7 and Windows 8, the utility registers the GDFv2 schema data file using IGameExplorer2. For Windows Vista, the utility handles the additional manual steps required for registering a GDFv2 schema data file using the IGameExplorer interface.

See [Windows Games Explorer for Game Developers](https://docs.microsoft.com/en-us/windows/win32/dxtecharts/windows-game-explorer-integration).

## GDFTrace (UPDATED)

The Game Definition File Validator (`GDFTrace.exe`) utility is a debugging aid for working with Game Definition File Editor (GDF) files for Windows Vista, Windows 7, Windows 8, and Windows 8.1 Preview. It is a command-line tool for validating the XML against the schema, displaying a 'human readable' summary, and generating validation warnings. It can be used either directly extracting the GDF from the containing EXE/DLL file, or against the 'raw' XML file.

## InstallOnDemand()

Legacy demo project which no longer applies.

## ParentalControlTimeLimits()

Legacy sample which no longer applies.

## PixPluginSample ()

Legacy sample for PIX for Windows (DXSDK) version which no longer applies.

## VideoMemory (UPDATED)

This is the DirectX SDK's VideoMemory sample updated to use the Windows SDK without any dependencies on legacy DirectX SDK content.
