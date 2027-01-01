---
description: >-
  What sets PurrNet Lion apart: spawning with Unity's own calls, ownership per
  component, one asset for permissions, and RPCs that can return a value.
---

# ‼️ Unique to PurrNet Lion

We built Lion because other networking libraries make you work against Unity. If you know Unity and C#, you already know most of what you need.

{% embed url="https://youtu.be/JJZY9cI2VqE" %}

It has what you'd expect, such as [SyncVars](../systems-and-modules/network-modules/sync-types/syncvar.md) and [RPCs](../systems-and-modules/remote-procedure-call-rpc/README.md). These are the things it does differently.

## Fits into Unity

* **You spawn with `Instantiate` and despawn with `Destroy`.** Lion does the networking, and its [object pooling](../systems-and-modules/network-identity/pooling.md) uses the same two calls. See [Spawning and despawning](../systems-and-modules/network-identity/spawning-and-despawning/README.md).
* **There is no "network object" component.** Every [NetworkBehaviour](../systems-and-modules/network-identity/networkbehaviour.md) has its own identity, so two components on one object can have different [owners](../systems-and-modules/network-identity/ownership.md).
* **You can nest prefabs and rearrange your hierarchy.** Scenes need no baking step.
* **You can test by dragging.** In Play Mode, drag a prefab from your [Network Prefabs](../systems-and-modules/network-manager/network-prefabs.md) into the scene and it spawns for everyone. Delete it from the hierarchy and it despawns.

## Permissions in one place

[Network Rules](../systems-and-modules/network-manager/network-rules.md) is one asset that says who may spawn, despawn and change ownership. Start with loose rules for a prototype and pick stricter ones later. Your server code still checks the game's own rules, such as whether a player has ammunition left.

## More from RPCs

* **[Awaitable RPCs](../systems-and-modules/remote-procedure-call-rpc/awaitable-rpc.md)** return a value. Call a method on the server, `await` the result and carry on.
* **[Generic RPCs](../systems-and-modules/remote-procedure-call-rpc/generic-rpc.md)** take type parameters, which helps when you write tools and reusable systems.
* **[Static RPCs](../systems-and-modules/remote-procedure-call-rpc/static-rpc.md)** need no object.

## Reusable network code

A [network module](../systems-and-modules/network-modules/README.md) is a plain C# class with its own SyncVars and RPCs. Add it as a field to any networked component, so several objects can share the same logic.

## Players keep their ID

A player who disconnects and comes back is still the same player to the server, with the same [PlayerID](../terminology/playerid-client-connection.md). You choose how long that lasts.

## Next

* [Install Lion](../getting-started/installation-setup.md): add it to a Unity project.
* [Cheetah or Lion?](../cheetah/cheetah-or-lion.md): compare PurrNet's two libraries.
