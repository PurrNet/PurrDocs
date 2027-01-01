---
description: Ownership decides which player controls an object in PurrNet Lion. Check it with isOwner, give it to a player, and react when it changes.
---

# Ownership

The owner of an object is the player who controls it, such as the player behind a character or the driver of a car. An object without an owner is controlled by the server.

{% embed url="https://www.youtube.com/watch?v=uHxNSCYDmao" %}

## Move only what you own

Every player has a copy of every character, so your script also runs on the other players' characters. Check `isOwner` before you read the input:

```csharp
using PurrNet;
using UnityEngine;

public class PlayerMovement : NetworkBehaviour
{
    [SerializeField] private float _speed = 5f;

    private void Update()
    {
        if (!isOwner)
            return;

        var input = new Vector3(Input.GetAxisRaw("Horizontal"), 0f,
            Input.GetAxisRaw("Vertical"));
        transform.position += input.normalized * (_speed * Time.deltaTime);
    }
}
```

A [Network Transform](../../plug-n-play-components/network-transform.md) on the same object shows the movement to everyone else. [Setting up a player](../../guides/setting-up-a-player.md) explains the whole prefab.

## Give a player ownership

The [Player Spawner](../../guides/setting-up-a-player.md) makes each player the owner of their character. For everything else, call `GiveOwnership` with a `PlayerID`, and `RemoveOwnership` to give control back to the server.

In this car, the first player who gets in drives it:

```csharp
using PurrNet;

public class Car : NetworkBehaviour
{
    // Any player may ask, so it doesn't require ownership
    [ServerRpc(requireOwnership: false)]
    public void Enter(RPCInfo info = default)
    {
        if (!hasOwner)
            GiveOwnership(info.sender);
    }

    [ServerRpc]
    public void Leave()
    {
        RemoveOwnership();
    }
}
```

Both methods run on the server, so this works with all [Network Rules](../network-manager/network-rules.md). With the `Unsafe` rules, a client can also call `GiveOwnership(localPlayer)` itself.

## React to a new owner

`OnOwnerChanged` runs when the object spawns with an owner, and on every change after that:

```csharp
protected override void OnOwnerChanged(PlayerID? oldOwner,
    PlayerID? newOwner, bool asServer)
{
    _engineSound.enabled = newOwner.HasValue;
}
```

To turn components or objects on only for the owner, such as a camera, use the [Network Ownership Toggle](../../plug-n-play-components/network-ownership-toggle.md) component. It needs no code.

## Who is the owner?

| Property | What it tells you |
| --- | --- |
| `isOwner` | You own this object. |
| `owner` | The owner's `PlayerID`, or null. Check `owner.HasValue` before you use `owner.Value`. |
| `hasOwner` | Someone owns it. |
| `isController` | You control it: you own it, or nobody does and you are the server. |

Use `isController` for objects that aren't always owned, such as the car above or an enemy that the server moves.

## Good to know

* **Ownership covers the whole object.** The other networked components on it and its children get the same owner. For one component only, pass `propagateToChildren: false`, or change the default in the [Network Rules](../network-manager/network-rules/all-rules.md#spawn).
* **When a player leaves, their objects are destroyed.** To keep them, turn off **Despawn If Owner Disconnects** in the Network Rules. The server then controls them until the player comes back. Objects saved in the scene always stay.
* **For a quick test**, right-click a networked component in the inspector while you play and choose **PurrNet > Take Ownership**.

## Next

* [Spawning & Despawning](spawning-and-despawning/README.md): who owns an object you spawn
* [Network Rules](../network-manager/network-rules.md): who may change the owner
* [PlayerIdentity](playeridentity.md): find a player's character from anywhere
