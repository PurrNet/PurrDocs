---
icon: play
description: Start a lobby's game with one call, and choose whether a player, a server started for each game or an always-on server runs it.
---

# Game Hosts

When a lobby's host presses start, the players need one place to play. The Game Host you choose on the dashboard decides where that is, and PurrNet sends every player in the lobby the address.

[PurrLobby](../../tools/purrlobby/README.md) does everything on this page for you, whichever Game Host you choose.

## Choose who runs the game

Open the **Lobbies** page of your project on the dashboard and find **Game Host**:

| Game Host | Where the game runs | What you need |
| --- | --- | --- |
| **A player hosts** (default) | With the lobby's host, over the PurrNet relay | Nothing |
| [**My own servers**](game-hosts/my-own-servers.md) | On a server that your cloud function starts for each game | A cloud function and a server build |
| [**Always-on servers**](game-hosts/always-on-servers.md) | On a server you keep running, which waits for its next game | A server build and a key |

Each [scope](README.md#scopes) has its own choice, so you can test servers without touching the live game. Only the project's owner sees this setting.

## Start the game

The host of the [lobby](lobbies.md) calls `StartGameAsync`:

```csharp
var started = await PurrServices.lobbies.StartGameAsync(lobbyId);
if (!started.success)
    Debug.LogWarning(started.error);
```

Every player in the lobby then gets the address through their lobby connection:

```csharp
_connection.onGameChanged += game =>
{
    if (!game.isRunning) return;

    if (game.join.kind == "server")
        ConnectToServer(game.join.address, game.join.port);
    else if (game.hostPlayerId == PurrServices.playerId)
        HostRelayRoom(game.join.address);
    else
        JoinRelayRoom(game.join.address);
};
```

A player who joins the lobby later finds the running game in `snapshot.game`, so they can still join it.

## Stop the game

```csharp
await PurrServices.lobbies.StopGameAsync(lobbyId);   // host only
```

A game that runs with a player ends when that player leaves. A server ends its own game when everyone has left.

## For matchmaking

A queue's **Hosting** setting chooses between a player and dedicated servers. In a scope with **My own servers** or **Always-on servers**, matches of a dedicated queue get their server from there too. See [Matchmaking](matchmaking.md).

## Good to know

* **`game.state`** is `starting`, `running`, `stopped` or `failed`. While a server starts, show the players that it is on its way.
* **Starting twice is safe.** While a game is on, `StartGameAsync` returns that same game.
* **`game.reason` says why a game ended:** `stopped`, `host_left`, `start_failed`, `start_timeout` or `server_lost`.

## Next

* [Start a server for each game](game-hosts/my-own-servers.md): the cloud function that starts and stops your servers.
* [Always-on servers](game-hosts/always-on-servers.md): keep your own machines running, without a cloud function.
* [The server build](game-hosts/server-build.md): build your game as a dedicated server.
