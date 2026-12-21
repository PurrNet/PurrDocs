---
description: Push 3D bodies with forces, impulses and torques, set their speed, send them to a place, and reach other objects' bodies from simulated code.
---

# Pushing and moving bodies

Simulated code moves a body by pushing it (an impulse, a force or a torque) or by setting its speed. Because the push
happens in simulated code, it happens the same way on every machine, and a rollback replays it.

Always go through the body's own members, never the object's transform: the physics writes the transform from the
body after each step, so a position you write there is overwritten.

{% tabs %}
{% tab title="Unity" %}
In a `[Simulate]` method, `GetComponent<PurrRigidbody>()` is the object's own body. The method can also take the body
as a parameter, which means the same thing:

```csharp
public class Hopper : SimulatedIdentity
{
    public bool wantsToJump;

    [Simulate]
    void Jump(PurrRigidbody rb)
    {
        if (wantsToJump)
            rb.AddForce(Vector3.up * 5, ForceMode.Impulse);
    }
}
```

A class whose code reaches its `PurrRigidbody` needs one on its object. The build stops with an error naming any object
that has none, and adding the script in the Inspector adds a `PurrRigidbody` for you. A plain script (a HUD, a camera)
reads the match's body through the same component but can't change it ([Physics outside simulated
code](plain-code.md)).
{% endtab %}
{% tab title="Godot / Godot C#" %}
A rigid body's own code pushes it with Godot's members, such as `apply_central_impulse` (`ApplyCentralImpulse` in C#),
and reads and sets `linear_velocity` and `angular_velocity` (`LinearVelocity`, `AngularVelocity`). The crate on the
[physics overview](README.md#a-crate-that-jumps) is an example. Another node's rigid body is pushed the same way, as
the coin on [Collisions and triggers](touches.md) does.

An animatable body has no velocity or impulse members: set its position and rotation each tick, and it pushes what is
in its way. See [moving platforms](character.md#moving-platforms-and-pushing-crates).
{% endtab %}
{% tab title="Three.js" %}
A state class's method takes the entity's other parts as parameters, such as `jump(body: Physics3D.Body)` in the
crate on the [physics overview](README.md#a-crate-that-jumps). Set the body's `impulse`, `angularImpulse`, `force` or
`torque` for a push in this tick's step, or its `velocity` and `angularVelocity` directly.

A `static` method with parts as parameters runs for every entity that has them all:

```ts
import { after, Physics3D, simulate, Simulated, Stages, type f32 } from "@purrnet/cheetah";

export class Lowest extends Simulated {
    static y: f32 = 100;

    @simulate @after(Stages.Physics) static track(body: Physics3D.Body) {
        if (body.position.y < Lowest.y) Lowest.y = body.position.y;
    }
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
To move a platform that has no script, assign the deck itself to `[Export] public AnimatableBody3D Deck;` in the
Inspector. In a simulated method, read `var p = Deck.GlobalPosition;` and write
`Deck.GlobalPosition = new Vector3(p.X + 2f * Match.DeltaTime, p.Y, p.Z);` to move it at 2 meters per second. Moving
a parent node alone leaves the baked physics body at its world position.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## What a `PurrRigidbody` takes in simulated code

**Taken:**

- `linearVelocity` (and `velocity`), `angularVelocity`, `position`, `rotation`, `linearDamping` (`drag`),
  `angularDamping` (`angularDrag`), `isKinematic`, `useGravity`, and `collisionDetectionMode` (set).
- `AddForce`, `AddTorque`, `AddRelativeForce` and `AddRelativeTorque` in every `ForceMode`; `Sleep`, `WakeUp` and
  `IsSleeping`.
- `mass`, read and set. It is kept between 1e-7 and 1e9, as Unity keeps it, and a NaN leaves it as it was.
- `automaticCenterOfMass`, `centerOfMass` (set: the body then turns about it; read: where the colliders center its
  weight, or where you set it), `worldCenterOfMass` and `ResetCenterOfMass`.
- `MovePosition`, `MoveRotation` and `Move` of the object's own body ([A body sent to a place](#a-body-sent-to-a-place)).
- `AddExplosionForce`, `AddForceAtPosition`, `GetPointVelocity`, `GetRelativePointVelocity` and `ClosestPointOnBounds`
  ([A blast](#a-blast)).
- `constraints` and `freezeRotation`, read and set, with `|=`, `&=` and `^=` too. For example,
  `rb.constraints = RigidbodyConstraints.FreezePositionY | RigidbodyConstraints.FreezeRotation;` holds the body along
  those world axes from that tick's step.

**Refused (PCS0533), each with what to write instead:**

- The inertia: shape the colliders in the Inspector.
- `constraints` and `freezeRotation` of another object's body: a method of that object's own class sets them.
- `MovePosition`, `MoveRotation` and `Move` of another object's body: a method of that object's own class sends it.
- `SweepTest`.
- `interpolation`: the runner already shows every object smoothly between ticks.
- The speed limits and solver settings.
- `new PurrRigidbody()`: give the object one in the Inspector.
- A `ForceMode` kept in a variable: say it where the push is (`ForceMode.Impulse`).

### Keeping the body in a field

A field your code only ever gives `GetComponent<PurrRigidbody>()` is your object's body, wherever it is given
(`rb = GetComponent<PurrRigidbody>();` in `Awake`, `if (rb == null) rb = ...`, `rb ??= ...`):

```csharp
public class Thruster : SimulatedIdentity
{
    public float thrust = 10;
    PurrRigidbody rb;

    void Awake() { rb = GetComponent<PurrRigidbody>(); }

    [Simulate]
    void FixedUpdate() => rb.AddForce(Vector3.forward * thrust);
}
```

A `public` or `[SerializeField]` field is different, because the Inspector could give it another object's body. Give
it your own body in `Awake` or `Start`, or in an `[On<Events.EarlySpawned>]` or `[On<Events.Spawned>]` method, as a
statement of its own (`rb = GetComponent<PurrRigidbody>();`), or keep it out of the Inspector. Otherwise the build
refuses it where your simulated code uses it (PCS0533).

### Another object's body

Another object's `PurrRigidbody` is a reference to that object, just like a field of another simulated class's type.
It can be a `public PurrRigidbody target;` that the Inspector fills, or one your code asks for and keeps in a field or
a local:

| The body of | Is |
|---|---|
| Another object | `other.GetComponent<PurrRigidbody>()` |
| What touched, in `OnCollisionEnter(Collision collision)` | `collision.gameObject.GetComponent<PurrRigidbody>()` |
| What a ray met | `hit.transform.GetComponent<PurrRigidbody>()` |
| The body a collider is on, on its own object or one above it (a trigger's `other`, an overlap's result, `hit.collider`) | `other.GetComponentInParent<PurrRigidbody>()` |

Test it against `null` (scenery has no `PurrRigidbody`), read its members (`target.mass`), and push it:

```csharp
public class Puller : SimulatedIdentity
{
    public PurrRigidbody target;

    [Simulate]
    void Pull()
    {
        if (target != null)
            target.AddForce(Vector3.left * 3, ForceMode.Impulse);
    }
}
```

A few rules for other objects' bodies:

- If you're looking for a body in a loop, start with `PurrRigidbody ahead = default;`. Assign
  `ahead = other.GetComponent<PurrRigidbody>();` when you find the object, then test `ahead != null` after the loop.
  Assigning `null` to a body reference gives PCS0103. The same applies to `PurrRigidbody2D`.
- A change to another object's body is a statement of its own (`target.useGravity = false;`), not part of a larger
  expression.
- Write `other.TryGetComponent(out PurrRigidbody body)` as
  `var body = other.GetComponent<PurrRigidbody>(); if (body != null) ...`.
- Ask `GetComponentInParent<PurrRigidbody>()` only of a collider. Asked of anything else it is refused (PCS0533): an
  object's own body is `GetComponent<PurrRigidbody>()`.

### Reading a body as the tick started

A method that reads one `PurrRigidbody` and changes one through a reference has to stay on one thread, since the two
may be the same object, and the build tells you where that costs you (PCS0902). Read the body as the tick started
instead, with `target.Previous()`, and the method keeps its threads: no method of the tick changes what is read
through it, so there is nothing to wait for. A body made this tick has no previous value
(`target.Previous() == null`), and the previous value itself can't be changed (PCS0528). `PurrRigidbody2D` has
`Previous()` too.

```csharp
public class Lifter : SimulatedIdentity
{
    public PurrRigidbody target;

    [Simulate]
    void Lift()
    {
        if (target == null || target.Previous() == null)
            return;
        float weight = target.Previous().mass;   // the body's values as the tick started: no wait for its writers
        target.AddForce(Vector3.up * weight);
    }
}
```

### Unity's own `Rigidbody` and joints in simulated code

Unity's `Rigidbody` and joints belong to Unity's own physics, which the match doesn't have, and only the right-click
conversion ([Bodies and colliders](bodies-and-colliders.md#converting-objects-made-with-unitys-own-physics)) turns one
into the package's. Simulated code that names one, or reaches one through a Unity member, is refused with the line to
write instead:

| You wrote | Write instead |
|---|---|
| `GetComponent<Rigidbody>()`, and `GetComponentInParent`, `GetComponentInChildren`, `TryGetComponent`, `AddComponent`, `FindObjectsOfType` of it (PCS0510) | `GetComponent<PurrRigidbody>()` |
| A field, a local or a parameter of type `Rigidbody`, `new Rigidbody()`, `typeof(Rigidbody)` (PCS0533) | `PurrRigidbody` |
| `HingeJoint`, `FixedJoint`, `SpringJoint`, `CharacterJoint`, `ConfigurableJoint`, used the same ways (PCS0510, PCS0533) | `PurrHingeJoint` and the others: `GetComponent<PurrHingeJoint>()` |
| `collision.rigidbody`, `collision.body` (PCS0533) | `collision.gameObject.GetComponent<PurrRigidbody>()` |
| `hit.rigidbody` (PCS0533) | `hit.transform.GetComponent<PurrRigidbody>()` |
| `other.attachedRigidbody`, of any collider (PCS0533) | `other.GetComponentInParent<PurrRigidbody>()` |
| `collision.thisRigidbody` and its velocities (PCS0533) | `GetComponent<PurrRigidbody>()`: it is this object's own |

Each is reported once, where the value is declared: a `Rigidbody rb;` field is refused at the field, and the lines
that use `rb` say nothing more.

A `[View]` method and a `View(() => ...)` are plain C# that runs on this machine only, where a `Rigidbody` is Unity's.
A `public Rigidbody shown;` field that only such code names is Unity's own, and `shown.AddForce(...)` there pushes it
as in any Unity script.

## A body sent to a place

`rb.MovePosition(p)`, `rb.MoveRotation(q)` and `rb.Move(p, q)` in a `[Simulate]` method (or `FixedUpdate`) send the
object's own `PurrRigidbody` where Unity would send it. This is how you write a moving platform:

```csharp
public class Platform : SimulatedIdentity
{
    PurrRigidbody rb;
    void Awake() => rb = GetComponent<PurrRigidbody>();

    [Simulate]
    void FixedUpdate() => rb.MovePosition(rb.position + Vector3.right * 2.5f * Match.fixedDeltaTime);
}
```

- **A kinematic body travels there over the tick's step**, as fast as that takes, so what rides it goes along and
  what is in its way is pushed. After the step it is exactly where it was sent, with no velocity, as Unity leaves one.
- **A dynamic body is put there as the step starts**, as Unity puts one, and keeps its velocity.
- A `MovePosition` and a `MoveRotation` in one tick are one move. If you call either more than once, the last one wins.
- The method runs before the step, as `FixedUpdate` runs before PhysX's, so the body is there after this tick.
- The build gives each object of the class a small record of where it is sent, from the start. Sending costs no more
  than setting a value, and a body whose class never sends it carries nothing for it.
- **Another object's body** (`target.MovePosition(p)`, through a reference) is refused (PCS0533), because the build
  can't tell which objects that may be. Give that object's own class a method that sends it.

## A blast

`rb.AddExplosionForce` pushes a body away from a blast the way Unity 6 does. Use it on what an overlap finds, or on
any body your code holds:

```csharp
public class Barrel : SimulatedIdentity
{
    public float force = 700, radius = 6, upwards = 1.5f;
    public bool lit;

    [Simulate]
    void Explode()
    {
        if (!lit) return;
        foreach (Collider hit in Physics.OverlapSphere(transform.position, radius))
        {
            PurrRigidbody body = hit.GetComponent<PurrRigidbody>();
            if (body != null)
                body.AddExplosionForce(force, transform.position, radius, upwards);
        }
        lit = false;
    }
}
```

- **The push is Unity's.** Its strength falls off with the distance from the blast to the nearest point of the box
  around the body's colliders. It is given at that point, so it turns the body about its center of mass, and the
  upward modifier treats the blast as that much lower.
- `rb.AddForceAtPosition(force, point)` pushes at a point and turns the body about its center of mass, in every
  `ForceMode`. `rb.GetPointVelocity(point)` and `rb.GetRelativePointVelocity(point)` tell you how fast a point that
  turns with the body is moving, and `rb.ClosestPointOnBounds(point)` gives the nearest point of the box around its
  colliders.
- `rb.centerOfMass` and `rb.worldCenterOfMass` read where the colliders center the body's weight (or where your code
  set it), as Unity's do.
- Each of these answers from the physics as the last step left it, as a query does. The method runs before the step,
  so whatever it pushes moves in this tick's step.
- Another object's body (one an overlap found, one that touched, one in a field) is pushed just like your own, with
  nothing set up for it in the build.

## A list of bodies

A simulated class can keep other objects' bodies in a `List<PurrRigidbody>` or a `PurrRigidbody[]`, fill it from a
search of the scene or from its messages, and push what it keeps. This magnet pulls every body tagged "Metal":

```csharp
using System.Collections.Generic;

public class Magnet : SimulatedIdentity
{
    public float strength = 50f;
    public string affectedTag = "Metal";
    readonly List<PurrRigidbody> bodies = new List<PurrRigidbody>();

    [On<Events.Spawned>]
    void OnSpawned()
    {
        foreach (PurrRigidbody rb in FindObjectsByType<PurrRigidbody>(FindObjectsSortMode.None))
            if (rb.CompareTag(affectedTag))
                bodies.Add(rb);
    }

    [Simulate]
    void FixedUpdate()
    {
        for (int i = bodies.Count - 1; i >= 0; i--)
        {
            PurrRigidbody rb = bodies[i];
            if (rb == null) { bodies.RemoveAt(i); continue; }
            Vector3 offset = transform.position - rb.transform.position;
            rb.AddForce(offset.normalized * strength / offset.sqrMagnitude);
        }
    }
}
```

- `FindObjectsByType<PurrRigidbody>(FindObjectsSortMode.None)` (and the older `FindObjectsOfType`) finds every body
  that isn't scenery, kinematic ones included, as Unity's does. Its `.Length` counts them without making a list, and
  `FindObjectOfType<PurrRigidbody>()` finds one.
- The search goes through every body each time, so search once when the object is spawned, as above, rather than
  every tick.
- A body that is destroyed is `null` in the list, as in Unity.
- A trigger can keep track of what is inside it: `inside.Add(other.GetComponentInParent<PurrRigidbody>())` in
  `OnTriggerEnter`, `inside.Remove(other.GetComponentInParent<PurrRigidbody>())` in `OnTriggerExit`, and a `foreach`
  over `inside` in `FixedUpdate`.
{% endtab %}
{% endtabs %}

## Next

- [Collisions and triggers](touches.md) to react to what your bodies hit.
- [Joints](joints.md) to hold bodies together.
- [Where it differs from your engine](differences.md) for how forces and kinematic bodies behave against your
  engine's physics.
