---
description: Build your game as a dedicated server for Game Hosts, and which variables tell it how to run.
---

# The server build

A server from [Game Hosts](../game-hosts.md) is your own game, built for Unity's Dedicated Server platform. With [PurrLobby](../../../tools/purrlobby/README.md) you write no server code: started with the variables below, the build runs as the server instead of showing the menu.

## Build it

In **File → Build Profiles**, choose **Linux Server** (or Windows Server for a Windows machine) and build.

{% hint style="warning" %}
Don't use a normal Linux build as the server. It crashes at startup on a machine without a display, which is what most providers give you.
{% endhint %}

## Start it

| Variable | |
| --- | --- |
| `PURR_SERVER_KEY`, `PURR_REPORT_URL` | `serverKey` and `reportUrl` from the call to your function |
| `PURR_SERVER_ADDRESS`, `PURR_SERVER_PORT` | Where players reach the server. Leave them out on Edgegap and Gameye, where PurrLobby finds them itself |
| `PURR_LISTEN_PORT` | The port inside the container. Always set it on Edgegap and Gameye, and elsewhere if it isn't `PURR_SERVER_PORT` |

An always-on server uses [other variables](always-on-servers.md#variables).

## What the server does

It loads the game scene, listens and tells PurrNet that players can join. Only the players of its lobby or match get in, and a player the lobby's host kicks leaves the game too. The server quits when everyone has left or its time is up.

For a match of a competitive queue, report who won:

```csharp
await DedicatedGameServer.current.ReportResultAsync(winningTeam: 0);
```

## Next

* [Start a server for each game](my-own-servers.md): the cloud function that starts this build.
* [Always-on servers](always-on-servers.md): keep the build running on your own machines.
* [Servers without PurrLobby](server-protocol.md): do the same with your own code.
