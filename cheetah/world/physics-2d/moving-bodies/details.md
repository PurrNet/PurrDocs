---
description: Push a 2D body at a point, change its mass, and look up what a PurrRigidbody2D has.
---

# More about moving 2D bodies

{% tabs %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
This page is about Unity's `PurrRigidbody2D`. Everything for your engine is on [Push and move bodies](../moving-bodies.md).
{% endtab %}
{% tab title="Unity" %}
A `PurrRigidbody2D` has nearly everything Unity's `Rigidbody2D` has, under the same names.

## Push at a point

`AddForceAtPosition` pushes the body and turns it. This lander has an engine on each side:

```csharp
public class Lander : SimulatedIdentity
{
    public float power = 10;
    PurrRigidbody2D rb;

    void Awake() => rb = GetComponent<PurrRigidbody2D>();

    [Simulate]
    void Fly()
    {
        if (Input.GetKey(KeyCode.A)) Fire(-0.5f);
        if (Input.GetKey(KeyCode.D)) Fire(0.5f);
    }

    void Fire(float side)
    {
        Vector2 up = rb.GetRelativeVector(Vector2.up);
        Vector2 engine = rb.GetRelativePoint(new Vector2(side, 0));
        rb.AddForceAtPosition(up * power, engine);
    }
}
```

`rb.GetPointVelocity(point)` tells you how fast a point on the body moves, and `rb.worldCenterOfMass` where its weight is centered.

## Change the mass

Turn **Use Auto Mass** off in the Inspector, then set `rb.mass`. The next push in the same tick already counts the new mass. This hauler gets heavier with every crate it touches:

```csharp
public class Hauler : SimulatedIdentity
{
    public float crateMass = 2;

    [On<Events.Touched2D>]
    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Crate"))
            GetComponent<PurrRigidbody2D>().mass += crateMass;
    }
}
```

`rb.inertia` is how hard the body is to turn. The colliders decide it until you set it. Both are kept between 0.0001 and 1,000,000.

## What you can use

| For | Members |
|---|---|
| Speed | `linearVelocity`, `linearVelocityX`, `linearVelocityY`, `angularVelocity` |
| Place | `position`, `rotation`, `SetRotation`, `MovePosition`, `MoveRotation`, `MovePositionAndRotation` |
| Pushes | `AddForce`, `AddForceX`, `AddForceY`, `AddRelativeForce`, `AddRelativeForceX`, `AddRelativeForceY`, `AddForceAtPosition`, `AddTorque` |
| Settings | `linearDamping`, `angularDamping`, `gravityScale`, `freezeRotation`, `constraints`, `bodyType`, `isKinematic`, `simulated` |
| Weight | `mass`, `inertia`. `centerOfMass` and `worldCenterOfMass` can only be read |
| Sleep | `Sleep`, `WakeUp`, `IsSleeping`, `IsAwake` |
| Points and directions | `GetPoint`, `GetRelativePoint`, `GetVector`, `GetRelativeVector`, `GetPointVelocity`, `GetRelativePointVelocity` |
| Touches and queries | See [Raycasts and queries](../queries.md) |

The older names work too: `velocity`, `drag` and `angularDrag`. `Previous()` gives you the body as it was when the tick started.

## What isn't available

| You want | Do this instead |
|---|---|
| To set `centerOfMass` or `useAutoMass` | Place the colliders for the center you want, and set Use Auto Mass in the Inspector |
| `includeLayers`, `excludeLayers`, `useFullKinematicContacts` | Set them in the Inspector |
| `sharedMaterial` on the body | Set it on the [collider](../bodies-and-colliders/details.md#materials) |
| `totalForce`, `totalTorque` | Add up what you push in a field |
| `GetAttachedColliders` | Keep the colliders in fields |
| To read `interpolation`, `collisionDetectionMode` or `sleepMode` | Set them only, to a value you write out: `rb.sleepMode = RigidbodySleepMode2D.NeverSleep;` |
| A field of type `RigidbodyType2D` | Keep a `bool`, and set `rb.bodyType` from it |

## Unity's own Rigidbody2D

Unity's `Rigidbody2D` and 2D joints aren't part of the match. [Convert them](../bodies-and-colliders.md#convert-objects-that-use-unitys-physics) with a right-click, and use the package's types in simulated code:

| In Unity | In simulated code |
|---|---|
| `Rigidbody2D` | `PurrRigidbody2D` |
| `HingeJoint2D` and the other joints | `PurrHingeJoint2D` and the others |
| `collision.rigidbody` | `collision.gameObject.GetComponent<PurrRigidbody2D>()` |
| `hit.rigidbody` | `hit.transform.GetComponent<PurrRigidbody2D>()` |
| `other.attachedRigidbody` | `other.GetComponentInParent<PurrRigidbody2D>()` |
| `collision.otherRigidbody` | `GetComponent<PurrRigidbody2D>()` |

In a [view](../../../simulated-code/views.md) you can use Unity's own `Rigidbody2D`, for example for debris that only this player sees.
{% endtab %}
{% endtabs %}

## Next

* [Collisions and triggers](../touches.md): react to what your bodies hit.
* [Differences from your engine](../differences.md): how 2D bodies turn, sleep and slow down.
