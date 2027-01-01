---
description: What Owner Auth does on sync types and components in PurrNet Lion, and when to turn it on.
---

# Owner Auth

Owner Auth is a setting on [sync types](../systems-and-modules/network-modules/sync-types/README.md) and components. It decides who may change the value or move the object:

* **On:** the player who owns the object. If nobody owns it, the server.
* **Off:** only the server, whoever owns the object.

With it on, the owner sees their change right away and sends it to everyone else. With it off, a player has to ask the server first.

## On a sync type

```csharp
// Only the server can change it (default)
private SyncVar<int> _health = new(100);

// The owner can change it
private SyncVar<int> _skin = new(0, ownerAuth: true);
```

## On a component

[Network Transform](../plug-n-play-components/network-transform.md), [Network Rigidbody](../plug-n-play-components/network-rigidbody.md) and others have an **Owner Auth** toggle in the Inspector. With it on, the owner moves the object directly.

## When to use it

* **Turn it on** for what the player should feel right away, such as their movement, where they look or their settings.
* **Leave it off** for what a player could cheat with, such as health, score or shared objects. See [Server Auth](server-auth-safe.md).

## Next

* [Ownership](../systems-and-modules/network-identity/ownership.md): give an object to a player.
* [Controller](controller.md): find out in code who is in charge.
