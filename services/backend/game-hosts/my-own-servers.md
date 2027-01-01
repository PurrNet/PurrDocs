---
description: Let PurrNet start a dedicated server for each lobby or match through a cloud function, with any server provider.
---

# Start a server for each game

With the **My own servers** Game Host, PurrNet calls a [cloud function](../cloud-code/README.md) of yours when a game starts. The function asks your server provider for a server, and PurrNet sends the players its address. When the game ends, PurrNet calls it again to stop the server.

There are finished functions to copy for [Edgegap](../../../game-server-hosting/edgegap.md#starting-servers-from-lobbies-and-matchmaking) and [Gameye](../../../game-server-hosting/gameye.md#starting-servers-from-lobbies-and-matchmaking).

## Write the function

Pass the four variables to your [server build](server-build.md), which does the rest. `MyProvider` stands for the calls to your provider:

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using PurrNet.Functions;

public class GameHostCall
{
    public string action;      // "start" or "stop"
    public string gameId;
    public string serverKey;   // only on start
    public string reportUrl;   // only on start
}

public static class GameHostFunctions
{
    [PurrFunction("gameHost", callers = FunctionCallers.Servers,
        timeoutMs = 10000)]
    public static async Task<object> GameHost(
        FunctionContext ctx, GameHostCall call)
    {
        if (call.action == "stop")
        {
            await MyProvider.Stop(call.gameId);
            return new { };
        }

        var variables = new Dictionary<string, string>
        {
            ["PURR_SERVER_KEY"] = call.serverKey,
            ["PURR_REPORT_URL"] = call.reportUrl,
            ["PURR_SERVER_ADDRESS"] = "<where players reach it>",
            ["PURR_SERVER_PORT"] = "<the port players reach>",
        };
        string serverId = await MyProvider.Start(call.gameId, variables);
        return new { serverId };
    }
}
```

The server tells PurrNet when it is ready, and the players get its address then. It has 3 minutes to do so.

If PurrNet hosts the function, add your provider's address under **Cloud code → Allowed hosts**. See [Call other services](../cloud-code/hosted/secrets.md#call-another-service).

## Turn it on

1. On the dashboard's **Lobbies** page, choose **My own servers** under **Game Host**.
2. Enter the name of the function, `gameHost`.
3. Press **Save and test**. This starts a real server, stops it again and tells you what went wrong if it fails.

## What the function gets and returns

| Field | |
| --- | --- |
| `action` | `"start"` or `"stop"` |
| `gameId` | The game, the same on start and stop |
| `serverKey`, `reportUrl` | On start, for the server. The key only works for this game |
| `lobbyId` | The lobby, or null for a match |
| `queueId`, `region`, `compatibility` | The match's queue, region and game version. Null for a lobby |
| `maxPlayers`, `maxMinutes` | How many players there can be, and how long the server may run |
| `serverId` | On stop, what your function returned on start |

If the server is already up when your function returns, return `{ serverId, address, port }` and the players get the address right away.

On `"stop"`, return normally even if the server is already gone. Otherwise PurrNet calls the function again.

## Start a server with every new lobby

In a drop-in game, players look for a free lobby and create one if there is none. Turn on **Start a server as soon as a lobby is created**, and nobody has to press start. Players who create or join the lobby get the address in `onGameChanged` once the server is up.

Every new lobby then starts a server, private ones too. Each counts toward your [limits](limits.md).

## Next

* [The server build](server-build.md): build your game and what each variable does.
* [Server limits & failures](limits.md): what a mistake can cost you, and what happens when no server is available.
* [Cloud code](../cloud-code/README.md): write and deploy a function.
