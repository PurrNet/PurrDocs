---
version: ">=1.4.0"
description: The settings and queries of lag compensation, how its tick differs from rollbackTick, and values for debugging.
---

# More about lag compensation

What [Lag compensation](../lag-compensation.md) leaves out, to look things up in.

## Queries

You call them on `predictionManager.lagCompensation`. The tick comes first, then the arguments you know from Unity.

| | 3D | 2D |
| --- | --- | --- |
| Casts | `Raycast`, `SphereCast`, `BoxCast`, `CapsuleCast` | `Raycast`, `CircleCast`, `BoxCast`, `CapsuleCast` |
| Overlaps | `SphereOverlap`, `BoxOverlap`, `CapsuleOverlap` | `CircleOverlap`, `BoxOverlap`, `CapsuleOverlap` |
| Checks | `CheckSphere`, `CheckBox`, `CheckCapsule` | `CheckCircle`, `CheckBox`, `CheckCapsule` |

A cast gives you the first hit, or fills an array with all of them.

## Settings

They are on the Prediction Manager, under **Lag Compensation**.

| Setting | Default | What it does |
| --- | --- | --- |
| Max Lag Compensation Seconds | 0.15 | The furthest a shot can look back. A client that asks for more gets this much. |
| Max Relay Lag Compensation Seconds, since 1.5.0 | 1 | The furthest a shot can look back for a target with the `ServerRelay` [policy](../prediction-policies.md). The shooter sees those further in the past, by about their ping. If it is too low, such objects stop and start on a slow connection. |
| Forward View Offsets | On | Clients also check other players' shots exactly. It costs about 10 bits per player and tick. When it is off, they estimate them, and the server's result is the same. |

## `lagCompensationTick` and `rollbackTick`

| | `lagCompensationTick` | `rollbackTick` |
| --- | --- | --- |
| Use it in | `Simulate`, with `predictionManager.lagCompensation` | An RPC in ordinary PurrNet code, with the [rollback module](../../systems-and-modules/collider-rollback.md) |
| It says | Which tick the shooter had on their screen when they pressed fire | Which tick this machine is seeing now, estimated from its ping |

## Call the rollback module yourself

If you need a method of the rollback module that isn't in the table above, turn the tick into one it understands:

```csharp
if (predictionManager.lagCompensation.TryResolve(
        lagCompensationTick, out var module, out var rollbackTick))
{
    // Call the module with rollbackTick
}
```

It returns `false` when the scene has no collider rollback, or in the first tick.

## Values for debugging

These are on the Prediction Manager.

| Value | What it is |
| --- | --- |
| `viewTick` | The tick this client is showing, with a fraction. |
| `verifiedServerTick` | The newest tick from the server that this client has. |
| `lead` | How many ticks the client is ahead of that one. |
| `maxLagCompensationTicks` | **Max Lag Compensation Seconds**, in ticks. |
| `GetLagCompensationTick(player, tick)` | What another player had on their screen in a tick. |

## Next

* [Views and interpolation](../views-and-interpolation.md): why the screen is behind the simulation.
* [Prediction policies](../prediction-policies.md): choose which objects a client predicts.
