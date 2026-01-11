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

## Configuring options

**This section only applies to V2.2.0+**

Take a look at the [[2 ‐ Constructor Options]] page to see the settings available. You'll also find information on each functions page as to how the settings may change the base functionality.

## Further usage

You are now ready to begin locating steam games. Each function has a dedicated page you'll find below.

It's important to note that out of order running of these is handled for you. For example, you can jump straight away to querying a game install without indexing or checking if Steam is installed yourself, though the exceptions thrown (by default, this is configurable) mean you'll probably want to at least check if Steam is installed before proceeding.

Don't like the built in error throwing? Take a look at the [[2 ‐ Constructor Options]] page, or use [[getAllGames]], as it only throws exceptions at error/critical level.

* [[getIsSteamInstalled]]
* [[getSteamInstallLocation]]
* [[getSteamLibraryLocations]]
* [[getGameInfoByFolder]]
* [[getGameInfoByID]]
* [[getGameInfoByName]]
* [[getAllGames]]
* [[indexSteamGames]]

