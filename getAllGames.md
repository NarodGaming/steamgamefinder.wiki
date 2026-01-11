# Get all installed Steam games (getAllGames)

## Summary
Provides a list of all Steam games installed on the system. If there's no games installed, you'll instead get an empty list.

## Arguments
None

## Changes with options

**This section only applies to V2.2.0+**

Memory Settings
* **Partial**: Games will be re-scanned every time this function is run.
* **None**: Same as Partial.

Should Index Library
* **False**: This function will always return `InvalidOperationException`, as it isn't possible to fetch all the games without indexing them.

## Possible Exceptions
_Earlier versions of documentation used to show exceptions possible in the stack trace from other functions. This has been removed and instead replaced by the relevant functions you should check._
* `InvalidOperationException`: Caused by disabling indexing, but still calling this function.

Also check: [[indexSteamGames]]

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
_This advice is specific to V2.1.0 and below_

If no games are installed, you'll get a blank list back, with no exception thrown or error message. This could be a good alternative if you prefer alternative error handling to what I provided, as you can simply check through the information listed as you wish and implement different functionality.

## Changelog
* V2.2.0
    * Add options
* V2.1.0
    * Introduced