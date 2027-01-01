---
description: A light, round projectile that flies, bounces and hits things, without a rigidbody.
---

# Predicted Projectile 3D

`PredictedProjectile3D` is a sphere that flies with a velocity and, if you want, gravity. It checks its whole path each tick, so a fast shot doesn't skip through a wall. It is cheaper than a rigidbody, which suits bullets, rockets and grenades.

## Set it up

Add **PurrDiction > Unity Physics > Predicted Projectile 3D** to your projectile prefab. It needs a [Predicted Transform](predicted-transform.md), and no rigidbody or collider.

## Fire it

Create the projectile in your weapon's `Simulate`, and push it:

```csharp
[SerializeField] private GameObject rocketPrefab;

protected override void Simulate(
    GunInput input, ref GunState state, float delta)
{
    state.cooldown -= delta;
    if (!input.fire || state.cooldown > 0)
        return;

    state.cooldown = 0.5f;
    if (hierarchy.TryCreateAndGet(
            rocketPrefab, transform.position, transform.rotation,
            out PredictedProjectile3D rocket, owner))
        rocket.AddImpulse(transform.forward * 30f);
}
```

`AddImpulse` adds to the velocity. You can also set `velocity`, `gravity`, `radius` and `isTrigger` yourself, from a script on the projectile.

## React to a hit

{% version range=">=1.4.0" %}

Put a script on the prefab. This one removes the rocket when it hits something:

```csharp
public class Rocket : StatelessPredictedIdentity
{
    [SerializeField] private PredictedProjectile3D projectile;

    private void OnEnable()
    {
        projectile.onPredictedCollisionEnter += OnHit;
    }

    private void OnDisable()
    {
        projectile.onPredictedCollisionEnter -= OnHit;
    }

    private void OnHit(PredictedCollision hit)
    {
        predictionManager.hierarchy.Delete(this);
    }
}
```

The events are the same as on a [predicted rigidbody](predicted-rigidbody-2d-and-3d/details.md#events). With **Is Trigger** on, or when it hits a trigger, you get the trigger events instead.

{% endversion %}

{% version range="<1.4.0" %}

Subscribe to `onCollisionEnter`, `onCollisionExit`, `onCollisionStay` or the `onTrigger…` ones. They pass the other GameObject, and a `PhysicsCollision` for a collision.

{% endversion %}

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| Gravity | 0 | Added to the vertical speed. Use `-9.81` for a normal fall. |
| Physics Material | None | Its **Bounciness** makes the projectile bounce. It is read once, when the projectile is created. |
| Radius | 0.1 | The size of the sphere. |
| Is Trigger | Off | Flies through what it hits, with trigger events. |
| Layer Mask | Everything | What it can hit. |
| Event Mask | All | Which events you get. |
| Soft Velocity Correction Rate | 8 | How fast the velocity moves toward the server's with a soft correction [policy](../prediction-policies.md). |

<figure><img src="../../.gitbook/assets/image (4).png" alt="Predicted Projectile 3D inspector"><figcaption></figcaption></figure>

## Good to know

* **Only predicted objects cause events.** The projectile still bounces off a wall without a predicted identity, but you get no event for it.
* **No `Exit` for a deleted object.** If the object it was touching is deleted, there is no `Exit` event.
* **It needs Physics 3D.** Without **Physics 3D** in the Prediction Manager's **Built In Systems** it flies, but raises no events.

## Next

* [Spawning predicted objects](../predicted-hierarchy.md): more about creating and deleting.
* [Lag compensation](../lag-compensation.md): for weapons that hit instantly, without a projectile.
