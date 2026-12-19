# Hot Potato Game Manager

Hot Potato Game Manager is a Dalamud plugin for Final Fantasy XIV that helps manage a party-based Hot Potato dice game.

The plugin reads party rolls, tracks turn order and adds new elimination numbers each round. Its in-game window displays the current roster and active numbers.

## Build and run

The [C# project](HotPotatoPlugin/HotPotatoPlugin.csproj) uses Dalamud.NET.Sdk 15.0.0. A local build requires a compatible .NET SDK and Dalamud development environment.

```sh
dotnet build HotPotatoPlugin.sln
```

With the plugin loaded through Dalamud in XIVLauncher, `/hotpotato` opens the game manager. Players roll with `/dice party`. Matching an active number eliminates the player. The final remaining player wins.

## Disclaimer

Hot Potato Game Manager is an independent third-party plugin unaffiliated with Square Enix.
