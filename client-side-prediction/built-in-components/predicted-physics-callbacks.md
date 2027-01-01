---
description: Collision, trigger and Character Controller events for predicted objects without a rigidbody.
---

# Predicted Physics Callbacks

`PredictedPhysicsCallbacks` gives an object without a predicted rigidbody its 3D collision and trigger events. Use it for trigger zones, moving platforms and Character Controllers.

## Set it up

1. Add **Predicted Physics Callbacks** to the object with the collider or the Character Controller.
2. In its **Event Mask**, keep only the events you use. All of them are on by default.
3. On the Prediction Manager, check that **Physics 3D** is on under **Built In Systems**, and **Unity Physics 3D** under **Physics Provider**.

{% version range=">=1.4.0" %}

## React to a player who walks in

```csharp
public class Spikes : StatelessPredictedIdentity
{
    [SerializeField] private PredictedPhysicsCallbacks callbacks;

    private void OnEnable()
    {
        callbacks.onPredictedTriggerEnter += OnEntered;
    }

    private void OnDisable()
    {
        callbacks.onPredictedTriggerEnter -= OnEntered;
    }

    private void OnEntered(PredictedTrigger trigger)
    {
        var other = trigger.other;
        if (other && other.TryGetComponent(out Health health))
            health.TakeDamage(25);
    }
}
```

There are six events, the same as on a [predicted rigidbody](predicted-rigidbody-2d-and-3d/details.md#events): `Enter`, `Exit` and `Stay` for collisions and for triggers.

## Push things with a Character Controller

`onControllerColliderHit` is raised when a Character Controller on the same object walks into something, like Unity's `OnControllerColliderHit`:

```csharp
private void OnEnable()
{
    callbacks.onControllerColliderHit += OnWalkedInto;
}

private void OnDisable()
{
    callbacks.onControllerColliderHit -= OnWalkedInto;
}

private void OnWalkedInto(GameObject other, PhysicsControllerHit hit)
{
    if (other && other.TryGetComponent(out PredictedRigidbody body))
        body.AddForce(hit.moveDirection * 2f, ForceMode.Impulse);
}
```

`hit` has `point`, `normal`, `moveDirection` and `moveLength`.

{% endversion %}

{% version range="<1.4.0" %}

## React to an event

Subscribe to `onCollisionEnter`, `onCollisionExit`, `onCollisionStay`, `onTriggerEnter`, `onTriggerExit` or `onTriggerStay`. They pass the other GameObject, and a `PhysicsCollision` for a collision.

{% endversion %}

## Good to know

* **Events run again when a tick is replayed.** Change predicted state in them. For sounds and particles, use a [PredictedEvent](../effects-and-sounds.md).
* **Only predicted objects cause events.** What it touches, or a parent of it, needs a predicted identity.
* **It is for 3D.** In a 2D game, use [Predicted Rigidbody 2D](predicted-rigidbody-2d-and-3d.md).

## Next

* [Predicted Rigidbody](predicted-rigidbody-2d-and-3d.md): for objects that physics moves.
* [Work with several identities](../multi-identity-interactions.md): change another object's health or speed.
