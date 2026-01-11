# Get Steam game information, by name of game (getGameInfoByName)

## Summary
Searches for a specific installed game on Steam. If it's found, you get details about the game.

## Arguments
* `string`: The name of the game as shown on Steam
    * This can be changed by the devs at any point. For example, when a game leaves beta or is otherwise upgraded, like CS:GO to CS2.

## Changes with options

**This section only applies to V2.2.0+**

Memory Settings
* **Partial**: `indexSteamGames` is called on every function run, checking all installed Steam games again.
* **None**: Same as Partial.

Suppress Exceptions
* **True**: `DirectoryNotFoundException` is no longer thrown. Instead, a blank `GameStruct` is returned.

Should Index Library
* **False**: This function will always return `InvalidOperationException`, as this function is no longer possible.

## Possible Exceptions
_Earlier versions of documentation used to show exceptions possible in the stack trace from other functions. This has been removed and instead replaced by the relevant functions you should check._
* `DirectoryNotFoundException`: The game isn't installed.

See also: [[indexSteamGames]]

## Returns
* `GameStruct` containing:
    * `string` steamGameID: the Steam App ID of the game
    * `string` steamGameName: the Steam game name, as shown on Steam
    * `string` steamGameLocation: the full install path to the game, including drive letter

## Usage
```c#
GameStruct gameInfo = steamGameLocator.getGameInfoByName("Overwatch 2"); // C#
```
```vb
Dim gameInfo As GameStruct = steamGameLocator.getGameInfoByName("Overwatch 2") ' VB
```

## Additional Notes
If no indexing has taken place before this function is run, it will first run before giving you a response. Therefore, your first run may be substantially slower than function calls afterwards. You can re-index at any point by running `indexSteamGames`, noting the limitations behind `getSteamLibraryLocations`. You may be better off re-initialising the object.

## Changelog
* V2.2.0
    * Added options
* V2.1.0
    * Introduced