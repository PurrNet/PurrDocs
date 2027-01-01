---
description: Run a Nakama server on your computer and use it for sign-in, lobbies and matchmaking in PurrLobby.
icon: server
---

# Nakama

[Nakama](https://heroiclabs.com/) by Heroic Labs is an open-source game server with accounts, matchmaking, chat, leaderboards and storage. Use it with PurrLobby if you want your lobbies and the rest of your online game on one server, hosted by you or on Heroic Cloud.

{% hint style="success" %}
Heroic Labs is a PurrNet sponsor. Nakama's server is Apache 2.0 licensed and free to host yourself, and you can move to their managed [Heroic Cloud](https://heroiclabs.com/pricing/) later.
{% endhint %}

{% embed url="https://youtu.be/sDNF1NjTM1A" %}

## Install the Unity package

1. Open **Tools → PurrNet → PurrNet Packages**, find **Nakama** and click **Install**.
2. Set **Project Settings → Player → Api Compatibility Level** to **.NET Standard 2.1**.
3. For Android, also turn on **Use System TLS** there.

{% hint style="warning" %}
Don't install it from the Asset Store or a `.unitypackage`. PurrLobby only finds the version from the package manager.
{% endhint %}

## Start a server on your computer

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Save the PostgreSQL `docker-compose.yml` from [Heroic Labs' guide](https://heroiclabs.com/docs/nakama/getting-started/install/docker/) in a new folder.
3. In that folder, run:

```bash
docker compose up
```

Then assign `Orchestrator.Nakama` from `Assets/PurrLobby/Providers/Nakama/Preset` to your **LobbyManager** and press play. It already points at this server.

To see the accounts and matches appear, open `http://127.0.0.1:7351` and sign in with `admin` and `password`.

## Choose how the match runs

`Orchestrator.Nakama` also sends the match itself through Nakama, over a WebSocket. That's fine for card and board games, and too slow for shooters or racing.

For a fast game, put another asset in the orchestrator's **Game Allocator** slot and keep Nakama for the rest:

| Game allocator | The match runs over |
| --- | --- |
| `PurrTransportGameAllocator` | [PurrTransport](../../systems-and-modules/transports/purr-transport.md) |
| `SteamGameAllocator` | Steam |
| [Your own](custom-providers.md) | Any transport |

## Use your real server

Change the `Nakama Config` asset in the preset folder, or create one under **Create → PurrLobby → Nakama → Config** and assign it to the session provider:

| Setting | Your computer | Your server or Heroic Cloud |
| --- | --- | --- |
| Scheme | `Http` | `Https` |
| Host | `127.0.0.1` | The address of your server |
| Port | `7350` | Usually `443` |
| Server Key | `defaultkey` | The key you set on the server |

{% hint style="warning" %}
Change the server key from `defaultkey` before anyone else can reach your server.
{% endhint %}

## Next

* [More about Nakama](nakama/details.md): whether the server key is safe to ship, what the lobby browser can show, and every setting.
* [Providers](providers.md): the other backends.
* [Nakama's documentation](https://heroiclabs.com/docs/nakama/): accounts, storage, leaderboards and server code.
