---
description: Every setting of PurrNet Lion's Network Rigidbody and Network Rigidbody 2D, and how to write your own corrections.
---

# Network Rigidbody settings

The settings of [Network Rigidbody](../network-rigidbody.md) and [Network Rigidbody 2D](../network-rigidbody-2d.md) are the same. "The target" is the place where the controlling machine says the body is.

## What to sync

| Setting | Default | What it does |
| --- | --- | --- |
| Owner Auth | On | The owner controls the body. When off, or when nobody owns it, the server does. |
| Space | Local | **Local** is relative to the parent, **World** is in world space. |
| Sync Parent | On | Syncs a new parent, if the parent has a Network Identity. |
| Use Parent Frame Position Error | Off | Measures how far off the body is relative to its parent, so a moving parent doesn't count as an error. |
| Settings Override | None | An asset with your own rules, see [below](#write-your-own-corrections). |

## Follow the target

| Setting | Default | What it does |
| --- | --- | --- |
| Interpolation Delay | 0.05 | How many seconds the target is behind. Higher hides a bad connection better. |
| Auto Interpolation Delay | On | Makes the delay at least one tick long. |
| Prediction Factor | 0 | Moves the target ahead to make up for the delay. 1 makes up for all of it, more predicts further. |
| Max Extrapolation Duration | 0.25 | For how many seconds the target keeps moving when no update arrives. |
| Position Strength | 5 | How hard the body is pulled to the target. |
| Correction Range | 2 | The distance at which the pull reaches full strength. |
| Rotation Correction | Auto | **Torque** turns the body with forces. **Kinematic** follows the target's rotation exactly. **Auto** picks Kinematic if a rotation axis is frozen, as on most characters, and Torque if not. |
| Rotation Strength | 12 | How hard the body is turned to the target. Only for Torque. |
| Acceptable Rotation Error | 1 | Below this many degrees, the rotation is left alone. Negative never corrects it. |

## Jump to the target

| Setting | Default | What it does |
| --- | --- | --- |
| Hard Snap Distance | 3 | Further away than this, the body jumps to the target. |
| Reset Linear Velocity On Snap | Off | The body also stops when it jumps. |
| Hard Snap Angle | 120 | Turned further away than this many degrees, the rotation jumps. 175 at most, and negative never jumps. |
| Reset Angular Velocity On Snap | Off | The body also stops turning when its rotation jumps. |

## Come to rest

| Setting | Default | What it does |
| --- | --- | --- |
| Stall Recovery Delay | 0.25 | After this many seconds at rest, a body that is slightly off is eased into place. Negative never does. |
| Settled Snap Position Error | 0.01 | How far off, in meters, a resting body may be. |
| Hard Snap On Stall | Off | Jumps into place instead of easing. |

## Send less

| Setting | Default | What it does |
| --- | --- | --- |
| Position Change Threshold | 0.001 | The body has to move this far before an update is sent. |
| Rotation Change Threshold | 0.001 | The body has to turn this far before an update is sent. |
| Velocity Stop Threshold | 0.001 | Slower than this, the body counts as stopped and sends nothing. |

## Know when it jumps

`onTeleportCorrection` runs after a body jumped to the target because it was too far away. Use it to hide the jump, with an effect for example:

```csharp
private void OnEnable() => _rb.onTeleportCorrection += OnJumped;
private void OnDisable() => _rb.onTeleportCorrection -= OnJumped;

private void OnJumped(RigidbodyCorrectionContext context)
{
    Debug.Log($"{context.previousPosition} -> {context.targetPosition}");
}
```

In 2D, the context is a `Rigidbody2DCorrectionContext`.

## Write your own corrections

If the settings aren't enough, decide yourself when a body jumps and how it is pulled. Make an asset class, and override only what you need:

```csharp
using PurrNet;
using UnityEngine;

[CreateAssetMenu(menuName = "Game/Car Physics")]
public class CarSettings : NetworkRigidbodySettings<CarSettings.Instance>
{
    protected override Instance CreateTyped(NetworkRigidbody body)
        => new Instance();

    public class Instance : NetworkRigidbodySettingsInstance
    {
        // Never jump while the car is fast
        public override bool ShouldTeleport(in RigidbodyCorrectionContext ctx)
        {
            return ctx.targetLinearVelocity.magnitude < 2f
                && ctx.positionError >= ctx.hardSnapDistance;
        }
    }
}
```

Create the asset from **Assets > Create**, and drag it into **Settings Override**. The values from the Inspector arrive in `ctx`.

| Override | What it decides |
| --- | --- |
| `ShouldTeleport`, `ShouldSnapRotation` | Whether the position or the rotation jumps |
| `ShouldCorrectRotation` | Whether the rotation is corrected |
| `ApplyHardCorrection` | How the body jumps |
| `ApplyPositionCorrection`, `ApplyRotationCorrection` | How it is pulled and turned |
| `OnReset`, `OnDespawned` | Where you clear values of your own |

In 2D, the classes are `NetworkRigidbody2DSettings<T>` and `NetworkRigidbody2DSettingsInstance`.
