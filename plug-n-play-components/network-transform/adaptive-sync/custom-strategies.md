---
description: Write a sync strategy that tells Network Transform how your object moves, so it sends fewer updates.
---

# Custom sync strategies

A strategy describes how an object moves between two updates. The one built into [adaptive sync](../adaptive-sync.md) knows lines, curves and steady rotation, which is enough for most games. Write your own when an object moves in a way that isn't one of these, such as along a rail.

## Write a strategy

Derive from `NetworkTransformSyncStrategy` and override `TryReconstruct`. You get three known states, `prev`, `from` and `to`, and fill in the state at time `t`. This one draws a curve through the three positions:

```csharp
using PurrNet;
using UnityEngine;

public sealed class CurveStrategy : NetworkTransformSyncStrategy
{
    protected override bool TryReconstruct(
        in NetworkTransformSample prev,
        in NetworkTransformSample from,
        in NetworkTransformSample to,
        float t,
        ref NetworkTransformSample result)
    {
        var velocity = (to.position - prev.position) * 0.5f;
        var acceleration = prev.position - 2f * from.position + to.position;

        result.position = from.position + velocity * t
            + acceleration * (0.5f * t * t);
        return true;
    }
}
```

* `t` is 0 at `from` and 1 at `to`. Above 1, you predict what comes after `to`.
* `result` already holds a straight line between the two, so change only what your strategy knows better.
* Return `false` to keep the straight line.

## Use it

Set the strategy in `Awake`, from a component on the same prefab. Every machine then uses the same one:

```csharp
using PurrNet;
using UnityEngine;

[RequireComponent(typeof(NetworkTransform))]
public sealed class CurveSync : MonoBehaviour
{
    private void Awake()
    {
        var networkTransform = GetComponent<NetworkTransform>();
        networkTransform.SetSyncStrategy(new CurveStrategy());
    }
}
```

`SetSyncStrategy(null)` returns to the built-in one.

## Use several

`NetworkTransformCompositeStrategy` asks its strategies in order, and the first that returns `true` is used:

```csharp
var strategy = new NetworkTransformCompositeStrategy
{
    strategies = new NetworkTransformSyncStrategy[]
    {
        new RailStrategy(),
        new NetworkTransformDefaultStrategy()
    }
};

networkTransform.SetSyncStrategy(strategy);
```

## Good to know

* **The same strategy on every machine.** It isn't sent to other players. The sender and the receivers both run it, and have to get the same result.
* **Only use what you're given.** No `Time`, random numbers, raycasts or fields that change.
* **A bad strategy sends more, not wrong positions.** Lion compares the result with where the object really was, and sends an update when they differ.
* **The levels don't change it.** Your strategy keeps its own numbers. `strategy.ApplyLevel(AdaptiveSyncLevel.Aggressive)` gives it those of a level, and `maxSendInterval` sets the longest time without an update. In a composite, only the composite's own numbers count.
* **Off turns it off.** With **Adaptive Sync** set to Off, no strategy is used.
