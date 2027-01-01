---
description: Network Rules decide what clients may do in PurrNet Lion, such as spawning objects or changing who owns them. Pick a preset or make your own.
---

# Network Rules

Network Rules decide what clients may do: spawn and destroy objects, change who owns them, or move them to another parent. In every preset, the server may do all of it.

{% embed url="https://youtu.be/oa5Y46ruuGk" %}

## Choose a preset

Click the circle next to **Network Rules** on your [Network Manager](README.md) and pick one:

| Preset | Spawn | Destroy | Change the owner | Use it for |
| --- | --- | --- | --- | --- |
| `ServerStrict` | Server | Server | Server | Games where the server decides everything |
| `ServerOwner` | Server | Server and owner | Server and owner | Games where players control what they own |
| `Unsafe` | Everyone | Everyone | Everyone | Prototypes, and co-op games with friends |

`Unsafe` trusts every player, so a modified game can do anything it likes. If players compete, use one of the other two. Changing later means moving that code to the server, so choose before you write a lot of it.

There are two more variants of `Unsafe`. With `Unsafe-Persistent`, objects stay when their owner leaves. `Unsafe-HostMigration` is for games that use [Host Migration](../host-migration/README.md).

## Make your own rules

1. Create an asset with **Create > PurrNet > Network Rules**.
2. Change what you need. [All network rules](network-rules/all-rules.md) explains every option.
3. Drag it to **Network Rules** on the Network Manager.

One prefab can have different rules than the rest. Open **Override Defaults** on its Network Identity and set **Permissions Override**.

## Check requests on the server

The rules check who may do something, not whether it makes sense in your game. That part is your server code:

```csharp
[ServerRpc]
private void Shoot()
{
    if (_ammo <= 0 || Time.time < _nextShot)
        return;

    _ammo--;
    _nextShot = Time.time + 0.2f;
    // Fire the weapon
}
```

If clients may spawn objects, you can also [check each spawn](../network-identity/spawning-and-despawning/client-spawning-validation.md).

## Include Instantiated Scene Objects

Objects saved in a scene are networked without any work. Your code can add more root objects to it while the scene is being set up. To count them as part of the scene too, turn on **Include Instantiated Scene Objects** in the spawn rules.

Create them before the Network Manager starts, with the same hierarchy and in the same order on the server and on every client. For anything you create later, use [network spawning](../network-identity/spawning-and-despawning/README.md).

## Next

* [All network rules](network-rules/all-rules.md): what every option does
* [Ownership](../network-identity/ownership.md): give a player control over an object
* [Remote Procedure Calls](../remote-procedure-call-rpc/README.md): ask the server to do something
