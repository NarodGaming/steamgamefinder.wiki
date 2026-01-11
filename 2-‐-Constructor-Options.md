# Constructor Options

**This page only applies to V2.2.0 and above**

There's a couple of options you can manually set to change the functionality of the library to better suit your requirements, these are listed below, along with how they impact the various functions.

The regular settings are designed for backwards compatibility. These are:

* **Memory Settings**: Full
* **Suppress Exceptions**: False -  _You should set this to `true` yourself. See [[3 ‐ Future Changes]]_
* **Should Index Library**: True

**It is recommended you actually change `Suppress Exceptions` to `true`**

## Example of options set in configurator

If you like the defaults, then there's no need to pass these through again:

```c#
var locator = new SteamGameLocator() // C#
```
```vb
Dim locator = New SteamGameLocator() ' VB.NET
```

In order to configure them, you can create them with `SteamGameLocatorOptions`:

```c#
// C#
var locator = new SteamGameLocator(new SteamGameLocatorOptions {
    MemorySettings = MemorySettings.Partial, 
    SuppressExceptions = true, 
    ShouldIndexLibrary = false 
});
```
```vb
' VB.NET
Dim locator = New SteamGameLocator(New SteamGameLocatorOptions With {
    .MemorySettings = MemorySettings.Partial,
    .SuppressExceptions = True,
    .ShouldIndexLibrary = False
})
```

## Memory Settings

This configures if the Steam Game Locator should remember previous outputs, and if so, to what level.

* **Full (Default)**: Once the functions relating to searching for Steam, libraries and games has been run for the first time, the results will be stored and returned on subsequent runs. This means any changes that take place on the system (e.g. a game install / uninstall) will not be registered automatically.
* **Partial**: Like full, it will remember the Steam install location and library locations. However, it will re-scan for games every time any function relating to searching for a game is called, or the full install list is returned.
* **None**: No results will be stored for future use. Any query on Steam, library locations or game installs will be re-scanned every time.

## Suppress Exceptions

This configures what exceptions the Steam Game Locator should throw, or suppress.

* **False (Default)**: Exceptions will not be suppressed, and any exceptions will be thrown. This means on any unsuccessful game search, issue finding Steam and so on, you'll receive a relevant exception. This means you'll likely need to wrap any calls to these functions in a try catch statement.
* **True (future)**: _Will be default in a later release_ Exceptions will only be thrown when they're of error/critical level, such as a failure to check the registry due to permissions issues. Where exceptions on "False" mode would be thrown, a blank `GameStruct` is returned instead. This means you don't need to wrap all calls to functions in a try catch statement, and can instead check if the `GameStruct` contents (any of them) are null.

## Should Index Library

This configures if Steam Game Locator is allowed to index the Steam library or not.

* **True (Default)**: The Steam game library will be indexed. Once indexed, requests to find games will be returned much faster, as will the full list of games. However, the first index may be slow (especially on systems with HDD/USB based Steam libraries, or weirder configurations).
* **False**: No indexing will take place, and alternative searching methods will be employed for finding games. `getAllGames` and `getGameInfoByName` will be disabled (Exception thrown, even with _Suppress Exceptions: True_), as returning these requires the indexing method to run.