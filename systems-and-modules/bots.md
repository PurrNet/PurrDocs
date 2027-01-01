---
icon: robot
description: Add AI players that run on the server with CreateBot. Use them to fill empty slots in a match or to test with more players.
---

# Bots

A bot is a player that only exists on the server. It has its own [PlayerID](../terminology/playerid-client-connection.md), is in everyone's player list and can own objects, but nobody is connected for it. Use bots for AI players, to fill empty slots or to test with more players than you have.

## Create a bot

Call `CreateBot()` on the server and give the bot its character:

```csharp
using PurrNet;
using UnityEngine;

public class BotSpawner : NetworkBehaviour
{
    [SerializeField] private NetworkIdentity botPrefab;

    protected override void OnSpawned(bool asServer)
    {
        if (!asServer) return;

        PlayerID bot = networkManager.playerModule.CreateBot();

        var character = Instantiate(botPrefab);
        character.GiveOwnership(bot);
    }
}
```

`onPlayerJoined` runs on the server and for every player, as for a real player. The bot joins public scenes right away.

## Control a bot

There is no machine where a bot is the local player, so `isOwner` is never `true` for its objects. Control it on the server:

```csharp
private void Update()
{
    bool isBot = owner.HasValue && owner.Value.isBot;

    if (isServer && isBot)
        MoveToNearestPlayer();
    else if (isOwner)
        MoveWithInput();
}
```

Components on the bot's objects have to let the server decide. Turn **Owner Auth** off on its `NetworkTransform`, for example.

## Skip bots in your player code

Every `PlayerID` has `isBot`:

```csharp
networkManager.onPlayerJoined += (player, isReconnect, asServer) =>
{
    if (player.isBot) return;
    Debug.Log($"{player} joined");
};
```

## Remove a bot

```csharp
networkManager.playerModule.KickPlayer(bot);
```

`onPlayerLeft` then runs, as when a player disconnects.

## Good to know

* **RPCs and broadcasts to a bot** aren't sent, as nobody would get them.
* **A bot has no connection.** `TryGetConnection` and `IsPlayerConnected` return `false`.
* **Always use the `PlayerID` from `CreateBot()`.** One that you create yourself with `new PlayerID(...)` isn't a player, and can have the same number as a real one.
* **The host's own player isn't a bot.** It's `networkManager.localPlayer` on the host.
* **[Host migration](host-migration/README.md)** doesn't wait for bots to come back.

## Next

* [Ownership](network-identity/ownership.md): who controls an object.
* [Connection & Player Events](network-manager/connection-and-player-events.md): know when players join and leave.
