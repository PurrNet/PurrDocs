---
description: The backends PurrLobby comes with, their preset assets, and every setting of them.
icon: plug
---

# Providers

A backend is an orchestrator asset with four providers: sign-in, lobbies, matchmaking, and the game allocator, which connects the match. Assign one of these to your **LobbyManager**, from `Assets/PurrLobby/Providers`:

| Orchestrator | Players sign in with | The match runs over |
| --- | --- | --- |
| `PurrNet/Preset/Orchestrator.PurrNet` | Their device | PurrTransport |
| `PurrNet/Preset/Orchestrator.PurrNetSteam` | Steam | PurrTransport |
| `PurrNet/Preset/Matchmaking/Orchestrator.ServiceCasual` | Their device | PurrTransport, from a [queue](matchmaking.md) |
| `PurrNet/Preset/Matchmaking/Orchestrator.ServiceRanked` | Steam | A dedicated server, from a [queue](matchmaking.md) |
| `Steam/Preset/Orchestrator.Steam` | Steam | Steam |
| `Nakama/Preset/Orchestrator.Nakama` | Their device | Nakama |

Every slot works on its own, so you can combine them. Nakama lobbies with a match over PurrTransport is a common choice: only swap the asset in **Game Allocator**.

## PurrNet Services

Needs [PurrServices](../../services/install-purrservices.md), linked to your project.

| Provider | Settings |
| --- | --- |
| `PurrNetSessionProvider` | None. Shows a sign-in screen the first time. |
| `PurrNetLobbyProvider` | **Max Players**, 8 in the preset |
| `PurrTransportGameAllocator` | **Game Scene**. **Use P2P** connects players directly if possible, and is on by default. |

With `Orchestrator.PurrNetSteam`, players sign in with their Steam account. It also needs Steamworks.NET, PurrServices 1.2.0 or newer, and your own App ID and key under **Players → Sign-in → Steam** on the [dashboard](../../services/backend/sign-in/steam.md). Valve's test app 480 doesn't work.

## Steam

Needs [Steamworks.NET](https://github.com/rlabrecque/Steamworks.NET), and works on Windows, macOS and Linux. Invites from the Steam overlay work without any setup.

| Provider | Settings |
| --- | --- |
| `SteamSessionProvider` | None. Uses the running Steam client. |
| `SteamLobbyProvider` | **Max Players**, 4 in the preset |
| `SteamGameAllocator` | **Game Scene** |

## Nakama

See [Nakama](nakama.md).

## The default matchmaker

Every backend but Nakama and the two queue presets uses `LobbyMatchmaker`: **Matchmake** joins an open lobby, or creates one if there is none.

| Setting | What it does |
| --- | --- |
| Lobby Provider | The provider whose lobbies it searches. Change it when you switch the lobby provider. |
| Lobby Name Prefix | The name of the lobbies it creates. Default `Matchmaking`. |

## Good to know

* **Buttons hide themselves.** A lobby provider says what it supports, and the menu hides the rest. Nakama, for example, has no private lobbies.
* **A missing package** shows a warning with an install button on the **LobbyManager**.

## Next

* [Matchmaking queues](matchmaking.md): casual and ranked matches.
* [Custom providers](custom-providers.md): use a backend that isn't listed here.
