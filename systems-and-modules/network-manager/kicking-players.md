---
description: Remove a player from the server with KickPlayer, and tell them they were kicked.
---

# Kick a player

The server can remove a player at any time. Call `KickPlayer` with their `PlayerID`:

```csharp
if (networkManager.isServer)
    networkManager.playerModule.KickPlayer(playerToKick);
```

The player is disconnected, and `onPlayerLeft` runs on the server and on every other client, as it does when somebody leaves.

A client can't kick anyone. If a player may do it, for example the owner of the lobby, send a [ServerRpc](../remote-procedure-call-rpc/README.md) and let the server decide.

## Tell the player they were kicked

On the client, `onClientDisconnected` says why the connection ended:

```csharp
networkManager.onClientDisconnected += info =>
{
    if (info.wasKicked)
        Debug.Log("You were kicked");
};
```

`wasKicked` is also true when the server refused the player's login. It needs PurrNet 1.26 or newer.

## Good to know

* **A kicked player can join again.** To keep someone out, refuse them in an [authenticator](authentication.md).
* **To leave yourself**, call `StopClient()`. See [Start from a menu](README.md#start-from-a-menu).

## Next

* [Connection & Player Events](connection-and-player-events.md): everything that runs when a player joins or leaves
* [Authentication](authentication.md): decide who may join
