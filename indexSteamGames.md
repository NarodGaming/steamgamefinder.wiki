# Index installed Steam games (indexSteamGames)

## Summary
Indexes all Steam games installed on the system. This is run automatically when needed, so you only need to run this if you'd like to re-index, or pre-index before searching for games.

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

## Changelog
* V2.1.0
    * Introduced