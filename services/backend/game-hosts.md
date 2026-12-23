---
icon: play
---

# Game Hosts

When a lobby's host presses start, or matchmaking forms a match, those players need one place to play. A **Game Host** decides where that is and tells every player how to join. Nobody polls: every player in the lobby is sent the address the moment there is one, including players who join later.

| Game Host | Where the game runs | Set up |
| --- | --- | --- |
| **A player hosts** (default) | On the lobby host's machine, over the PurrNet relay | nothing |
| **My own servers** | A dedicated server that your cloud function starts for each game | a cloud function, your server build |

You choose per [scope](README.md#scopes) on the dashboard: **Lobbies** page, **Where games run**.

{% hint style="info" %}
**My own servers** is early access. PurrNet turns it on for a project on request, so ask on Discord. Until then, every game runs on the relay whatever the setting says.
{% endhint %}

## Starting a lobby's game

The host starts the game, and every member gets it in `onGameChanged`:

```csharp
var started = await PurrServices.lobbies.StartGameAsync(lobbyId);   // host only

lobbyConnection.onGameChanged += game =>
{
    if (!game.isRunning) return;           // "starting", "running", "stopped" or "failed"
    if (game.join.kind == "relay")
    {
        // game.hostPlayerId hosts; everyone else joins relay room game.join.address
    }
    else
    {
        // "server": connect to game.join.address : game.join.port
    }
};
```

- Calling start again while a game is on returns that same game. It never starts a second one.
- `StopGameAsync(lobbyId)` stops it (host only). Stopping a game that already ended is still a success, with `alreadyStopped` set.
- A player who joins the lobby later gets the game in the lobby snapshot, so they can join it too.
- On the relay the game ends when its host leaves (`reason` `host_left`).

**PurrLobby does all of this for you.** Its start button calls `StartGameAsync`, and every member connects to whatever the Game Host answers, relay or server, with no code of yours.

For matchmaking, a queue's **Hosting** setting picks a player host or dedicated servers ([Matchmaking](matchmaking.md)). In a scope that uses **My own servers**, a match on a dedicated queue starts its server through the same function. Your backend doesn't need to claim it.

## My own servers

PurrNet calls a [cloud function](cloud-code/README.md) of yours to start a server for each game, and calls it again to stop it. The function calls your server provider's API. The server is your game as a [Dedicated Server build](#the-server-build), started with four variables.

```csharp
public class GameHostCall
{
    public string action;     // "start" or "stop"
    public string gameId;
    public string serverKey;  // only on start
    public string reportUrl;  // only on start
}

[PurrFunction("gameHost", callers = FunctionCallers.Servers, timeoutMs = 10000)]
public static async Task<object> GameHost(FunctionContext ctx, GameHostCall call)
{
    // MyProvider is your code: it calls your server provider's API.
    if (call.action == "stop")
    {
        await MyProvider.Stop(call.gameId);
        return new { };
    }

    // Start your game's server build with these four variables. It does the rest.
    string serverId = await MyProvider.Start(call.gameId, new Dictionary<string, string>
    {
        ["PURR_SERVER_KEY"] = call.serverKey,
        ["PURR_REPORT_URL"] = call.reportUrl,
        ["PURR_SERVER_ADDRESS"] = "<where players reach it>",
        ["PURR_SERVER_PORT"] = "<the port players reach>",
    });
    return new { serverId };
}
```

Put the function's name in **Where games run**, then press **Save and test**. That starts a real server with no lobby and stops it again, and tells you what went wrong if it fails.

**What the function gets**

| Field | |
| --- | --- |
| `action` | `"start"` or `"stop"` |
| `gameId` | the game, the same on start and stop |
| `serverKey` | a key for this one server (start only). It isn't your project's secret key, and it stops working when the game ends. |
| `reportUrl` | where the server reports itself (start only) |
| `lobbyId` | the lobby, or null for a match |
| `queueId`, `region`, `compatibility` | for a match: its queue, region and the players' build version; null for a lobby |
| `maxPlayers`, `maxMinutes` | how many play, and how long the server may run |
| `serverId` | on stop: what your start returned |

**What it returns on start:** `{ serverId, address, port }` if the server is already up. Return `{ serverId }` if it is still starting: the server then reports its own address when it is ready, and players are told then. If it hasn't reported within 3 minutes, the game fails and the server is stopped.

**Calling your provider from a function PurrNet hosts:** add the provider's API host on **Backend → Cloud code**, **Allowed hosts** tab, and give the function `callers = FunctionCallers.Servers` ([Calling other services](cloud-code/hosted.md#calling-other-services)). A function on your own endpoint needs nothing.

**Finished functions to copy:** [Edgegap](../../game-server-hosting/edgegap.md#starting-servers-from-lobbies-and-matchmaking) and [Gameye](../../game-server-hosting/gameye.md#starting-servers-from-lobbies-and-matchmaking).

### The server build

With PurrLobby you write no server code. Build your game for Unity's **Dedicated Server** platform (**File → Build Profiles**, **Linux Server** for most providers) and start it with these variables. It then runs as the server instead of showing the menu.

{% hint style="warning" %}
Don't use a normal Linux build as the server. It crashes at startup on a machine without a display, which is what most providers give you.
{% endhint %}

| Variable | |
| --- | --- |
| `PURR_SERVER_KEY`, `PURR_REPORT_URL` | `serverKey` and `reportUrl` from the start call |
| `PURR_SERVER_ADDRESS`, `PURR_SERVER_PORT` | where players reach the server. Leave them out on Edgegap and Gameye: PurrLobby reads them from the provider's own variables. |
| `PURR_LISTEN_PORT` | the port inside the container. Always set it on Edgegap and Gameye; elsewhere only if it differs from `PURR_SERVER_PORT`. |

The server loads the game scene, listens, and tells PurrNet that players can join. It lets in only the players of its lobby or match: anyone else who finds its address is refused. A player the lobby's host kicks is taken out of the game straight away. The server quits once everyone has left, and so does a server nobody stopped once its time is up. A match's server reports who won with `DedicatedGameServer.current.ReportResultAsync(winningTeam)`.

Without PurrLobby, your server does the same over HTTP with `Authorization: Bearer <serverKey>`:

- `POST <reportUrl>` with `{ "state": "running", "address": "...", "port": 7777 }` once it takes players, and `{ "state": "stopped" }` when it ends. The first address is final: a different one later is refused (`address_already_set`).
- `POST <reportUrl path>/verify` with `{ "playerId", "connectionToken" }` for each player who connects. Let them in only when the answer is `valid`.
- `POST <reportUrl path>/result` with `{ "resultId", "winningTeam" }` for a match.
- A lobby's server can open a socket at `/ws/game-servers/<gameId>` to hear kicks: `{ "type": "kicked", "playerIds": [...] }`. Answer `{ "type": "ping" }` with `{ "type": "pong" }`.

### A server for every new room

In a drop-in game, players don't ready up: they search for a room, and whoever finds none gets a new one. Turn on **Start a server as soon as a lobby is created** in **Where games run**, and creating the lobby starts its server too. Nobody presses start.

1. The player searches (`ListAsync` or `QuickJoinAsync`) and finds no free room.
2. They create a public lobby. PurrNet calls your function at once, and the lobby already has a game that is `"starting"`.
3. When the server is up, everyone in the lobby gets the address in `onGameChanged`. Players who find the room later get it when they join.

PurrLobby 2.0 does step 3 for you: its lobby screen takes players straight into the game. If the server can't be had, they stay in the lobby and can ready up as usual.

Every new lobby starts a server, private ones too, even if nobody ends up playing. Each one counts toward the limits below, including the games one player may start in an hour. A lobby is still created when a limit refuses its server.

### Limits

A server costs you money, so every limit is checked before your function is called, and a refused start never calls it.

| Limit | Default | Range | Refused with |
| --- | --- | --- | --- |
| Server hours in 24 hours, all servers together | 100 | 1 to 2,400 | `game_server_hours` |
| Servers running at once | 10 | 1 to 100 | `game_servers_full` |
| Servers started in 24 hours | 200 | 1 to 5,000 | `game_starts_per_day` |
| Games one player may start in an hour | 10 | 1 to 60 | `game_starts_per_player` |
| Minutes a server may run | 120 | 5 to 1,440 | the server is stopped |

A running server counts toward server hours with all the minutes it may still run, so the hours limit is never passed, and it gives the rest back when it ends. By default a server is stopped 2 minutes after its lobby is gone. Turn that off for games whose players leave the lobby once they are playing.

### When no server can be had

Your function can fail, or a limit can be reached. By default the lobby's start is refused, and a match ends so its players can search again. Turn on **If no server can be had, let a player host** and they play over the PurrNet relay instead:

- **Lobby:** the lobby's host hosts the game. Players see a normal relay game, not a failed one.
- **Casual match:** PurrNet picks the player closest to the relay as the host.

Two kinds of match always need a server: competitive ones, because a player's machine should not decide a ranking, and queues with a region list of your own.

If your function accepted the start but the server doesn't come up within 3 minutes, a casual match falls back too. A lobby's game ends with `start_timeout`, and the host can start it again.

A server is never left running: if a stop fails, PurrNet keeps asking your function for about a day. The dashboard lists the scope's recent servers and why each one ended, and how much of each limit is used.

PurrNet counts a server's hours from start to stop. Your provider's bill can differ: it may charge for idle machines, larger ones or traffic.
