---
description: Whether Nakama's server key is safe to ship, what PurrLobby's lobby browser shows with Nakama, and every setting.
---

# More about Nakama

The server key, the lobby browser, and every setting of PurrLobby's Nakama providers.

## Is the server key safe to ship?

Yes. Every Nakama client has it, and it only allows signing in. With the key alone, somebody can create an account on your server, but can't play as someone else.

* Before you release, set new random values for `server_key`, `session.encryption_key` and `runtime.http_key` on your server, and use `Https`.
* Never put the `http_key` or the console password in your game. The `http_key` can call every function on your server.
* If you write your own server functions, check in each one that the caller has a user id.

## What the lobby browser shows

PurrLobby works with an unchanged Nakama server, and that server only tells the browser the id and the player count of a match. So with Nakama:

* Lobbies are listed by their id, without a name.
* Every lobby is public, and filters do nothing.
* The code to join a lobby is its id.
* There is no quick join from code. The **Matchmake** button works, with Nakama's own matchmaker.

To show more, write a [server function](https://heroiclabs.com/docs/nakama/server-framework/) that returns the lobbies with their names, and override `QueryLobbies` in a class that inherits from `NakamaLobbyProvider`.

## Settings

| Asset | Setting | What it does |
| --- | --- | --- |
| `NakamaSessionProvider` | Config | The `NakamaConfig` with the address of the server. |
| | Session PlayerPref Key | Where a sign-in is remembered. Empty asks every time. |
| `NakamaLobbyProvider` | Session Provider | The session provider above. |
| | Max Players | Players per lobby. Default 4. |
| | Snapshot Timeout Ms | How long a player waits for the lobby's state when joining. Default 4000. |
| | Query Limit | How many lobbies the browser lists. Default 100. |
| `NakamaMatchmakingProvider` | Min Count, Max Count | Players per match. Default 2 and 4. |
| `NakamaGameAllocator` | Game Scene | Your game scene. |
| | Wait For Game Start Flag | The host writes `loading` to the lobby's data when it loads the scene. Off by default. |

## Ports of a local server

| Port | What it's for |
| --- | --- |
| 7350 | The game connects here. |
| 7351 | The console in your browser. |
| 7349 | gRPC. |

## Good to know

* **Servers without Docker.** Heroic Labs has guides for [Windows, macOS and Linux](https://heroiclabs.com/docs/nakama/getting-started/install/), and for [Heroic Cloud](https://heroiclabs.com/docs/heroic-cloud/concepts/titles/nakama-deployments/).
* **WebGL** works. PurrLobby already uses the adapters Heroic Labs' guide asks for.

## Next

* [Nakama](../nakama.md): install it and start a server.
* [Nakama's configuration](https://heroiclabs.com/docs/nakama/getting-started/configuration/): every setting of the server.
