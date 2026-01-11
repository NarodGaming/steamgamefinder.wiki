# Get Steam install location (getSteamInstallLocation)

## Summary
Checks where Steam is installed. You'll get an exception if Steam isn't installed.

## Arguments
None

## Changes with options
**This section only applies to V2.2.0+**

Memory Settings
* **None**: Will recheck Steam install location every time this function is called, not caching the result.

Suppress Exceptions
* **True**: `DirectoryNotFoundException` will no longer be thrown. Instead, this function will return `null`.

## Possible Exceptions
* `DirectoryNotFoundException`: Happens if Steam is not installed. Use `getIsSteamInstalled` first to prevent.
* `SecurityException`: Could be caused by insufficient permissions. You'll need elevated privileges to check for their Steam install location.
    * The exact reason of cause is because access was not granted to the registry. If this still happens with elevation, then your user has a particularly odd set-up.
* `Exception`: Other exceptions possible but not qualified. Please open an issue with the stack trace & as much detail as possible.

## Returns
`string`: Steam install location.

## Usage
```c#
string steamInstallPath = steamGameLocator.getSteamInstallLocation();
```
```vb
Dim steamInstallPath as String = steamGameLocator.getSteamInstallLocation();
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