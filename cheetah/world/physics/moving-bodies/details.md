---
description: Keep a list of bodies, and look up what a PurrRigidbody has and what to write instead of a Unity Rigidbody.
---

# More about moving bodies

{% tabs %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
This page is about Unity's `PurrRigidbody`. Everything for your engine is on [Push and move bodies](../moving-bodies.md).
{% endtab %}
{% tab title="Unity" %}
A `PurrRigidbody` has nearly everything Unity's `Rigidbody` has, under the same names.

## Find another object's body

| You have | Its body |
|---|---|
| An object or a component | `other.GetComponent<PurrRigidbody>()` |
| A collider: a trigger's `other`, an overlap's result, `hit.collider` | `other.GetComponentInParent<PurrRigidbody>()` |
| A `Collision` | `collision.gameObject.GetComponent<PurrRigidbody>()` |

It is `null` for scenery. `if (other.TryGetComponent(out PurrRigidbody body))` works too.

## Keep a list of bodies

This magnet pulls every body with the tag "Metal":

```csharp
public class Magnet : SimulatedIdentity
{
    public float strength = 50;
    readonly List<PurrRigidbody> bodies = new();

    [On<Events.Spawned>]
    void OnSpawned()
    {
        var all = FindObjectsByType<PurrRigidbody>(FindObjectsSortMode.None);
        foreach (var rb in all)
            if (rb.CompareTag("Metal"))
                bodies.Add(rb);
    }

    [Simulate]
    void Pull()
    {
        foreach (var rb in bodies)
        {
            if (rb == null) continue;   // destroyed
            Vector3 offset = transform.position - rb.transform.position;
            rb.AddForce(offset.normalized * strength / offset.sqrMagnitude);
        }
    }
}
```

Search once, when the object spawns. The search goes through every body, so it is slow to do every tick. On Unity 6000.5 and newer, leave out `FindObjectsSortMode.None`.

To pull only what is inside a trigger, add to the list in `OnTriggerEnter` and remove from it in `OnTriggerExit`.

## What you can use

| For | Members |
|---|---|
| Speed | `linearVelocity`, `angularVelocity`, `GetPointVelocity`, `GetRelativePointVelocity` |
| Place | `position`, `rotation`, `MovePosition`, `MoveRotation`, `Move` |
| Pushes | `AddForce`, `AddRelativeForce`, `AddTorque`, `AddRelativeTorque`, `AddForceAtPosition`, `AddExplosionForce`, in every `ForceMode` |
| Settings | `linearDamping`, `angularDamping`, `useGravity`, `isKinematic`, `constraints`, `freezeRotation`, `collisionDetectionMode` (set only) |
| Weight | `mass`, `centerOfMass`, `worldCenterOfMass`, `automaticCenterOfMass`, `ResetCenterOfMass` |
| Sleep | `Sleep`, `WakeUp`, `IsSleeping` |
| Queries | `SweepTest`, `SweepTestAll`, `ClosestPointOnBounds` |

The older names work too: `velocity`, `drag` and `angularDrag`.

* **Change another object's body on its own line:** `target.useGravity = false;`, not inside another expression.
* **Write the `ForceMode` in the call,** not in a variable.
* **`MovePosition` and `MoveRotation` in one tick are one move.** The last call of each wins.

## What isn't available

| You used | Do this instead |
|---|---|
| `inertiaTensor` | Shape the colliders in the Inspector |
| `interpolation` | Remove it. Every object already moves smoothly between ticks |
| `maxLinearVelocity`, `maxAngularVelocity` | Limit the speed in your code |
| `solverIterations` and the like | Remove it |
| `new PurrRigidbody()` | Add the component in the Inspector |

## Replace a Unity `Rigidbody` in your code

Unity's own `Rigidbody` and joints aren't part of the match, so simulated code can't use them (`PCS0510`, `PCS0533`). [Convert the components](../bodies-and-colliders.md#convert-objects-that-use-unitys-physics), then change the code:

| You wrote | Write instead |
|---|---|
| `Rigidbody`, `HingeJoint`, `WheelCollider` | `PurrRigidbody`, `PurrHingeJoint`, `PurrWheelCollider` |
| `collision.rigidbody` | `collision.gameObject.GetComponent<PurrRigidbody>()` |
| `hit.rigidbody` | `hit.transform.GetComponent<PurrRigidbody>()` |
| `other.attachedRigidbody` | `other.GetComponentInParent<PurrRigidbody>()` |

You can still use a Unity `Rigidbody` in a `[View]` method, for something that only this player sees.

## Read a body as the tick started

A method that reads one body and changes another runs on one thread, because both can be the same object. The build tells you where that is slow (`PCS0902`). To use every thread, read the other body with `Previous()`:

```csharp
public class Lifter : SimulatedIdentity
{
    public PurrRigidbody target;

    [Simulate]
    void Lift()
    {
        if (target == null || target.Previous() == null) return;
        // The mass it had when the tick started
        float mass = target.Previous().mass;
        target.AddForce(Vector3.up * mass * 9.81f);
    }
}
```

A body that spawned in this tick has no previous one, so check for `null`.
{% endtab %}
{% endtabs %}

## Next

* [Push and move bodies](../moving-bodies.md): the usual ways to move a body.
* [Raycasts and queries](../queries.md): find what a body would hit.
* [Differences from your engine](../differences.md): where the match behaves differently.
