---
description: Choose how much bandwidth Network Transform saves while an object moves in a predictable way.
---

# Adaptive sync

With adaptive sync, a [Network Transform](../network-transform.md) skips updates that other machines can work out for themselves. A car on a straight road or a ball in an arc needs far fewer of them. The object isn't shown any later.

It's on by default. When the movement can't be predicted, Lion sends an update every tick, as it would without it.

## Choose a level

Set **Adaptive Sync** on the Network Transform:

| Level | When to use it |
| --- | --- |
| Off | Sends every change, every tick. |
| Conservative | The movement has to be as exact as possible. |
| Balanced | The default, right for most objects. |
| Aggressive | Many objects, where small differences on other machines don't show. |
| VeryAggressive | Saves the most, and is the least exact. |

You can change it from code too:

```csharp
networkTransform.adaptiveSyncLevel = AdaptiveSyncLevel.Aggressive;
```

This isn't sent to other players, so run it on every machine.

## Good to know

* **What it can predict.** Straight lines, curves such as turns and arcs, steady rotation, and steady changes of scale.
* **Moving objects still send now and then.** However steady the movement is, an update is sent every 0.3 seconds, or every 0.6 with VeryAggressive. So a lost packet never matters for long.
* **Change it while you play.** In the editor, changing the level in the Inspector during Play does reach the other players, so you can compare levels.

## Next

* [Custom sync strategies](adaptive-sync/custom-strategies.md): describe a movement that Lion can't predict well by itself.
* [Bandwidth Profiler](../../systems-and-modules/bandwidth-profiler.md): see what your objects send.
