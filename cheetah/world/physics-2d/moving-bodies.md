---
description: Push 2D bodies with forces and impulses, push at a point, change their mass, send them to a place, and reach other objects' bodies.
---

# Pushing and moving bodies

Simulated code moves a 2D body by pushing it (an impulse, a force or a torque) or by setting its speed, the same way
on every machine. As in [3D](../physics/moving-bodies.md), always go through the body's own members, never the object's
transform, which the physics overwrites after each step.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
In a `[Simulate]` method, `GetComponent<PurrRigidbody2D>()` is the object's own body. A class whose code reaches its
`PurrRigidbody2D` needs one on its object: the build stops with an error naming any object that has none, and adding
the script in the Inspector adds a `PurrRigidbody2D` for you.

Angles are Unity's: `rotation` in degrees, `angularVelocity` in degrees per second, and `AddTorque` as Unity takes it.

A plain script (a HUD) reads the body's live `position`, `rotation`, `linearVelocity`, `angularVelocity` and other
properties directly from the `PurrRigidbody2D`. Anything it sets or pushes is left undone and reported once ([Physics
outside simulated code](plain-code.md)).
{% endtab %}
{% tab title="Godot / Godot C#" %}
A rigid body's own code reads and sets `linear_velocity`, `angular_velocity`, `rotation` and its place, and pushes it
with `apply_central_impulse`, `apply_impulse(j, at)`, `apply_central_force`, `apply_force(f, at)`, `apply_torque` and
`apply_torque_impulse`. A force lasts the tick's step, as Godot's does. In C# these are `LinearVelocity`,
`ApplyCentralImpulse` and the others. It sets its layers as in 3D ([Layers](layers.md)). Another node's rigid body is
pushed the same way.

Drive an animatable body by its position and rotation. Its motion during the physics step can push rigid bodies and
carry them by friction, though a crate can slip as the platform accelerates or reverses. Let friction move the crate,
rather than adding the platform's displacement to it each tick. The platform has no rigid body velocity or impulse
members.
{% endtab %}
{% tab title="Three.js" %}
Set the body's `impulse` (or `turn`, an angular impulse) for a push in this tick's step, as the jumper on the
[2D physics overview](README.md#a-jumper) does, or set its `velocity` and `spin` directly. A state class's method takes the body
as a parameter, as in [3D](../physics/moving-bodies.md).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
To drive a platform that has no script, declare `[Export] public AnimatableBody2D Deck;` on the simulated controller
and assign the platform in the Inspector. In a simulated method, use `Deck.GlobalPosition += new Vector2(dx, 0f);`,
where `dx` is the horizontal distance in pixels for this tick. To check the grip, compare how far the crate slips
relative to the deck with its usual friction and with zero friction.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## What a `PurrRigidbody2D` takes in simulated code

**Taken:**

- `linearVelocity` (`velocity`), `linearVelocityX` and `linearVelocityY` (`velocityX`, `velocityY`),
  `angularVelocity`, `position`, `rotation`, `linearDamping` (`drag`), `angularDamping` (`angularDrag`),
  `gravityScale`, `freezeRotation`, `bodyType` and `isKinematic`.
- `constraints`, read and set, with `|=`, `&=` and `^=` too. For example,
  `rb.constraints = RigidbodyConstraints2D.FreezePositionX;` stops it along that axis at once.
- `simulated`, read and set. Taken out of the physics, a body keeps its speeds and carries on with them when it's
  back, from where it is.
- `collisionDetectionMode` and `sleepMode`, set to a value written out (`rb.sleepMode = RigidbodySleepMode2D.NeverSleep;`).
- `AddForce`, `AddForceX`, `AddForceY`, `AddRelativeForce`, `AddRelativeForceX`, `AddRelativeForceY` and `AddTorque`
  in both `ForceMode2D`s.
- `SetRotation`, `Sleep`, `WakeUp`, `IsSleeping`, `IsAwake`, `GetPoint`, `GetRelativePoint`, `GetVector` and
  `GetRelativeVector`.
- `MovePosition`, `MoveRotation` and `MovePositionAndRotation` of the object's own body
  ([A body sent to a place](#a-body-sent-to-a-place)).
- `AddForceAtPosition` in both `ForceMode2D`s, `GetPointVelocity`, `GetRelativePointVelocity`, and `centerOfMass` and
  `worldCenterOfMass` read ([Pushes at a point](#pushes-at-a-point)).
- `mass` and `inertia`, read and set ([A body's mass](#a-bodys-mass)).

**Refused (PCS0533), each with what to write instead:**

| You write | Instead |
|---|---|
| `useAutoMass`, and `centerOfMass` set | Set them in the Inspector. The center of mass is where the colliders put it, which reading `centerOfMass` gives. With Use Auto Mass off, set `mass` from code |
| `GetAttachedColliders`, and `Overlap` from a place and an angle | Not yet. (`IsTouching`, `IsTouchingLayers` and `GetContacts` are carried, and so are `OverlapPoint`, `ClosestPoint`, `Distance`, `Cast`, and `Overlap` where the body is: see [Queries and raycasts](queries.md)) |
| `Cast` from a place and an angle | `rb.Cast(direction, hits, distance)`, or with a filter ([Contact filters](queries.md#contact-filters)), from where it is |
| `includeLayers`, `excludeLayers`, `useFullKinematicContacts` | Set them in the Inspector |
| `sharedMaterial` | Give the collider its own: `GetComponent<Collider2D>().sharedMaterial = ice;` ([A collider's material and offset](bodies-and-colliders.md#a-colliders-material-and-offset)) |
| Reading `interpolation`, or setting it inside an expression or from a call | Nothing: the runner already shows every simulated object smoothly between ticks. A set of its own (`rb.interpolation = RigidbodyInterpolation2D.Interpolate;`) is accepted and does nothing |
| `totalForce`, `totalTorque` | Keep what you add in a field |
| Reading `collisionDetectionMode` or `sleepMode`, or setting one from a variable | Set it to a value written out |
| A `ForceMode2D` kept in a variable | Say it where the push is (`ForceMode2D.Impulse`) |
| A field of type `RigidbodyType2D` (PCS0300) | Keep a `bool` and set `rb.bodyType` from it |

### Keeping the body in a field

A field your class keeps its own object's body in, written the way Unity's tutorials write it, is that body:

```csharp
public class Runner : SimulatedIdentity
{
    public float speed = 4;
    PurrRigidbody2D rb;

    void Awake()
    {
        rb = GetComponent<PurrRigidbody2D>();
    }

    [Simulate]
    void FixedUpdate()
    {
        rb.linearVelocity = new Vector2(speed, rb.linearVelocity.y);
    }
}
```

### Passing a body's values to presentation

To pass a body's value to Unity's presentation objects (such as an `Animator`), wrap it in `View(() => ...)` or read it
in a `[View]` method. `View(() => animator.SetFloat("Speed", Mathf.Abs(rb.linearVelocity.x)));` hands the Animator the
speed at that line. A bare Unity presentation call in a simulated method is refused (PCS0548).

The body itself can't be captured by a `View(...)` (PCS0544). Read what you need of it (`rb.linearVelocity`), or take
`PurrRigidbody2D rb` as a parameter of a `[View]` method.

### Another object's body

Any other `PurrRigidbody2D` is another object's, and your code reads and changes it as it does its own. It can be a
field the Inspector fills (`public PurrRigidbody2D target;`, which the build checks names an object that has one), or
one your code asks for:

| The body of | Is |
|---|---|
| Another object | `other.GetComponent<PurrRigidbody2D>()` |
| What touched, in `OnCollisionEnter2D(Collision2D collision)` | `collision.gameObject.GetComponent<PurrRigidbody2D>()` |
| What a ray met | `hit.transform.GetComponent<PurrRigidbody2D>()` |
| The body a collider is on, on its own object or one above it (a trigger's `other`, an overlap's result, `hit.collider`, a contact's `collider`) | `other.GetComponentInParent<PurrRigidbody2D>()` |

Each is `null` for scenery, a collider with no `PurrRigidbody2D` on or above it. A change to another object's body is a
line of its own (`target.AddForce(push, ForceMode2D.Impulse);`), and a method that makes one runs before the physics
step, as one that changes its own does.

| You write | Instead |
|---|---|
| A field the Inspector shows (public, or `[SerializeField]`) that your code also gives its own object's body, but only under an `if`, or outside `Awake`, `Start` and the `[On<Events.EarlySpawned>]` / `[On<Events.Spawned>]` methods (PCS0533) | Keep it out of the Inspector (`[NonSerialized]`, or private), or give it the object's own body in one of those methods, on a line of its own |
| `rb = GetComponent<PurrRigidbody2D>()` inside a larger expression, for a field that keeps the object's own (PCS0533) | A line of its own |
| A change to another object's body inside a larger expression (PCS0528) | A line of its own, with the value in a local first |
| `other.TryGetComponent(out PurrRigidbody2D body)` (PCS0504) | `var body = other.GetComponent<PurrRigidbody2D>(); if (body != null) ...` |
| `new PurrRigidbody2D()` (PCS0533) | Give the object one in the Inspector |
| `GetComponentInParent<PurrRigidbody2D>()` asked of something other than a collider (PCS0533) | An object's own body is `GetComponent<PurrRigidbody2D>()` |

`PurrRigidbody2D` also has `Previous()`, to read a body as the tick started, as described for
[3D](../physics/moving-bodies.md#reading-a-body-as-the-tick-started).

### Unity's own `Rigidbody2D` and joints in simulated code

Unity's `Rigidbody2D` and 2D joints belong to Unity's own physics, which the match doesn't have, and only the
right-click conversion ([Bodies and colliders](bodies-and-colliders.md#converting-objects-made-with-unitys-own-physics))
turns one into the package's. Simulated code that names one, or reaches one through a Unity member, is refused with the
line to write instead:

| You wrote | Write instead |
|---|---|
| `GetComponent<Rigidbody2D>()`, and `GetComponentInParent`, `GetComponentInChildren`, `TryGetComponent`, `AddComponent`, `FindObjectsOfType` of it (PCS0510) | `GetComponent<PurrRigidbody2D>()` |
| A field, a local or a parameter of type `Rigidbody2D`, `new Rigidbody2D()` (PCS0533) | `PurrRigidbody2D` |
| `collision.rigidbody` (PCS0533) | `collision.gameObject.GetComponent<PurrRigidbody2D>()` |
| `hit.rigidbody` (PCS0533) | `hit.transform.GetComponent<PurrRigidbody2D>()` |
| `other.attachedRigidbody`, of any collider (PCS0533) | `other.GetComponentInParent<PurrRigidbody2D>()` |
| A contact's `rigidbody`, `collision.GetContact(0).rigidbody` (PCS0533) | `collision.GetContact(0).collider.GetComponentInParent<PurrRigidbody2D>()` |
| `collision.otherRigidbody`, a contact's `otherRigidbody` (PCS0533) | `GetComponent<PurrRigidbody2D>()`: it is this object's own |
| `Physics2D.GetContacts(rb, ...)`, `Physics2D.ClosestPoint(p, rb)` with a body: Unity's statics take Unity's own `Rigidbody2D`, not a `PurrRigidbody2D` | The body's own member: `rb.GetContacts(...)`, `rb.ClosestPoint(p)` |
| `HingeJoint2D` and the other Unity 2D joints (PCS0510, PCS0533) | `PurrHingeJoint2D` and the other package 2D joints: `GetComponent<PurrHingeJoint2D>()` ([Joints](joints.md)) |

Each is reported once, where the value is declared. A `[View]` method and a `View(() => ...)` are plain C# that runs
on this machine only, where a `Rigidbody2D` is Unity's.

## A body sent to a place

`rb.MovePosition(p)`, `rb.MoveRotation(angle)` and `rb.MovePositionAndRotation(p, angle)` in a `[Simulate]` method (or
`FixedUpdate`) send the object's own `PurrRigidbody2D` where Unity's 2D physics would send it, over the tick's physics
step. This lift moves steadily right:

```csharp
public class Lift : SimulatedIdentity
{
    PurrRigidbody2D rb;
    void Awake() => rb = GetComponent<PurrRigidbody2D>();

    [Simulate]
    void FixedUpdate() => rb.MovePosition(rb.position + Vector2.right * 2.5f * Match.fixedDeltaTime);
}
```

- **The body, Kinematic or Dynamic, is given the speeds that take it there** for the step, and gets back the ones it
  had afterward, so a body that was moving carries on as it was. What rides a moving platform goes with it, and what
  is in its way is pushed.
- **A Kinematic body is exactly where it was sent** after the step. A Dynamic one is where the step took it: gravity
  pulls on it in that step too, and what is in its way stops it.
- **A body is turned about its center of mass**, as Unity turns one. A Dynamic body whose collider is off its object's
  place swings its place round its center. A Kinematic body's center is its place.
- The angle is in degrees, or a `Quaternion`'s turn about z. A `MovePosition` and a `MoveRotation` in one tick are one
  move; if you call either more than once, the last one wins.
- The method runs before the step, as `FixedUpdate` runs before Unity's 2D physics, so the body is there after this
  tick.
- The build gives each object of the class a small record of where it is sent, from the start. Sending costs no more
  than setting a value, and a body whose class never sends it carries nothing for it.
- **Another object's body** (`target.MovePosition(p)`, through a reference) is refused (PCS0533), because the build
  can't tell which objects that may be. Give that object's own class a method that sends it.

## Pushes at a point

`rb.AddForceAtPosition(force, point)` pushes the body as Unity's 2D physics does: as a push at its center would, and
turned by the push about its center of mass, according to its inertia. `rb.GetPointVelocity(point)` is how fast a point
that turns with the body is moving (`GetRelativePointVelocity` for a point in the body's own frame), and
`rb.centerOfMass` (in the body's frame) and `rb.worldCenterOfMass` are where its weight is centered.

This lander fires its left engine, which pushes it up and turns it right:

```csharp
public class Lander2D : SimulatedIdentity
{
    public bool thrusting;

    [Simulate]
    void FixedUpdate()
    {
        var rb = GetComponent<PurrRigidbody2D>();
        if (thrusting) // its left engine, half a meter left of its middle: it goes, and turns right
            rb.AddForceAtPosition(rb.GetRelativeVector(Vector2.up) * 20, rb.GetRelativePoint(new Vector2(-0.5f, 0)));
    }
}
```

- **The center of mass is the colliders'**, each weighed by its area, as Unity's 2D physics weighs them. A box with a
  circle two meters above it has its center 0.88 meters up. A Kinematic or Static body's center is its place.
- `ForceMode2D.Force` (the default) is a tick's push, and `Impulse` is all at once, as `AddForce` gives them.
- Each works on the object's own body and on another's (what a ray met, a field), as `AddForce` does. Code that reads a
  center or a point's speed reads the world as the last physics step left it, as a query does.
- A body that is never asked pays nothing for it: nothing about its center is kept.

## A body's mass

`rb.mass` and `rb.inertia` are Unity's, read and set, from the tick the object is made. This hauler gets heavier when
it picks up a crate, and pushes harder to keep the same speed:

```csharp
public class Hauler : SimulatedIdentity
{
    public bool pickedUp;
    public float crateMass = 2, thrust = 3;

    [Simulate]
    void FixedUpdate()
    {
        var rb = GetComponent<PurrRigidbody2D>();
        if (pickedUp)
        {
            rb.mass += crateMass;   // heavier: the same push moves it less, from this tick's step
            pickedUp = false;
        }
        rb.AddForce(Vector2.right * thrust * rb.mass); // the same speed whatever it weighs
    }
}
```

- **`mass`** is the Inspector's **Mass**, or with **Use Auto Mass** what its colliders weigh (their area times their
  density), and 1 where they weigh nothing. Setting it works as in Unity: a value that isn't a number, or is infinite,
  changes nothing, and the rest is kept between 0.0001 and 1,000,000 (-3 becomes 0.0001). With Use Auto Mass on,
  setting the mass changes nothing, as in Unity; turn it off in the Inspector to set the mass from code.
- **`inertia`** is what the colliders make of the body's mass until code sets it. A value you set is kept through mass
  changes and colliders that come and go, as Unity keeps it, and has the same limits. A Kinematic or Static body reads
  0, one with **Freeze Rotation** 0 unless its inertia was set, and one with no solid collider 1.
- A mass or an inertia you set applies in this tick's step: an impulse given after it is divided by the new mass.
- It belongs to the match, as a body's speed does: the same after a rollback, and for a player who joins later.
- Another object's body is read and set the same way (what touched, what a ray met, a field the Inspector fills), each
  change on a line of its own.
- **What it costs:** an object whose class reads or sets its own body's mass or inertia keeps its mass and inertia
  state, and the physics is told about it only in a tick it changes. Where any code in your game reads or sets
  another object's, every `PurrRigidbody2D`'s object keeps one. A game that never names `mass` or `inertia` keeps none
  and asks nothing.
{% endtab %}
{% endtabs %}

## Next

- [Collisions and triggers](touches.md) to react to what your bodies hit.
- [Joints](joints.md) to hold bodies together.
- [Where it differs from your engine](differences.md) for how 2D bodies turn, sleep and are damped.
