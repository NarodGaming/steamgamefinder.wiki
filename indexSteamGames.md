# Index installed Steam games (indexSteamGames)

## Summary
Indexes all Steam games installed on the system. This is run automatically when needed, so you only need to run this if you'd like to re-index, or pre-index before searching for games.

## Arguments
None

## Changes with options
**This section only applies to V2.2.0+**

Memory Settings
* **Partial**: You should no longer manually run this function, because the result of it can never be used. Instead, it will be called internally when required.
* **None**: Same as Partial.

Suppress Exceptions
* **True**: `InvalidOperationException` is no longer thrown. Instead, the list of indexed games will be empty.

Should Index Library
* **False**: This function instantly returns without doing anything.

## Possible Exceptions
_Earlier versions of documentation used to show exceptions possible in the stack trace from other functions. This has been removed and instead replaced by the relevant functions you should check._

* `InvalidOperationException`: There's no Steam libraries on the system to scan.

See also [[getSteamLibraryLocations]]

## Returns
None

## Usage
```c#
steamGameLocator.indexSteamGames(); // C#
```
```vb
steamGameLocator.indexSteamGames() ' VB
```

## Additional Notes
None

## Changelog
* V2.2.0
    * Added options
* V2.1.0
    * Introduced