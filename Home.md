# Main
***
_(I love that of all the markup languages you can use for this, "HTML" isn't an option. Sigh.)_

So because the readme gets a bit long, I'm putting some basic info here.

## Purpose
* First, I've been dabbling in PowerShell for a while and I use a Mac, so there's some usefulness in me creating macOS-based PS scripts.
* Second, I wanted to learn how to build modules. Scripts are good, but modules let your work be of more use to other powershell users. Most of the modules I plan on building will be macOS-focused, but should be portable to Linux without a lot of work. I will not be doing that work. Windows has plenty of toys, this is for the poor kids.

The idea here is to, as makes sense, replicate the "Get-ComputerInfo" module that is (currently) a Windows-only PS module. I'm not going for 1:1, some of it is Windows only, and would not make sense on a Mac. For example, OSType is useful on Windows given the many different versions of Windows. For macOS, it's not of any use, given that what's left of macOS Server is an application, not an actual OS version anymore. So this will most likely always be shorter than the Windows version. (Current list of parameters at bottom of this page)

Right now, it's basic. You run it with or without input parameters, (those have to match the keys in the hashtable). If you run with no parameters, you get everything. If you run with one or more parameters, you get those. There's no "all", that's just no parameters. There's some comment-based help, so "Get-Help Get-MacInfo" will get you something. Not sure yet how useful it is, powershell help is a bit odd still.

## Important Warning(s)
* This checks to see if its running under macOS. If it isn't, it fusses at you and exits
* This was built under the 7.1 preview, so it should work under version 7. I've not tested it under 6. You've been warned

## Current Key List

(yes, I know some of it is redundant. One day it might not be.)

|Key|Value|Source|
|---|-----|------|
|macOSBuildLabEx|Darwin Kernel Version|uname|
|macOSCurrentVersion|macOS Version|sw-ver|
|macOSCurrentBuildNumber|macOS Build Number|sw-ver|
|macOSProductName|macOS Product Name|sw-ver|
|macOSDarwinVersion|macOS Darwin Version|uname|
|EFIVersion|EFI Version|system_profiler|
|SMCVersion|SMC Version|system_profiler|
|HardwareSerialNumber|Computer serial number|system_profiler|
|HardwareUUID|Computer UUID|system_profiler|
|HardwareModelName|Computer Model Name|system_profiler|
|HardwareModelID|Computer Model Name and Number|system_profiler|
|CPUArchitecture|The bit architecture of the CPU.|uname|
|CPUName|CPU Family Name|system_profiler|
|CPUSpeed|CPU Reported Speed in GHz|system_profiler|
|CPUCount|Number of Physical CPUs|system_profiler|
|CPUCoreCount|Number of Cores in CPU(s)|system_profiler|
|CPUL2CacheSize|CPU L2 Cache Size|system_profiler|
|CPUBrandString|"Official" Name of the CPU|sysctl|
|L3CacheSize|CPU L3 Cache size|system_profiler|
|RAMAmount|Amount of Physical RAM installed|system_profiler|
|AppMemoryUsedGB|Application Memory in use|sysctl|
|VMPageFile|Location of the swap files|sysctl|
|VMSwapInUseGB|Amount of Swap in use|sysctl|
|BootDevice|The physical boot device|bless|
|FileVaultStatus|Is FileVault Enabled|fdesetup|
|SIPStatus|Is SIP enabled|csrutil|
|EFICurrentLanguage|Language computer is set to|Get-Culture|
|DSTStatus|Is DST in use|Get-Date|
|TimeZone|Current Time Zone|Get-TimeZone|
|UTCOffset|Offset of current time zone from UTC|Get-TimeZone|
|DNSHostName|DNS Host Name of Computer|scutil|
|LocalHostName|Local Host Name of Computer|scutil|
|NetworkServiceList|Current Network Services (NOT PORTS)|networksetup|
|CurrentUserName|Active Short User Name|AppleScript|
|CurrentUserUID|Active User ID|AppleScript|
|CurrentDateTime|Current computer date & time|Get-Date|
|LastBootDateTime|Date of last boot|who|
|Uptime|Uptime|Get-Uptime|

## Syntax
There's a few variations. To get everything, just use Get-MacInfo without any parameters. To choose a parameter, you have two methods:

1. Get-MacInfo comma-delimited string of key names
2. Get-MacInfo -keys comma-delimited string of key names

So it's pretty simple. 