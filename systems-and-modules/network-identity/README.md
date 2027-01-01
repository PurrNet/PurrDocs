---
icon: fingerprint
description: A Network Identity makes a GameObject networked in PurrNet Lion, so every player has the same object with the same ID and owner.
---

# Network Identity

A Network Identity makes an object networked. It gives the object an ID, so the server and all players know which object a message is about, and it remembers which player owns it.

{% embed url="https://youtu.be/rOWmKKToqEw" %}

## Make an object networked

You rarely add a Network Identity yourself, because every networked component already is one:

* **Your own script**: derive from [NetworkBehaviour](networkbehaviour.md) instead of `MonoBehaviour`.
* **A ready-made component**, such as [Network Transform](../../plug-n-play-components/network-transform.md) to sync where the object is.
* **Neither**: add a plain **Network Identity** component. The object can then be spawned and destroyed for everyone.

Then put the object in your scene, or make it a prefab and [spawn it](spawning-and-despawning/README.md).

## Each component is its own identity

An object with a Network Transform and one of your scripts has two Network Identities, each with its own ID and its own [owner](ownership.md). When you change the owner of one, Lion changes the others on the object and its children too, so you usually don't notice. You can turn that off in the [Network Rules](../network-manager/network-rules/all-rules.md#spawn).

[Visibility](../network-manager/network-visibility/README.md) works the same way.

## What happens when an object spawns

<figure><img src="../../.gitbook/assets/PurrNet execution order(2).jpg" alt="The order in which Lion sets up a spawned object and calls its events"><figcaption></figcaption></figure>

1. The object is created, gets its parent and is enabled.
2. `OnEarlySpawn` runs. The owner and the synced values aren't there yet.
3. The synced values and other [network modules](../network-modules/README.md) are set up.
4. `OnObserverAdded` runs on the server, for each player who sees the object.
5. `OnSpawned` runs. Everything is ready, so start your own code here.

## Next

* [NetworkBehaviour](networkbehaviour.md): write a networked script
* [Ownership](ownership.md): decide which player controls an object
* [Spawning & Despawning](spawning-and-despawning/README.md): create and destroy objects for everyone
