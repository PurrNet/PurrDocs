---
description: How PurrNet Lion identifies players with a PlayerID, and how a player keeps the same one after reconnecting.
---

# PlayerID (Client connection)

Every player who joins gets a `PlayerID`, a small value you can compare, store and send. Use it to say which player you mean: who owns an object, who called an RPC, or who should receive one.

```csharp
[ServerRpc(requireOwnership: false)]
private void Greet(RPCInfo info = default)
{
    // Who called this RPC
    PlayerID player = info.sender;
    SayHello(player);
}

[TargetRpc]
private void SayHello(PlayerID target)
{
    // Only that player gets here. localPlayer is your own PlayerID
    Debug.Log($"The server says hello, {localPlayer}");
}
```

## Keep the same PlayerID

By default, a player who loses the connection and comes back gets the same `PlayerID`, until they close the game. The Network Manager's [**Cookie Scope**](../systems-and-modules/network-manager/README.md#cookie-scope) changes this. **Store Persistently** also remembers them after a restart.

## Good to know

* **The server has a `PlayerID` too:** its ID is `0`, and `isServer` is true on it. On a [host](host.md), the host's own player is a different one.
* **A PlayerID isn't an account.** To save progress for a player, use [an account](../services/backend/README.md) or their Steam ID.

## Next

* [Connection & Player Events](../systems-and-modules/network-manager/connection-and-player-events.md): know when a player joins or leaves.
* [Ownership](../systems-and-modules/network-identity/ownership.md): give an object to a player.
