---
description: The components PurrDiction ships with, for movement, physics, projectiles, parenting and spawning players.
---

# Built-in components

Add these to your prefabs for the common parts of a predicted game, and write your own [predicted identities](../predicted-identities.md) for the rest.

| Component | What it does |
| --- | --- |
| [Predicted Transform](predicted-transform.md) | Predicts position and rotation, and smooths the graphics. Works with a Transform, a Character Controller or a rigidbody. |
| [Predicted Rigidbody, Predicted Rigidbody 2D](predicted-rigidbody-2d-and-3d.md) | Predicts a Unity rigidbody, and gives you its collision and trigger events. |
| [Predicted Projectile 3D](predicted-projectile-3d.md) | A light, round projectile that flies, bounces and hits, without a rigidbody. |
| [Predicted Physics Callbacks](predicted-physics-callbacks.md) | 3D collision, trigger and Character Controller events for objects without a rigidbody. |
| [Predicted Parent](predicted-parent.md) | Lets you change an object's parent while the game runs. |
| [Predicted View Attachment](predicted-view-attachment.md) | Shows an object's graphics in another object's hand. |
| Predicted Game Object | Turns an object on and off with `SetActive`, as part of the simulation. |
| Predicted Player Spawner | Creates your player prefab for each player who joins, at one of your spawn points. |
| [Predicted State Machine](../predicted-state-machine/) | Splits a character or a game mode into states. |

A prefab can also hold ordinary [network identities](predicted-identity-spawner.md), for RPCs and `SyncVar`s.

## Samples to copy from

The folder `Assets/PurrDiction/Runtime/Prebuilt/` has small working scripts: top-down movement with a Character Controller and with a rigidbody, and a rigidbody jump, shooter and knockback.

## Next

* [Prediction policies](../prediction-policies.md): choose which objects a client predicts, and which only follow the server.
* [Spawning predicted objects](../predicted-hierarchy.md): create and delete these prefabs while the game runs.
