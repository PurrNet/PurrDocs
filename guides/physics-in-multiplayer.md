---
description: Choose between Network Rigidbody, SyncInput and PurrDiction for physics in a Unity multiplayer game.
---

# Physics in Multiplayer

Unity's physics gives slightly different results on each machine, so something has to keep players in agreement. Lion has three ways to do it:

| | [Network Rigidbody](../plug-n-play-components/network-rigidbody.md) | [SyncInput](../systems-and-modules/network-modules/sync-types/syncinput.md) | [PurrDiction](../client-side-prediction/README.md) |
| --- | --- | --- | --- |
| How it works | Syncs the forces of each object | Sends input, the server runs the physics | Your machine predicts, the server corrects |
| Work for you | Add a component | A little code | You write your game for prediction |
| Your input takes effect | Right away | After a trip to the server | Right away |
| Everyone agrees on the result | Roughly | Always | Yes, after small corrections |
| How smooth it looks | Smooth, depends on ping | Always smooth | Smooth, big corrections can show |
| Fair for competitive games | No | Yes | Yes |

## Which one to pick

* **Network Rigidbody** for crates, balls and props that players bump into, where the exact result doesn't matter.
* **SyncInput** for heavy characters, such as a rolling ball or someone sliding on ice. Play an animation right away, so the input delay is hard to notice.
* **PurrDiction** for fast or competitive games, where players feel every delay.

## Good to know

* **Check input on the server.** Limit how strong a player's input can be, and let the server decide the outcome.
* **Mixing them:** if predicted and ordinary networked objects touch each other, decide which of the two moves the other.
* **Physics that is the same on every machine:** [Cheetah](../cheetah/cheetah-or-lion.md) comes with its own physics, so there is nothing to choose.

## Next

* [Easy Multiplayer Physics](easy-multiplayer-physics-input-sync.md): build a rolling player with SyncInput.
* [PurrDiction](../client-side-prediction/README.md): start with prediction.
