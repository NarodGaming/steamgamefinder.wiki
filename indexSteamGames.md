# Index installed Steam games (indexSteamGames)

## Arguments
None

## Possible Exceptions
* `DirectoryNotFoundException`: See `getSteamLibraryLocations`
* `SecurityException`: See `getSteamLibraryLocations`
* `Exception`: Generic exceptions could be caused by `getSteamLibraryLocations` or something else. Open an issue with the stack trace & extra details.

## Returns
None

## Usage
```c#
steamGameLocator.indexSteamGames(); // C#
```
```vb
steamGameLocator.indexSteamGames() ' VB
```