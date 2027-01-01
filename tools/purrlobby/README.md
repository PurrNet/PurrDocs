---
description: Finished lobby and matchmaking menus for games made with PurrNet Lion in Unity, on PurrNet Services, Steam or Nakama.
icon: users
---

# PurrLobby for PurrNet Lion

PurrLobby gives a game made with [PurrNet Lion](../../getting-started/README.md) finished multiplayer menus: players create a lobby, share a code, chat, ready up, and enter your game scene together. You pick a backend, set your scene and restyle the screens.

{% embed url="https://youtu.be/7LYEeXx0ZBo" %}

## What you get

* **The screens**: main menu, create a lobby, join with a code, lobby browser, matchmaking, and the lobby with its player list and chat.
* **The way into the game**: it loads your scene, connects everyone, and brings them back to the menu afterwards.
* **In the game**: a pause menu, reconnecting, and ending the match for everyone.
* **Your look**: every screen is a prefab, and the colors come from one asset.

## Choose a backend

| Backend | Lobby browser | Matchmaking | What to install |
| --- | --- | --- | --- |
| [PurrNet Services](providers.md#purrnet-services) | ✓ | ✓, with [queues and ranks](matchmaking.md) | [PurrServices](../../services/install-purrservices.md) |
| [Steam](providers.md#steam) | ✓ | ✓ | [Steamworks.NET](https://github.com/rlabrecque/Steamworks.NET) |
| [Nakama](nakama.md) | Shows ids only | ✓ | [Nakama Unity](https://github.com/heroiclabs/nakama-unity) |

Not sure? Start with PurrNet Services, which the sample uses. Changing it later means assigning another asset.

## Install

1. In Unity (2022.3 or newer), open **Tools → PurrNet → PurrNet Packages** (`Ctrl+Shift+Alt+P`).
2. Find **PurrLobby**, pick a version and click **Install**. Do the same for the package of your backend.

These pages are for PurrLobby 2.0, which is in beta. Then [run the sample](getting-started.md).

## Keep your changes when you update

{% hint style="warning" %}
An update replaces the files in `Assets/PurrLobby`, including prefabs you edited there.
{% endhint %}

Copy a prefab or asset to your own folder before you change it, and use the copy. If you did edit files of the package, uncheck them in Unity's import window when you update.

## Coming from 1.x

From 2.0 on, PurrLobby has its own UI kit and doesn't need PurrUI anymore. If you built your own screens, commit your project, then run **Tools → PurrNet → PurrLobby → Move Screens Off PurrUI...**. In your code, replace `using PurrNet.UI;` with `using PurrNet.Lobby.UI;`, and reference the `PurrNet.Lobby.UI` assembly.

## Next

* [Getting started](getting-started.md): run the sample, then use your own game scene.
* [Matchmaking queues](matchmaking.md): press one button and get a match.
* [Lobbies](../../services/backend/lobbies.md): build your own lobby screens in code instead.
