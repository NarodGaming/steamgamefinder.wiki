# Get Steam game information, by Steam App ID (getGameInfoByID)

## Summary
Searches for a specific installed game on Steam. If it's found, you get details about the game.

## Arguments
* `string`: The Steam App ID of the game.
    * Use a site like [SteamDB](https://steamdb.info/apps/). You can also browse to the store page and find the ID at the end of the URL.

## Changes with options
**This section only applies to V2.2.0+**

Memory Settings - _no effect if Should Index Library is false_
* **Partial**: `indexSteamGames` is called on every function run, checking all installed Steam games again.
* **None**: Same as Partial.

Suppress Exceptions:
* **True**: `DirectoryNotFoundException` and `InvalidOperationException` are no longer thrown. Instead, a blank `GameStruct is returned.`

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
GameStruct gameInfo = steamGameLocator.getGameInfoByID("2357570"); // C#
```
```vb
Dim gameInfo As GameStruct = steamGameLocator.getGameInfoByID("2357570") ' VB
```

## Additional Notes
If no indexing has taken place before this function is run, it will first run before giving you a response. Therefore, your first run may be substantially slower than function calls afterwards. You can re-index at any point by running `indexSteamGames`, noting the limitations behind `getSteamLibraryLocations`. You may be better off re-initialising the object.

## Changelog
* V2.2.0
    * Added options
* V2.1.0
    * Switched to using indexed Steam games
* V2.0.0
    * Introduced