# Get is Steam installed (getIsSteamInstalled)

## Summary
Checks if Steam is installed.

## Arguments
None

## Changes with options
**This section only applies to V2.2.0+**

Memory Settings
* **None**: Will recheck if Steam is installed every time this function is called, not caching the result.

## Possible Exceptions
* `ArgumentNullException`: Could be caused by insufficient permissions. You'll need elevated privileges to check for their Steam status.
    * The exact reason of cause is because access was not granted to the registry. If this still happens with elevation, then your user has a particularly odd set-up.
* `Exception`: Other exceptions possible but not qualified. Please open an issue with the stack trace & as much detail as possible.

## Returns
* `bool`: 
    * `true` when Steam is installed. 
    * `false` when Steam is NOT installed.

## Usage
```c#
bool steamInstalled = steamGameLocator.getIsSteamInstalled(); // C#
```
```vb
Dim steamInstalled As Boolean = steamGameLocator.getIsSteamInstalled() ' VB
```

## Additional Notes
This is only checked the _first_ time this function is run. The result is stored and then provided again on subsequent runs. This means if Steam is installed/uninstalled whilst your program is running, you won't receive a new response. You can initialise the object again to remedy this.

## Changelog
* V2.2.0
   * Added options
* V2.0.0
    * Improved exception stack trace
* V1.0.0
    * Introduced