# Get Steam game information, by name of install path folder (getGameInfoByFolder)

## Summary
Searches for a specific installed game on Steam. If it's found, you get details about the game. 

## Arguments
* `string`: The name of the folder used by the game.
    * As an example, Forza Horizon 5 is `ForzaHorizon5`, Wallpaper Engine is `wallpaper_engine` and Overwatch 2 is `Overwatch`. It's not consistent, so you need to check. You're probably better off using `getGameInfoByID` or `getGameInfoByName`.

## Changes with options

**This section only applies to V2.2.0+**

Memory Settings - _no effect if Should Index Library is false_
* **Partial**: `indexSteamGames` is called on every function run, checking all installed Steam games again.
* **None**: Same as Partial.

Suppress Exceptions
* **True**: `DirectoryNotFoundException` and `InvalidOperationException` are no longer thrown. Instead, a blank `GameStruct` is returned.

Should Index Library
* **False**: Any `GameStruct` returned will not return `steamGameID`, because there's no way to know the ID without indexing.

## Possible Exceptions
_Earlier versions of documentation used to show exceptions possible in the stack trace from other functions. This has been removed and instead replaced by the relevant functions you should check._

* `DirectoryNotFoundException`: The game isn't installed.
* `InvalidOperationException`: There's no Steam libraries on the system to scan.

Also check: [[indexSteamGames]]

## Returns
* `GameStruct` containing:
    * `string` steamGameID: the Steam App ID of the game
    * `string` steamGameName: the Steam game name, as shown on Steam
    * `string` steamGameLocation: the full install path to the game, including drive letter

## Usage
```c#
GameStruct gameInfo = steamGameLocator.getGameInfoByFolder("Overwatch"); // C#
```
```vb
Dim gameInfo As GameStruct = steamGameLocator.getGameInfoByFolder("Overwatch") ' VB
```

## Additional Notes
If no indexing has taken place before this function is run, it will first run before giving you a response. Therefore, your first run may be substantially slower than function calls afterwards. You can re-index at any point by running `indexSteamGames`, noting the limitations behind `getSteamLibraryLocations`. You may be better off re-initialising the object.

## Changelog
* V2.2.0
    * Added options
* V2.1.0
    * Switched to using indexed Steam game list
* V2.0.0
    * Improved exception stack trace
* V1.0.1
    * Fixed bugs preventing correct functionality if you hadn't checked if Steam was installed / Steam directory first
* V1.0.0
    * Introduced