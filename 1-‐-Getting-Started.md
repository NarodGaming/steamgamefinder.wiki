# Basic Instructions on Getting Started

Begin by adding the package to your solution / project. You can use [NuGet Package Manager (Narod.SteamGameFinder)](https://www.nuget.org/packages/Narod.SteamGameFinder/), or find the compiled .dll files in the [release menu in GitHub](https://github.com/NarodGaming/steamgamefinder/releases), or download and compile the source for yourself.

## Importing & init

Add it as a reference within your code

```c#
using Narod.SteamGameFinder; // C#
```
```vb
Imports Narod.SteamGameFinder ' VB.NET
```

Create an instance of SteamGameLocator (you can have multiple if you wish, though there's no functional reason to do so as of time of writing, there could be valid reasons to do so in the future)

```c#
SteamGameLocator steamGameLocator = new(); // C#
```
```vb
Dim steamGameLocator as New SteamGameLocator ' VB.NET
```

You are now ready to begin locating steam games. Each function has a dedicated page, you're looking for:
* `getIsSteamInstalled`
* `getSteamInstallLocation`
* `getSteamLibraryLocations`
* `getGameInfoByFolder`
* `getGameInfoByID`
* `getGameInfoByName`
* `getAllGames`
* `indexSteamGames`