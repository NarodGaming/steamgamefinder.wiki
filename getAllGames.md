# Get all installed Steam games (getAllGames)

## Summary
Provides a list of all Steam games installed on the system. If there's no games installed, you'll instead get an empty list. If Steam isn't installed, you'll get an exception.

## Arguments
None

## Possible Exceptions
* `DirectoryNotFoundException`: See `indexSteamGames`
* `SecurityException`: See `indexSteamGames`
* `Exception`: Generic exceptions could be caused by `indexSteamGames` or something else. Open an issue with the stack trace & extra details.

## Returns
`List<GameStruct>`: A list of `GameStruct` containing all the steam games installed.
* `GameStruct` contains:
    * `string` steamGameID: the Steam App ID of the game
    * `string` steamGameName: the Steam game name, as shown on Steam
    * `string` steamGameLocation: the full install path to the game, including drive letter

## Usage
```c#
List<GameStruct> allInstalledGames = steamGameLocator.getAllGames(); // C#
```
```vb
Dim allInstalledGames As New List(Of GameStruct) = steamGameLocator.getAllGames() ' VB
```

## Additional Notes
If no games are installed, you'll get a blank list back, with no exception thrown or error message. This could be a good alternative if you prefer alternative error handling to what I provided, as you can simply check through the information listed as you wish and implement different functionality.

## Changelog
* V2.1.0
    * Introduced