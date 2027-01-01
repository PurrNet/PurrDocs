---
description: PlayerIdentity gives every script in PurrNet Lion access to your own player, one player, or all of them.
---

# PlayerIdentity

Derive your player's script from `PlayerIdentity`, and any other script can find your own player, the player of a `PlayerID`, or all players. You don't have to keep a list yourself.

## Find a player

Use your own class as its type parameter:

```csharp
using PurrNet;
using UnityEngine;

public class Player : PlayerIdentity<Player>
{
    public void Teleport(Vector3 position)
    {
        transform.position = position;
    }
}
```

Now you can reach it from everywhere:

```csharp
// Your own player
if (Player.TryGetLocal(out var me))
    me.Teleport(Vector3.zero);

// One player
if (Player.TryGetPlayer(playerId, out var other))
    other.Teleport(Vector3.up);

// All players
foreach (var player in Player.allPlayers.Values)
    player.Teleport(Vector3.zero);
```

`TryGetLocal` and `TryGetPlayer` return false when the player has no such object, for example because it hasn't spawned yet.

## Good to know

* **It uses [ownership](ownership.md).** An object belongs to the player who owns it, and one without an owner isn't found. The [Player Spawner](../../guides/setting-up-a-player.md) sets the owner for you.
* **It's a networked script like any other**, with RPCs, synced values and all [events](networkbehaviour.md#events).
* **Call the base method** when you override `OnSpawned()`, `OnOwnerChanged`, `OnDespawned(bool)`, `OnDestroy` or `OnPoolReset`. The list of players depends on them.
* **If a player owns several**, you get the one they owned first.

## Next

* [Setting up a player](../../guides/setting-up-a-player.md): the prefab and the spawner
* [Connection & Player Events](../network-manager/connection-and-player-events.md): react when a player joins or leaves
