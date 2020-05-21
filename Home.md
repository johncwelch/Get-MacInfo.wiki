# Main
***
_(I love that of all the markup languages you can use for this, "HTML" isn't an option. Sigh.)_

So because the readme gets a bit long, I'm putting some basic info here.

## Purpose
* First, I've been dabbling in PowerShell for a while and I use a Mac, so there's some usefulness in me creating macOS-based PS scripts.
* Second, I wanted to learn how to build modules. Scripts are good, but modules let your work be of more use to other powershell users. Most of the modules I plan on building will be macOS-focused, but should be portable to Linux without a lot of work. I will not be doing that work. Windows has plenty of toys, this is for the poor kids.

The idea here is to, as makes sense, replicate the "Get-ComputerInfo" module that is (currently) a Windows-only PS module. I'm not going for 1:1, some of it is Windows only, and would not make sense on a Mac. For example, OSType is useful on Windows given the many different versions of Windows. For macOS, it's not of any use, given that what's left of macOS Server is an application, not an actual OS version anymore. So this will most likely always be shorter than the Windows version. (Current list of parameters at bottom of this page)

Right now, it's basic. You run it with or without input parameters, (those have to match the keys in the hashtable). If you run with no parameters, you get everything. If you run with one or more parameters, you get those. There's no "all", that's just no parameters. There's some comment-based help, so "Get-Help Get-MacInfo" will get you something. Not sure yet how useful it is, powershell help is a bit odd still.

## Current Key List

(yes, I know some of it is redundant. One day it might not be.)

* `macOSBuildLabEx`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Darwin Kernel Version`
* `macOSCurrentVersion`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`macOS Version`
* `macOSCurrentBuildNumber`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`macOS Build Number`
* `macOSProductName`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`macOS Product Name`
* `macOSDarwinVersion`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`macOS Darwin Version`
* `EFIVersion`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`EFI Version`
* `SMCVersion`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`SMC Version`
* `HardwareSerialNumber`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Computer serial number`
* `HardwareUUID`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Computer UUID`
* `HardwareModelName`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Computer Model Name`
* `HardwareModelID`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Computer Model Name and Number`
* `CPUArchitecture`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`The bit architecture of the CPU. This will probably always be x86_64 barring a move to ARM`
* `CPUName`                      
* `CPUSpeed`
* `CPUCount`
* `CPUCoreCount`
* `CPUL2CacheSize`
* `CPUBrandString`
* `L3CacheSize`
* `RAMAmount`
* `AppMemoryUsedGB`
* `VMPageFile`
* `VMSwapInUseGB`
* `BootDevice`
* `FileVaultStatus`
* `EFICurrentLanguage`
* `DSTStatus`
* `TimeZone`
* `UTCOffset`
* `DNSHostName`
* `LocalHostName`
* `NetworkServiceList`
* `CurrentUserName`
* `CurrentUserUID`
* `CurrentDateTime`
* `LastBootDateTime`
* `Uptime`

