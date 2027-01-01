---
version: ">=1.3.0"
description: What a player sees when you hide or show a predicted object, how attached objects behave, and when a change is sent.
---

# More about predicted visibility

What [Predicted visibility](../predicted-visibility.md) leaves out, to look things up in.

## The calls

They are on `PredictionManager`, and only work on the server.

| Call | What it does |
| --- | --- |
| `HideFrom(player, objectId)` | Hides the object from the player. Returns `false` if it was hidden already. |
| `ShowTo(player, objectId)` | Stops hiding it. Returns `false` if it wasn't hidden. |
| `ResetVisibility(player, objectId)` | The same as `ShowTo`. |
| `AcquireVisibility(player, objectId)` | Shows the object until you call `Dispose` on the result. If there are several, it is shown until the last one is disposed. |

## What the hidden player's machine does

| | Created with `hierarchy.Create` | In the scene |
| --- | --- | --- |
| When you hide it | Switched off, and kept for two seconds | Switched off, and kept |
| After two seconds | Destroyed or returned to the pool. `Destroyed()` runs now | Nothing |
| When you show it again | Created again, or switched on if the two seconds aren't over | Switched on |

The object keeps its ID, so store IDs and not GameObjects. The player gets its full state when it comes back.

They also get no collision or trigger events with a hidden object.

## Attached objects

If an object is attached to another with a [Predicted Parent](../built-in-components/predicted-parent.md), hiding the parent also hides what is attached to it. When the player owns the attached object, or you acquired it for them, they see both.

## When a change is sent

* With the next update to that player. If you hide and show an object in the same tick, only the last call counts.
* You can hide an object from a player while they join. They never receive it then.
* What you hid isn't part of the predicted state, so a rollback doesn't change it.
* When a player leaves, everything you hid from them or acquired for them is forgotten. If they come back, they see everything again until you hide it.

## Next

* [Network identities in predicted prefabs](../built-in-components/predicted-identity-spawner.md): they appear and disappear with the predicted object.
* [Prediction policies](../prediction-policies.md): lower a client's work for objects it can see but doesn't control.
