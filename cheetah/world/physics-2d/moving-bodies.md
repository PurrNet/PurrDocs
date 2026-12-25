---
description: Push 2D bodies, set their speed, or send them to a place, from code that runs the same on every machine.
---

# Push and move bodies

Move a body by pushing it or by setting its speed. Do it in simulated code: code that is part of the match and runs the
same on every machine.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal. Make a 2D game with 3D bodies held in a plane:

* Set **Project Settings > Physics > Default Degrees of Freedom**, or a Purr Body's **Plane**.
* The collision of Paper2D sprites works with it.

Start with [Physics in Unreal](../../unreal/physics.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## Push a body or set its speed

{% tabs %}
{% tab title="Unity" %}
This runner always moves right at the same speed, and still falls:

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

`[Simulate]` runs the method once every *tick*, a fixed step of the match's time. `rb` is the object's own body.

| You want to | Write |
|---|---|
| Set the speed | `rb.linearVelocity = ...` |
| Push it all at once, for a jump or a hit | `rb.AddForce(push, ForceMode2D.Impulse)` |
| Push it steadily, every tick, for an engine or wind | `rb.AddForce(push)` |
| Turn it | `rb.AddTorque(...)`, or set `rb.angularVelocity` in degrees per second |

The object needs a `PurrRigidbody2D`. Adding the script in the Inspector adds one. If an object has none, the build stops
with an error that names it.
{% endtab %}
{% tab title="Godot" %}
In a function that runs each *tick* (a fixed step of the match's time), a rigid body uses:

| You want to | Write |
|---|---|
| Set the speed | `linear_velocity`, `angular_velocity` |
| Push it all at once, for a jump or a hit | `apply_central_impulse`, or `apply_impulse(j, at)` at a point |
| Push it steadily, every tick, for an engine or wind | `apply_central_force`, or `apply_force(f, at)` at a point |
| Turn it | `apply_torque`, `apply_torque_impulse` |
| Read or set its place | `position`, `rotation` |

The jumper in the [2D physics overview](README.md#make-it-jump) is a complete example. A force lasts for one tick's step,
as in Godot. You can push another node's rigid body the same way.
{% endtab %}
{% tab title="Godot C#" %}
In a `[Simulate]` method, which runs once every *tick* (a fixed step of the match's time), a rigid body uses:

| You want to | Write |
|---|---|
| Set the speed | `LinearVelocity`, `AngularVelocity` |
| Push it all at once, for a jump or a hit | `ApplyCentralImpulse`, or `ApplyImpulse(j, at)` at a point |
| Push it steadily, every tick, for an engine or wind | `ApplyCentralForce`, or `ApplyForce(f, at)` at a point |
| Turn it | `ApplyTorque`, `ApplyTorqueImpulse` |
| Read or set its place | `Position`, `Rotation` |

The jumper in the [2D physics overview](README.md#make-it-jump) is a complete example. A force lasts for one tick's step,
as in Godot. You can push another node's rigid body the same way.
{% endtab %}
{% tab title="Three.js" %}
A `@simulate` method runs once every *tick*, a fixed step of the match's time. It takes the body as a parameter, as in
[3D](../physics/moving-bodies.md):

| You want to | Write |
|---|---|
| Push it in this tick | Set `body.impulse` |
| Turn it in this tick | Set `body.turn`, an angular impulse |
| Set the speed | Set `body.velocity` |
| Set how fast it turns | Set `body.spin` |

The jumper in the [2D physics overview](README.md#make-it-jump) is a complete example.
{% endtab %}
{% endtabs %}

Always change the body, not the object's transform. The physics overwrites the transform after each step.

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Move a platform

Use an animatable body, and change its position and rotation each tick. As it moves, it can push rigid bodies and carry
them by friction.

- A crate can slip when the platform speeds up or turns back. Let friction move the crate. Don't also add the platform's
  movement to it.
- An animatable body has no rigid body velocity or impulse members.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
**To move a platform that has no script:**

1. On a simulated controller, declare `[Export] public AnimatableBody2D Deck;` and assign the platform in the Inspector.
2. In a simulated method, write `Deck.GlobalPosition += new Vector2(dx, 0f);`. Here `dx` is how many pixels it moves this
   tick.

To check the grip, compare how far the crate slips on the deck with its usual friction and with zero friction.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Send a body to a place

Use `rb.MovePosition(p)`, `rb.MoveRotation(angle)` or `rb.MovePositionAndRotation(p, angle)`. The body travels there over
the tick's physics step. This lift moves steadily right:

```csharp
public class Lift : SimulatedIdentity
{
    PurrRigidbody2D rb;
    void Awake() => rb = GetComponent<PurrRigidbody2D>();

    [Simulate]
    void FixedUpdate() => rb.MovePosition(rb.position + Vector2.right * 2.5f * Match.fixedDeltaTime);
}
```

- What rides the lift goes with it. What is in its way is pushed.
- A Kinematic body arrives exactly. Gravity still pulls a Dynamic body, and things in its way stop it.
- You can only send the object's own body. To send another object's, call a method of its class.

## Push another object's body

Get the other object's body and change it as you do your own. Write each change on a line of its own:
`target.AddForce(push, ForceMode2D.Impulse);`.

| The body of | How to get it |
|---|---|
| An object you choose in the Inspector | A field: `public PurrRigidbody2D target;`. The build checks that the object has one |
| Another object | `other.GetComponent<PurrRigidbody2D>()` |
| What touched, in `OnCollisionEnter2D(Collision2D collision)` | `collision.gameObject.GetComponent<PurrRigidbody2D>()` |
| What a ray met | `hit.transform.GetComponent<PurrRigidbody2D>()` |
| The body a collider is on, on its own object or one above it (a trigger's `other`, an overlap's result, `hit.collider`, a contact's `collider`) | `other.GetComponentInParent<PurrRigidbody2D>()` |

The result is `null` for scenery, a collider with no `PurrRigidbody2D` on or above it. Check for that first.

## Push at a point

`rb.AddForceAtPosition(force, point)` pushes the body and also turns it. This lander fires its left engine, which pushes
it up and turns it right:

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

- `rb.GetPointVelocity(point)` tells you how fast a point on the body is moving. `GetRelativePointVelocity` takes a point
  in the body's own frame.
- `rb.worldCenterOfMass` is where the body's weight is centered. `rb.centerOfMass` is the same in the body's own frame.

## Change a body's mass

Read and set `rb.mass`. This hauler gets heavier when it picks up a crate, and pushes harder to keep the same speed:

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

**Use Auto Mass** must be off in the Inspector. With it on, setting the mass changes nothing, as in Unity.

## Show a body's speed in an Animator or HUD

- **From simulated code,** wrap the call in `View`:
  `View(() => animator.SetFloat("Speed", Mathf.Abs(rb.linearVelocity.x)));`. A `[View]` method that takes
  `PurrRigidbody2D rb` as a parameter works too.
- **From a plain script,** such as a HUD, read `position`, `rotation`, `linearVelocity` and the rest from the
  `PurrRigidbody2D`. A plain script can't change the body ([Physics outside simulated code](plain-code.md)).

## Details

### Everything you can use on a `PurrRigidbody2D`

Angles are in degrees, as in Unity.

- **Speed:** `linearVelocity` (`velocity`), `linearVelocityX` and `linearVelocityY` (`velocityX`, `velocityY`),
  `angularVelocity`.
- **Place:** `position`, `rotation`, `SetRotation`, `MovePosition`, `MoveRotation`, `MovePositionAndRotation`.
- **Pushes, in both `ForceMode2D`s:** `AddForce`, `AddForceX`, `AddForceY`, `AddRelativeForce`, `AddRelativeForceX`,
  `AddRelativeForceY`, `AddTorque`, `AddForceAtPosition`.
- **Settings:** `linearDamping` (`drag`), `angularDamping` (`angularDrag`), `gravityScale`, `freezeRotation`, `bodyType`,
  `isKinematic`.
- **`constraints`,** with `|=`, `&=` and `^=` too. `rb.constraints = RigidbodyConstraints2D.FreezePositionX;` stops the
  body along that axis at once.
- **`simulated`.** Set it to false to take the body out of the physics. It keeps its speeds, and carries on with them when
  it is back, from where it is.
- **`collisionDetectionMode` and `sleepMode`,** set to a value written out: `rb.sleepMode =
  RigidbodySleepMode2D.NeverSleep;`.
- **Sleep:** `Sleep`, `WakeUp`, `IsSleeping`, `IsAwake`.
- **Points and directions:** `GetPoint`, `GetRelativePoint`, `GetVector`, `GetRelativeVector`, `GetPointVelocity`,
  `GetRelativePointVelocity`.
- **Weight:** `mass` and `inertia`, and `centerOfMass` and `worldCenterOfMass` to read.
- **Before this tick:** `Previous()` reads the body as the tick started, as in
  [3D](../physics/moving-bodies.md#reading-a-body-as-the-tick-started).

A method that changes a body, its own or another's, runs before the physics step.

### Sending a body to a place

- For the step, the body gets the speeds that take it there. It then gets back the ones it had, so a moving body carries
  on as before.
- The body turns about its center of mass, as in Unity. A Dynamic body whose collider is off its object's place swings
  around that center. A Kinematic body's center is its place.
- The angle is in degrees, or a `Quaternion`'s turn about z.
- A `MovePosition` and a `MoveRotation` in one tick are one move. If you call one of them twice, the last call wins.
- Sending costs no more than setting a value. The build gives each object of the class a small record for it. Other
  classes carry nothing.

### Pushes at a point

- `ForceMode2D.Force`, the default, is one tick's push. `Impulse` is all at once. `AddForce` works the same way.
- The center of mass is the colliders', each weighed by its area. A box with a circle two meters above it has its center
  0.88 meters up. A Kinematic or Static body's center is its place.
- These work on the object's own body and on another's. A center or a point's speed is read as the last physics step left
  it.
- A body that is never asked for these pays nothing for them.

### Mass and inertia

- **`mass`** is the Inspector's **Mass**. With **Use Auto Mass**, it is what the colliders weigh (area times density), or
  1 if they weigh nothing.
- **`inertia`** is how hard the body is to turn. The colliders decide it until your code sets it. A value you set is kept
  when the mass or the colliders change, as in Unity.
- **`inertia` reads 0** for a Kinematic or Static body, and for one with **Freeze Rotation** unless your code set it. It
  reads 1 for a body with no solid collider.
- **Limits:** both are kept between 0.0001 and 1,000,000, so -3 becomes 0.0001. Setting a value that is infinite or not a
  number changes nothing.
- **When it applies:** in this tick's step. An impulse given after the change is divided by the new mass.
- Both can be used from the tick the object is made. They are part of the match, so they are right after a rollback and
  for a player who joins later.
- You can also read and set another object's, each change on a line of its own.
- **Cost:** an object whose class reads or sets its own mass or inertia keeps a little state for it. If any code reads or
  sets another object's, every `PurrRigidbody2D`'s object keeps it. The physics is told only in a tick when it changes. A
  game that never uses them pays nothing.

## If you get an error

### A member isn't available

These give an error (PCS0533):

| You write | Write instead |
|---|---|
| `useAutoMass`, and `centerOfMass` set | Set them in the Inspector. The center of mass is where the colliders put it, which reading `centerOfMass` gives. With Use Auto Mass off, set `mass` from code |
| `GetAttachedColliders`, and `Overlap` from a place and an angle | Not supported yet. You can use `IsTouching`, `IsTouchingLayers`, `GetContacts`, `OverlapPoint`, `ClosestPoint`, `Distance`, `Cast`, and `Overlap` where the body is ([Raycasts and queries](queries.md)) |
| `Cast` from a place and an angle | `rb.Cast(direction, hits, distance)`, or with a filter ([Contact filters](queries.md#contact-filters)), from where it is |
| `includeLayers`, `excludeLayers`, `useFullKinematicContacts` | Set them in the Inspector |
| `sharedMaterial` | Give the collider its own: `GetComponent<Collider2D>().sharedMaterial = ice;` ([A collider's material and offset](bodies-and-colliders.md#change-a-colliders-material-or-offset)) |
| Reading `interpolation`, or setting it inside an expression or from a call | Nothing: the runner already shows every simulated object smoothly between ticks. A set of its own (`rb.interpolation = RigidbodyInterpolation2D.Interpolate;`) is accepted and does nothing |
| `totalForce`, `totalTorque` | Keep what you add in a field |
| Reading `collisionDetectionMode` or `sleepMode`, or setting one from a variable | Set it to a value written out |
| A `ForceMode2D` kept in a variable | Say it where the push is (`ForceMode2D.Impulse`) |
| A field of type `RigidbodyType2D` (PCS0300) | Keep a `bool` and set `rb.bodyType` from it |

### A field or another object's body

| You write | Write instead |
|---|---|
| A field the Inspector shows (public, or `[SerializeField]`) that your code also gives its own object's body, but only under an `if`, or outside `Awake`, `Start` and the `[On<Events.EarlySpawned>]` / `[On<Events.Spawned>]` methods (PCS0533) | Keep it out of the Inspector (`[NonSerialized]`, or private), or give it the object's own body in one of those methods, on a line of its own |
| `rb = GetComponent<PurrRigidbody2D>()` inside a larger expression, for a field that keeps the object's own (PCS0533) | A line of its own |
| A change to another object's body inside a larger expression (PCS0528) | A line of its own, with the value in a local first |
| `other.TryGetComponent(out PurrRigidbody2D body)` (PCS0504) | `var body = other.GetComponent<PurrRigidbody2D>(); if (body != null) ...` |
| `new PurrRigidbody2D()` (PCS0533) | Give the object one in the Inspector |
| `GetComponentInParent<PurrRigidbody2D>()` asked of something other than a collider (PCS0533) | An object's own body is `GetComponent<PurrRigidbody2D>()` |
| `target.MovePosition(p)` on another object's body (PCS0533) | Give that object's own class a method that sends it. The build can't tell which objects `target` may be |

### An Animator or another Unity object

- **PCS0548:** a simulated method calls a Unity presentation object directly. Wrap the call in `View(() => ...)`, or move
  it to a `[View]` method.
- **PCS0544:** a `View(...)` uses the body itself. Read the value you need (`rb.linearVelocity`), or take
  `PurrRigidbody2D rb` as a parameter of a `[View]` method.

### Unity's own `Rigidbody2D` or joints

Unity's `Rigidbody2D` and 2D joints aren't part of the match. [Convert
them](bodies-and-colliders.md#convert-objects-that-use-unitys-physics) with a right-click. In simulated code, use the
package's types:

| You write | Write instead |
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

Each is reported once, where the value is declared. In a `[View]` method or a `View(() => ...)`, which run on this machine
only, a `Rigidbody2D` is Unity's and you can use it.
{% endtab %}
{% endtabs %}

## Next

- [Collisions and triggers](touches.md) to react to what your bodies hit.
- [Joints](joints.md) to hold bodies together.
- [Differences from your engine](differences.md) for how 2D bodies turn, sleep and slow down.
