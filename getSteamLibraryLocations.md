# Get Steam library locations (getSteamLibraryLocations)

## Summary
Gets all Steam library locations on the system, and returns them as a list.

## Arguments
None

## Changes with options
**This section only applies to V2.2.0+**

Memory Settings
* **None**: Will recheck Steam install location & library locations every time this function is called, not caching the result.

Suppress Exceptions
* **True**: Will prevent `getSteamInstallLocation` throwing an exception, thereby returning a blank List in this function.

## Possible Exceptions
_Earlier versions of documentation used to show exceptions possible in the stack trace from other functions. This has been removed and instead replaced by the relevant functions you should check._

See [[getSteamInstallLocation]]

## Returns
`List<String>`: Contains paths of Steam library locations, specifically the folder containing `libraryfolder.vdf` and `steam.dll` by default.

## Usage
```c#
List<String> steamLibraryPaths = steamGameLocator.getSteamLibraryLocations(); // C#
```
```vb
Dim steamLibraryPaths As New List(Of String) = steamGameLocator.getSteamLibraryLocations() ' VB
```

## Additional Notes
This is only checked the _first_ time this function is run. The result is stored and then provided again on subsequent runs. This means if libraries are changed whilst your program is running, you won't receive a new response. You can initialise the object again to remedy this.

## Changelog
* V2.2.0
    * Added options
* V2.0.0
    * Improved exception stack trace
* V1.0.0
    * Introduced