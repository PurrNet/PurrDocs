---
description: NetworkBehaviour is the class your networked scripts inherit from in PurrNet Lion. Its events, and what it tells you about the object.
---

# NetworkBehaviour

Derive from `NetworkBehaviour` instead of `MonoBehaviour` when a script needs the network. It's still a MonoBehaviour, and it adds [RPCs](../remote-procedure-call-rpc/README.md), [synced values](../network-modules/sync-types/syncvar.md), an [owner](ownership.md) and events for when the object spawns.

## Your first networked script

Each player's health is stored in a `SyncVar`, so everyone sees the same number, and only the server changes it:

```csharp
using PurrNet;
using UnityEngine;

public class Health : NetworkBehaviour
{
    public SyncVar<int> health = new(100);

    protected override void OnSpawned()
    {
        Debug.Log($"{name} spawned with {health.value} health");
    }

    // Runs on the server, whoever calls it
    [ServerRpc(requireOwnership: false)]
    public void TakeDamage(int amount)
    {
        health.value -= amount;

        if (health.value <= 0)
            Destroy(gameObject);
    }
}
```

`Destroy` removes the object for everyone. See [Spawning & Despawning](spawning-and-despawning/README.md).

## Events

Override the ones you need:

| Event | When it runs |
| --- | --- |
| `OnSpawned()` | The object is on the network and everything is ready. |
| `OnSpawned(bool asServer)` | The same. On a [host](../../terminology/host.md) it runs twice: for the server and for the client. |
| `OnDespawned()`, `OnDespawned(bool asServer)` | The object leaves the network. |
| `OnOwnerChanged(oldOwner, newOwner, asServer)` | The object got another [owner](ownership.md#react-to-a-new-owner), or its first. |
| `OnObserverAdded(player)`, `OnObserverRemoved(player)` | On the server: a player starts or stops [seeing the object](../network-manager/network-visibility/README.md). |
| `OnEarlySpawn(bool asServer)` | Before the object has its owner and its synced values. |
| `OnPoolReset()` | The object returns to its [pool](pooling.md). |

Use `OnSpawned` where you would use `Start`. In `Awake`, the object isn't on the network yet, so `networkManager` is null.

To run code on every network tick, add `ITick` to your class and write `public void OnTick(float delta)`. For players who join and leave, add [`IPlayerEvents`](../network-manager/connection-and-player-events.md).

## What it tells you

| Property | What it is |
| --- | --- |
| `isServer`, `isClient`, `isHost` | What this machine runs as |
| `isOwner`, `owner`, `isController` | Who [controls the object](ownership.md) |
| `localPlayer` | This client's `PlayerID` |
| `isSpawned` | Whether the object is on the network now |
| `id` | The object's network ID, the same for everyone |
| `networkManager` | Its [Network Manager](../network-manager/README.md) |
| `observers` | On the server: the players who see the object |

## Next

* [Remote Procedure Calls](../remote-procedure-call-rpc/README.md): call a method on another machine
* [SyncVar](../network-modules/sync-types/syncvar.md): keep a value the same for everyone
* [Setting up a player](../../guides/setting-up-a-player.md): a character that only its player controls
