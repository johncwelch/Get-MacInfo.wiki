# Installing Get-MacInfo
So this is currently manual. I may see about posting it up on a major distro sight. May not. Anyway, it's pretty straightforward:

1. Please have PowerShell installed first. Don't be that guy.
2. Decide where you want this to go. For ease of use, you should put it in one of the main paths. If you want it only to be used by a specific user, that's ~/.local/share/powershell/Modules/, for all users it's /usr/local/share/powershell/Modules/ (which may or may not exist. If you're using a preview version, there's also /usr/local/microsoft/powershell/7-preview/Modules (for version 7.x) previews
3. Regardless of where you decide to install it, create a directory in the Modules directory called "Get-MacInfo" and give it appropriate permissions for that location
4. You only need two files in that location, Get-MacInfo.psd1 (the module manifest) and Get-MacInfo.psm1 (the actual module file)
5. Make sure you give the two files the correct permissions for the location in which you install them.
6. Assuming you installed the module in a location in one of the paths shown by `$env:PSModulePath` when run within PowerShell, if you run Get-Module -ListAvailable you should see an entry that reads: 

|ModuleType|Version|PreRelease|Name|PSEdition|ExportedCommands|
|----------|-------|----------|----|---------|----------------|
|Script|1.0| |Get-MacInfo|Desk|Get-MacInfo|

If you see that, you can just start using the Get-MacInfo command without having to load anything. When you run the command the first time, it will automatically load the module. 
## Command Syntax
This is on the main page of the wiki, along with the individual keys, but just as a refresher:
* To get all the key/value pairs: `Get-MacInfo`
* To get a single key/value pair: `Get-MacInfo <key name>` or `Get-MacInfo -keys <key name>`
* To get multiple key/value pairs: `Get-MacInfo <key name>,<another key name>` or `Get-MacInfo -keys <key name>,<another key name>`

If you have any issues, check the basics. This is not a very complex module. Oh, and it only works on macOS. But porting it to Linux should be easy enough. For someone who is not me.