---
icon: play
---

# Game Hosts

When a lobby's host presses start, or matchmaking forms a match, those players need one place to play. A **Game Host** decides where that is and tells every player how to join. Nobody polls: every player in the lobby is sent the address the moment there is one, including players who join later.

| Game Host | Where the game runs | Set up |
| --- | --- | --- |
| **A player hosts** (default) | On the lobby host's machine, over the PurrNet relay | nothing |
| **My own servers** | A dedicated server that your cloud function starts for each game | a cloud function, your server build |
| **Always-on servers** | On a dedicated server you keep running, which waits for its next game | your server build, a key |

You choose per [scope](README.md#scopes) on the dashboard: **Lobbies** page, **Game Host**. Only the project's owner sees that setting.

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

For matchmaking, a queue's **Hosting** setting picks a player host or dedicated servers ([Matchmaking](matchmaking.md)). In a scope that uses **My own servers** or **Always-on servers**, a match on a dedicated queue gets its server the same way a lobby does. Your backend doesn't need to claim it.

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

Put the function's name in **Game Host** on the **Lobbies** page, then press **Save and test**. That starts a real server with no lobby and stops it again, and tells you what went wrong if it fails.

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
- Keep a WebSocket open at `/ws/game-servers/<gameId>` while the game runs, and answer `{ "type": "ping" }` with `{ "type": "pong" }`. It shows PurrNet that the server is still there. A lobby's server also hears kicks on it: `{ "type": "kicked", "playerIds": [...] }`. If it drops, connect again. Close code 4001 means the game is over.

### Servers that crash or are killed

When a server crashes, or you stop it in your provider's panel, PurrNet notices that its socket is gone. After about 2 minutes the game ends with `server_lost`, and the match or lobby is free again. PurrNet also calls your function with `"stop"`, in case the server is still running.

PurrLobby opens the socket for you. For match servers, build with PurrLobby 2.0.0-beta.5 or newer. A server that never opened the socket isn't checked this way. Its game ends when its time is up (**Minutes a server may run**).

### Drop-in games

In a drop-in game, players don't ready up: they search for a room, and whoever finds none gets a new one. Turn on **Start a server as soon as a lobby is created** in the **Game Host** settings, and creating the lobby starts its server too. Nobody presses start.

1. The player searches (`ListAsync` or `QuickJoinAsync`) and finds no free room.
2. They create a public lobby. PurrNet calls your function at once, and the lobby already has a game that is `"starting"`.
3. When the server is up, everyone in the lobby gets the address in `onGameChanged`. Players who find the room later get it when they join.

PurrLobby 2.0 does step 3 for you: its lobby screen takes players straight into the game. If no server is available, they stay in the lobby and can ready up as usual.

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

### Player host fallback

Your function can fail, or a limit can be reached. By default the lobby's start is refused, and a match ends so its players can search again. Turn on **Let a player host if no server is available** and they play over the PurrNet relay instead:

- **Lobby:** the lobby's host hosts the game. Players see a normal relay game, not a failed one.
- **Casual match:** PurrNet picks the player closest to the relay as the host.

Two kinds of match always need a server: competitive ones, because a player's machine should not decide a ranking, and queues with a region list of your own.

If your function accepted the start but the server doesn't come up within 3 minutes, a casual match falls back too. A lobby's game ends with `start_timeout`, and the host can start it again.

### Servers stuck on "stopping"

The dashboard lists your recent servers, why each one ended, and how much of each limit is used. A server stays on "stopping" when your function fails to stop it, and it counts as a running server until it stops.

PurrNet retries for about a day. The first retry comes after 15 seconds, and the wait grows to an hour. The dashboard shows the error and the time of the next retry. You can also:

- **Retry stop:** calls your function again right away. Use it after you fix the function.
- **Mark as stopped:** removes the server from your running servers. Use it only when your provider shows that the server isn't running.

Your function should return success for `"stop"` even if the server is already gone or never started.

### Server hours

PurrNet counts a server's hours from start to stop. Your provider's bill can differ: it may charge for idle machines, larger ones or traffic.

## Always-on servers

Keep your game servers running wherever you like: a rented machine, your own hardware, a PC under your desk. Each one connects to PurrNet and waits. When a game starts, PurrNet hands it to a server that is waiting, and players join at once. There is no cloud function, and nothing is started or stopped for a game.

1. On the dashboard's **Lobbies** page, under **Game Host**, choose **Always-on servers** and press **Make a key**. It is shown once.
2. Build your game as a [Dedicated Server build](#the-server-build), with [PurrLobby](../../tools/purrlobby/README.md) 2.0.0-beta.4 or newer.
3. Start it with that key and the port players reach, and open that UDP port in the machine's firewall. With Docker, for example:

```bash
docker run -d --restart always -p 7777:7777/udp \
  -e PURR_HOST_KEY=<your key> \
  -e PURR_SERVER_PORT=7777 \
  my-game-server
```

4. Within seconds, the page says that a server is waiting. Press **Save and test**: the server takes a game, and that game ends again.

A server plays one game, then quits. `--restart always` (or systemd's `Restart=always`) starts it again, so every game gets a fresh server. To play several games at once, run several servers, each with its own port.

| Variable | |
| --- | --- |
| `PURR_HOST_KEY` | the scope's key |
| `PURR_SERVER_PORT` | the port players reach |
| `PURR_LISTEN_PORT` | only when the server listens on another port than that one |
| `PURR_SERVER_ADDRESS` | only when players reach the server at another address than the one it connects from, or when it connects over IPv6 |
| `PURR_SERVER_REGION` | a matchmaking region such as `eu-central`: matches of other regions then never use this server |

{% hint style="warning" %}
Anyone with the key can offer a server to your players. Keep it out of your game build and your repository. **Make a new key** if it leaks: the old one stops working at once, and games already being played go on.
{% endhint %}

**Which server is picked.** Only one that waits, and only one with the players' build (their [lobby compatibility](lobbies.md)), so you can run two versions side by side during an update. A match prefers a server of its own region, then one without a region.

**When every server is in use,** starting a game is refused with `no_server_waiting`. Turn on **Let a player host if no server is available** and they play over the PurrNet relay instead, with the same rules as [above](#player-host-fallback). A server that takes a game and doesn't say it is ready within a minute loses it, and the lobby's host can start again.

**Limits.** These servers run anyway, so only two limits apply: the games one player may start in an hour, and how many minutes a game may last. At most 200 servers can be connected per scope.

**If a server crashes,** the game it was running ends as soon as the server is back, or [after about 2 minutes](#servers-that-crash-or-are-killed), and its lobby can start a new one.

Without PurrLobby, your server does the same over a WebSocket at `wss://purrnet.dev/ws/always-on-servers`, with `Authorization: Bearer <key>`:

- After `{ "type": "authenticated" }`, send `{ "type": "ready", "port": 7777 }` once, with `address`, `region` and `compatibility` if you need them. The answer is `{ "type": "waiting", "address", "port" }`, or `{ "type": "error", "code", "message" }`.
- `{ "type": "game", "gameId", "serverKey", "reportUrl", "maxMinutes" }` is your next game. Report `running` to `reportUrl` with that `serverKey` and the address from `waiting`, then check players and report the end [as above](#the-server-build).
- `{ "type": "game_over", "gameId" }` means somebody ended it. Send `ready` again when you can take the next game, on this socket or a new one.
- Answer `{ "type": "ping" }` with `{ "type": "pong" }`. Connect again if you hear nothing for 45 seconds.
- Close code 4001 means the key is wrong or was replaced, 4002 that another server took this address and port, and 4029 that too many servers use this key. After any other, connect again.
