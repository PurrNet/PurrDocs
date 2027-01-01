---
description: Predict a Unity rigidbody in 2D or 3D, move it with forces, and react to what it touches.
---

# Predicted Rigidbody (2D and 3D)

`PredictedRigidbody` and `PredictedRigidbody2D` put a Unity rigidbody in the simulation. You push it on your own machine without waiting for the server, and it is corrected when the server disagrees.

## Set it up

1. Add **PurrDiction > Unity Rigidbody > Predicted Rigidbody** to your object. For a 2D game, add **Predicted Rigidbody 2D**. It adds the rigidbody and the [Predicted Transform](predicted-transform.md) if they are missing.
2. On the Prediction Manager, check that **Physics 3D** is on under **Built In Systems**, and **Unity Physics 3D** under **Physics Provider**. A 2D game uses the 2D ones.

## Move it

Call the same methods as on a Unity rigidbody, in `Simulate` instead of `FixedUpdate`. Call them on the predicted component, not on the Unity one:

```csharp
[SerializeField] private PredictedRigidbody body;

protected override void Simulate(
    BallInput input, ref BallState state, float delta)
{
    var push = new Vector3(input.move.x, 0, input.move.y);
    body.AddForce(push * acceleration, ForceMode.Acceleration);

    if (input.jump && state.grounded)
        body.AddForce(Vector3.up * jumpImpulse, ForceMode.Impulse);
}
```

You also have `AddTorque`, `AddForceAtPosition`, `MovePosition`, `MoveRotation`, `position`, `rotation`, `velocity`, `angularVelocity`, `isKinematic` and the rest of what you know from Unity.

## React to a collision

{% version range=">=1.4.0" %}

Subscribe to the component's events:

```csharp
private void OnEnable()
{
    body.onPredictedCollisionEnter += OnHit;
}

private void OnDisable()
{
    body.onPredictedCollisionEnter -= OnHit;
}

private void OnHit(PredictedCollision hit)
{
    if (hit.collision.relativeVelocity.magnitude > 8f)
        currentState.health -= 20;
}
```

`hit.other` is the other GameObject and `hit.otherId` its ID. Triggers work the same way with `onPredictedTriggerEnter`, and both have `Exit` and `Stay` versions.

`Stay` events are off until you turn them on in the component's **Event Mask**.

{% endversion %}

{% version range="<1.4.0" %}

Subscribe to the component's events. Versions before 1.4.0 pass the other GameObject, and the contact data for a collision:

```csharp
private void OnEnable()
{
    body.onCollisionEnter += OnHit;
}

private void OnDisable()
{
    body.onCollisionEnter -= OnHit;
}

private void OnHit(GameObject other, PhysicsCollision collision)
{
    if (collision.relativeVelocity.magnitude > 8f)
        currentState.health -= 20;
}
```

{% endversion %}

## Good to know

* **Events run again when a tick is replayed.** Change predicted state in them. For sounds and particles, use a [PredictedEvent](../effects-and-sounds.md).
* **Only predicted objects cause events.** Hitting a wall raises one only if the wall, or a parent of it, has a predicted identity.
* **Check `other` for `null` on an `Exit`.** The other object may have been deleted while they touched. Its `otherId` stays valid, so store that in your state.
* **Physics isn't identical on every machine.** Unity gives slightly different results on different computers. The server's result counts, and clients are corrected.
* **Remote bodies can be cheaper.** With the `ServerRelay` policy, clients don't simulate a body, they only move it to where the server says. See [Prediction policies](../prediction-policies.md).

## Next

* [More about predicted rigidbodies](predicted-rigidbody-2d-and-3d/details.md): every setting, every event and one-way platforms.
* [Predicted Physics Callbacks](predicted-physics-callbacks.md): the same events for a Character Controller or a trigger zone.
* [Raycasts and overlaps](../scenes/physics-queries.md): ground checks and other queries in the right physics scene.
