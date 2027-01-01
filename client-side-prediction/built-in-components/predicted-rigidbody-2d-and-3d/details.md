---
description: Every setting and event of the predicted rigidbodies, how policies change them, and one-way platforms in 2D.
---

# More about predicted rigidbodies

What [Predicted Rigidbody](../predicted-rigidbody-2d-and-3d.md) leaves out, to look things up in.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| Float Accuracy (3D) | Medium | How exactly the body is sent. `Purrfect` is exact, `Medium` and `Low` send less data. |
| Event Mask | Collision and trigger, `Enter` and `Exit` | Which events you get. |
| Ignore Trigger On Trigger (3D) | Off | No events when two triggers touch. |
| Soft Velocity Correction Rate | 8 | How fast the velocity moves toward the server's with a soft correction policy. Position and rotation have their own rate on the [Predicted Transform](../predicted-transform.md). |

{% version range=">=1.4.0" %}

## Events

| Event | You get |
| --- | --- |
| `onPredictedCollisionEnter`, `…Exit`, `…Stay` in 3D | `PredictedCollision`: `other`, `otherId`, and `collision` with `contacts`, `impulse` and `relativeVelocity` |
| `onPredictedCollisionEnter`, `…Exit`, `…Stay` in 2D | `PredictedCollision2D`: `other`, `otherId`, `contacts` |
| `onPredictedTriggerEnter`, `…Exit`, `…Stay` | `PredictedTrigger`: `other`, `otherId` |

Read `contacts` inside the event only. PurrDiction reuses the list afterwards.

Keep track of what you touch by `otherId`, so you can clean up even when the other object was deleted:

```csharp
private void OnExit(PredictedTrigger trigger)
{
    // trigger.other is null if the other object was deleted
    currentState.overlapping.Remove(trigger.otherId);
}
```

`onCollisionEnter`, `onTriggerEnter` and the others without `Predicted` in their name are obsolete. They pass only the GameObject, and skip the `Exit` of a deleted object.

## Turn on Stay events for a while

Unity raises a `Stay` event for every touching pair on every tick. Turn them on only while you need them:

```csharp
body.eventMask = PredictedRigidbody.DEFAULT_EVENT_MASK
    | PhysicsEventMask.TriggerStay;
```

An event you turn off costs nothing, because Unity then doesn't report it.

{% endversion %}

## What each policy does with a body

| [Policy](../../prediction-policies.md) | On a client |
| --- | --- |
| `FullPrediction` | Simulates the body, and rewinds and replays it on a correction. |
| `ServerRelay` | Makes the body kinematic and moves it to where the server says. |
| `SoftCorrection` | Simulates the body and pulls it gently toward the server's result, without a replay. |
| `PredictedIfOwned` | `FullPrediction` for the owner, `ServerRelay` for everyone else. |
| `PredictedIfOwnedWithSoftFallback` | `FullPrediction` for the owner, `SoftCorrection` for everyone else. |

On a relayed body, `AddForce` and the velocity setters of the predicted component do nothing on a client, so the same `Simulate` code works everywhere. The Unity rigidbody doesn't have that protection. That is why you always go through the predicted component.

## Torque and forces

* `AddTorque` takes the body's inertia into account for `Force` and `Impulse`, as Unity does. `Acceleration` and `VelocityChange` ignore mass and inertia.
* An axis you locked doesn't turn.
* In 2D, angular velocity is in degrees per second.
* `AddRelativeForce` and `AddRelativeTorque` follow the body's rotation and ignore its scale.

{% version range=">=1.5.0" %}

## One-way platforms (2D)

A `PlatformEffector2D` with **Use One Way** works with `PredictedRigidbody2D` without any setup. A client that is corrected halfway through the platform keeps passing through it instead of being pushed out.

{% endversion %}

## Next

* [Prediction policies](../../prediction-policies.md): choose one per object, and what to watch for when you mix them.
* [Predicted Projectile 3D](../predicted-projectile-3d.md): a lighter choice for bullets and grenades.
