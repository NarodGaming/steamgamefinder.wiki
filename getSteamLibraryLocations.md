# Get Steam library locations (getSteamLibraryLocations)

## Summary
Gets all Steam library locations on the system, and returns them as a list. You'll get an exception if Steam isn't installed.

## Arguments
None

## Possible Exceptions
* `DirectoryNotFoundException`: See `getSteamInstallLocation`
* `SecurityException`: See `getSteamInstallLocation`
* `Exception`: Generic exceptions could be caused by `getSteamInstallLocation` or something else. Open an issue with the stack trace & extra details.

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
* V2.0.0
    * Improved exception stack trace
* V1.0.0
    * Introduced