# Get Steam game information, by name of game (getGameInfoByName)

## Summary
Searches for a specific installed game on Steam. If it's found, you get details about the game. If it isn't, or Steam isn't installed, you'll get an exception.

## Arguments
* `string`: The name of the game as shown on Steam
    * This can be changed by the devs at any point. For example, when a game leaves beta or is otherwise upgraded, like CS:GO to CS2.

## Possible Exceptions
* `DirectoryNotFoundException`: Either the game isn't installed, or you should see `indexSteamGames`
* `SecurityException`: See `indexSteamGames`
* `Exception`: Generic exceptions could be caused by `indexSteamGames` or something else. Open an issue with the stack trace & extra details.

## Returns
* GameStruct containing:
    * string steamGameID: the Steam App ID of the game
    * string steamGameName: the Steam game name, as shown on Steam
    * string steamGameLocation: the full install path to the game, including drive letter

## Usage
```c#
GameStruct gameInfo = steamGameLocator.getGameInfoByFolder("Overwatch 2"); // C#
```
```vb
Dim gameInfo As GameStruct = steamGameLocator.getGameInfoByFolder("Overwatch 2") ' VB
```

## Additional Notes
If no indexing has taken place before this function is run, it will first run before giving you a response. Therefore, your first run may be substantially slower than function calls afterwards. You can re-index at any point by running `indexSteamGames`, noting the limitations behind `getSteamLibraryLocations`. You may be better off re-initialising the object.

## Changelog
* V2.1.0
    * Introduced