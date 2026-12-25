---
description: Push 3D bodies, set their speed, or send them to a place from simulated code.
---

# Push and move bodies

Push a 3D body, set its speed, or send it to a place. Do it in *simulated* code, the code that runs as part of the match. The body then moves the same way on every machine.

Always use the body's own members, not the object's transform. The physics writes the transform after each step, so a position you write there is lost.

## Push a body

An *impulse* is one sudden push. A *force* pushes for as long as you keep giving it. A *torque* turns the body.

{% tabs %}
{% tab title="Unity" %}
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

* `[Simulate]` runs the method once every *tick*, a fixed step of the match's time.
* The `PurrRigidbody rb` parameter is the object's own body. `GetComponent<PurrRigidbody>()` means the same thing.
* `AddForce` works in every `ForceMode`. So do `AddTorque`, `AddRelativeForce` and `AddRelativeTorque`.

When you add a script like this in the Inspector, it adds a `PurrRigidbody` for you. If an object has the script but no `PurrRigidbody`, the build gives an error that names the object.
{% endtab %}
{% tab title="Godot" %}
Call Godot's own methods from the body's simulated script, such as `apply_central_impulse`. The [crate on the physics overview](README.md#push-it-from-code) is an example.

You can push another node's rigid body the same way. The coin on [Collisions and triggers](touches.md) does this.
{% endtab %}
{% tab title="Godot C#" %}
Call Godot's own methods from the body's simulated script, such as `ApplyCentralImpulse`. The [crate on the physics overview](README.md#push-it-from-code) is an example.

You can push another node's rigid body the same way. The coin on [Collisions and triggers](touches.md) does this.
{% endtab %}
{% tab title="Three.js" %}
Take the body as a parameter of a state class's method, such as `jump(body: Physics3D.Body)` in the [crate on the physics overview](README.md#make-a-crate-that-falls-and-lands). Then set one of these for a push in this tick's step. A *tick* is a fixed step of the match's time.

* `impulse` or `force` to push it
* `angularImpulse` or `torque` to turn it
{% endtab %}
{% tab title="Unreal" %}
Call the Actor's **Purr Body** in simulated code:

| To | Call |
|---|---|
| Push once | `AddImpulse(Impulse, bVelChange)` |
| Turn once | `AddAngularImpulseInRadians(Impulse, bVelChange)` |
| Push for this tick | `AddForce(Force)` |
| Turn for this tick | `AddTorqueInRadians(Torque)` |
| Push at a point, which also turns the body | `AddImpulseAtLocation(Impulse, Location)`, `AddForceAtLocation(Force, Location)` |

* With `bVelChange`, an impulse is a change of speed, whatever the body weighs.
* Call a force each tick it pushes.
* The [crate on the physics overview](README.md#push-it-from-code) is an example.

In a Blueprint, they are nodes of the Purr Body.
{% endtab %}
{% endtabs %}

## Set a body's speed

{% tabs %}
{% tab title="Unity" %}
Set `rb.linearVelocity` to move the body and `rb.angularVelocity` to turn it. You can also read both. `rb.velocity` works too.
{% endtab %}
{% tab title="Godot" %}
On a rigid body, set `linear_velocity` to move it and `angular_velocity` to turn it. You can also read both.
{% endtab %}
{% tab title="Godot C#" %}
On a rigid body, set `LinearVelocity` to move it and `AngularVelocity` to turn it. You can also read both.
{% endtab %}
{% tab title="Three.js" %}
Set the body's `velocity` to move it and `angularVelocity` to turn it. You can also read both.
{% endtab %}
{% tab title="Unreal" %}
Call `SetPhysicsLinearVelocity` to move the body, in centimeters a second. Call `SetPhysicsAngularVelocityInDegrees` or `SetPhysicsAngularVelocityInRadians` to turn it. In simulated code, you can also read both with the `Get` functions.

`Tick` can't ask a body its speed. Keep it in a `UPROPERTY` from simulated code, and read that.

## Make a moving platform

Use a kinematic body: a Purr Body with its **Type** set to **Kinematic**. Call `AddActorWorldOffset` or `SetActorLocation` in a `SIMULATE` method. The body goes there over the physics step. It carries a character that stands on it, and pushes what is in its way.

A platform needs simple collision to carry what stands on it.

## Push bodies away from a blast

`AddRadialImpulse` pushes a body away from a point:

{% code title="Barrel.h" %}
```cpp
UCLASS()
class ABarrel : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) float Strength = 60000;     // kilogram centimeters a second: 600 newton seconds
	UPROPERTY(EditAnywhere) float Radius = 600;
	UPROPERTY() bool bLit = false;

	SIMULATE() void Explode()
	{
		if (!bLit) return;
		TArray<ASimulatedActor*> Near;
		Match::SphereOverlapActors(Near, GetActorLocation(), Radius, this);
		for (ASimulatedActor* Each : Near)
			if (UPurrBodyComponent* Hit = Each->FindComponentByClass<UPurrBodyComponent>())
				Hit->AddRadialImpulse(GetActorLocation(), Radius, Strength, RIF_Linear);
		Destroy();
	}
};
```
{% endcode %}

* `RIF_Linear` is weaker the farther the body is. `RIF_Constant` is as strong everywhere in the radius.
* `AddRadialForce` does the same for one tick. With a strength under 0, it pulls, like a black hole.
* `SetCenterOfMass`, or **Center Of Mass Offset** in the Details, moves where the weight is. Lower it, and a car tips over less.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Make a moving platform

Give the platform a `PurrRigidbody` with **Is Kinematic**, and send it to its next place each tick with `MovePosition`:

```csharp
public class Platform : SimulatedIdentity
{
    PurrRigidbody rb;
    void Awake() => rb = GetComponent<PurrRigidbody>();

    [Simulate]
    void FixedUpdate() => rb.MovePosition(rb.position + Vector3.right * 2.5f * Match.fixedDeltaTime);
}
```

What rides the platform goes along, and what is in its way is pushed. Use `rb.MoveRotation(q)` to turn it, or `rb.Move(p, q)` for both.

* **A kinematic body travels there during the tick's step.** After the step it is exactly where you sent it, with no velocity.
* **A dynamic body is put there as the step starts.** It keeps its velocity.
* `MovePosition` and `MoveRotation` in one tick are one move. If you call either twice, the last call wins.
* You can only send the object's own body. For another object, `target.MovePosition(p)` gives an error (PCS0533). Give that object's class a method that sends it.

## Keep the body in a field

Set the field in `Awake`, then use it anywhere in the class:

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

`if (rb == null) rb = ...` and `rb ??= ...` work too. Every value you give the field must be `GetComponent<PurrRigidbody>()`.

Keep the field private. The Inspector could fill a `public` or `[SerializeField]` field with another object's body, so using one gives an error (PCS0533). If you need it in the Inspector, set it to your own body with `rb = GetComponent<PurrRigidbody>();`, as a statement of its own. Do that in `Awake`, in `Start`, or in an `[On<Events.EarlySpawned>]` or `[On<Events.Spawned>]` method.

## Push another object's body

Use a `public PurrRigidbody target;` field that the Inspector fills, and check it for `null`:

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

You can also get the body from an object you found:

| The body of | Is |
|---|---|
| Another object | `other.GetComponent<PurrRigidbody>()` |
| What touched you, in `OnCollisionEnter(Collision collision)` | `collision.gameObject.GetComponent<PurrRigidbody>()` |
| What a ray hit | `hit.transform.GetComponent<PurrRigidbody>()` |
| A collider: a trigger's `other`, an overlap's result or `hit.collider` | `other.GetComponentInParent<PurrRigidbody>()`. It finds the body on the collider's object or above it |

The result is `null` for scenery, which has no `PurrRigidbody`.

## Push everything in a blast

Find what is near with an overlap, then call `AddExplosionForce` on each body:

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

The push works as in Unity 6. It gets weaker with the distance from the blast to the nearest point of the box around the body's colliders. It pushes at that point, so it also turns the body. `upwards` treats the blast as that much lower.

You don't need to set anything up on the bodies you push.

## Keep a list of bodies

Use a `List<PurrRigidbody>` or a `PurrRigidbody[]` to keep other objects' bodies. This magnet pulls every body tagged "Metal":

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

* **Search once, when the object is spawned.** `FindObjectsByType` goes through every body each time, so don't call it every tick.
* **Remove destroyed bodies.** They are `null` in the list, as in Unity.

To keep track of what is inside a trigger, change the list as things come and go:

* In `OnTriggerEnter`: `inside.Add(other.GetComponentInParent<PurrRigidbody>())`
* In `OnTriggerExit`: `inside.Remove(other.GetComponentInParent<PurrRigidbody>())`
* In `FixedUpdate`: a `foreach` over `inside`
{% endtab %}
{% tab title="Godot" %}
## Make a moving platform

Use an animatable body and set its position and rotation each tick. It pushes what is in its way. An animatable body has no velocity or impulse members. See [moving platforms](character.md#moving-platforms-and-pushing-crates) for the script.
{% endtab %}
{% tab title="Godot C#" %}
## Make a moving platform

Use an animatable body and set its position and rotation each tick. It pushes what is in its way. An animatable body has no velocity or impulse members. See [moving platforms](character.md#moving-platforms-and-pushing-crates) for the script.

You can also move a platform that has no script, from another object's code:

1. Add `[Export] public AnimatableBody3D Deck;` and assign the platform itself in the Inspector.
2. In a simulated method, read its place with `var p = Deck.GlobalPosition;`.
3. Write the new place: `Deck.GlobalPosition = new Vector3(p.X + 2f * Match.DeltaTime, p.Y, p.Z);`. This moves it at 2 meters per second.

Move the body itself, not a parent node. If only the parent moves, the physics body stays where it was.
{% endtab %}
{% tab title="Three.js" %}
## Run code for every body

A `static` method with parts as parameters runs for every entity that has all of them. This one finds the lowest body:

```ts
import { after, Physics3D, simulate, Simulated, Stages, type f32 } from "@purrnet/cheetah";

export class Lowest extends Simulated {
    static y: f32 = 100;

    @simulate @after(Stages.Physics) static track(body: Physics3D.Body) {
        if (body.position.y < Lowest.y) Lowest.y = body.position.y;
    }
}
```

`@after(Stages.Physics)` runs it after the physics step, so it reads what this tick's step made.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Details

### What you can use on a `PurrRigidbody`

* **Speed and place:** `linearVelocity` (and `velocity`), `angularVelocity`, `position`, `rotation`.
* **Damping:** `linearDamping` (`drag`), `angularDamping` (`angularDrag`).
* **Pushes:** `AddForce`, `AddTorque`, `AddRelativeForce`, `AddRelativeTorque`, `AddExplosionForce`, and `AddForceAtPosition(force, point)`, which pushes at a point and so also turns the body. Every `ForceMode` works.
* **Points on the body:** `GetPointVelocity(point)` and `GetRelativePointVelocity(point)` give how fast a point that turns with the body is moving. `ClosestPointOnBounds(point)` gives the nearest point of the box around its colliders.
* **Mass:** `mass`, read and set. It is kept between 1e-7 and 1e9, as in Unity. Setting NaN changes nothing.
* **Center of mass:** `automaticCenterOfMass`, `centerOfMass`, `worldCenterOfMass` and `ResetCenterOfMass`. Set `centerOfMass` to choose the point the body turns about. Read it to get that point, or the one its colliders give.
* **Settings:** `isKinematic`, `useGravity`, and `collisionDetectionMode` (set).
* **Sleep:** `Sleep`, `WakeUp` and `IsSleeping`.
* **Your own body only:** `MovePosition`, `MoveRotation`, `Move`, `constraints` and `freezeRotation`.

`constraints` and `freezeRotation` can be read and set, also with `|=`, `&=` and `^=`. For example, `rb.constraints = RigidbodyConstraints.FreezePositionY | RigidbodyConstraints.FreezeRotation;` holds the body along those world axes from that tick's step.

**When it takes effect.** A method that pushes a body runs before the physics step, as `FixedUpdate` does in Unity. What it pushes moves in this tick's step. What it reads, such as `GetPointVelocity` or a query, is as the last step left it.

**Cost of `MovePosition`.** Sending a body costs no more than setting a value. The build gives each object of the class a small record for it. A body whose class never sends it carries nothing.

### Rules for other objects' bodies

* **Change it in a statement of its own**, such as `target.useGravity = false;`, not inside a larger expression.
* **To look for a body in a loop,** start with `PurrRigidbody ahead = default;`. Assign `ahead = other.GetComponent<PurrRigidbody>();` when you find it, and test `ahead != null` after the loop. Assigning `null` to a body gives an error (PCS0103). The same applies to `PurrRigidbody2D`.
* **Instead of `other.TryGetComponent(out PurrRigidbody body)`,** write `var body = other.GetComponent<PurrRigidbody>(); if (body != null) ...`.
* **Call `GetComponentInParent<PurrRigidbody>()` only on a collider.** On anything else it gives an error (PCS0533). For an object's own body, use `GetComponent<PurrRigidbody>()`.

### Finding bodies in the scene

* `FindObjectsByType<PurrRigidbody>(FindObjectsSortMode.None)` finds every body that isn't scenery, kinematic ones included. The older `FindObjectsOfType` works too.
* Its `.Length` counts the bodies without making a list.
* `FindObjectOfType<PurrRigidbody>()` finds one.

### Reading a body as the tick started

Simulated methods can run on several threads. A method that reads one `PurrRigidbody` and changes another has to stay on one thread, because the two may be the same object. The build tells you where that costs you (PCS0902).

To keep the threads, read the body as it was when the tick started, with `target.Previous()`:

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

* No method of the tick changes what `Previous()` reads, so there is nothing to wait for.
* A body made this tick has no previous value: `target.Previous() == null`.
* You can't change the previous value. Trying to gives an error (PCS0528).
* `PurrRigidbody2D` has `Previous()` too.

## If you get an error

### A member that isn't supported (PCS0533)

| You used | Do this instead |
|---|---|
| The inertia | Shape the colliders in the Inspector |
| `constraints` or `freezeRotation` of another object's body | Set them in a method of that object's own class |
| `MovePosition`, `MoveRotation` or `Move` of another object's body | Call them in a method of that object's own class. The build can't tell which objects a reference may be |
| `interpolation` | Remove it. The runner already shows every object smoothly between ticks |
| `new PurrRigidbody()` | Add the component in the Inspector |
| A `ForceMode` kept in a variable | Write it in the call: `ForceMode.Impulse` |
| `SweepTest`, the speed limits or the solver settings | Remove it. The match doesn't support it |

### Unity's own `Rigidbody` or joints in simulated code

These belong to Unity's own physics, not to the match. [Convert the components](bodies-and-colliders.md#converting-objects-made-with-unitys-own-physics) with a right-click, then change the code:

| You wrote | Write instead |
|---|---|
| `GetComponent<Rigidbody>()`, or `GetComponentInParent`, `GetComponentInChildren`, `TryGetComponent`, `AddComponent` or `FindObjectsOfType` of it (PCS0510) | `GetComponent<PurrRigidbody>()` |
| A field, a local or a parameter of type `Rigidbody`, `new Rigidbody()` or `typeof(Rigidbody)` (PCS0533) | `PurrRigidbody` |
| `HingeJoint`, `FixedJoint`, `SpringJoint`, `CharacterJoint` or `ConfigurableJoint`, used in any of these ways (PCS0510, PCS0533) | `PurrHingeJoint` and the others: `GetComponent<PurrHingeJoint>()` |
| `collision.rigidbody`, `collision.body` (PCS0533) | `collision.gameObject.GetComponent<PurrRigidbody>()` |
| `hit.rigidbody` (PCS0533) | `hit.transform.GetComponent<PurrRigidbody>()` |
| `other.attachedRigidbody`, of any collider (PCS0533) | `other.GetComponentInParent<PurrRigidbody>()` |
| `collision.thisRigidbody` and its velocities (PCS0533) | `GetComponent<PurrRigidbody>()`: it is this object's own |

Each error shows once, where the value is declared. For a `Rigidbody rb;` field, that is the field, not the lines that use `rb`.

You can still use a Unity `Rigidbody` in code that only runs on this machine: a `[View]` method or a `View(() => ...)`. A `public Rigidbody shown;` field that only such code names is Unity's own, and `shown.AddForce(...)` works there as in any Unity script. A plain script, such as a HUD, can read a `PurrRigidbody` but can't change it. See [Physics outside simulated code](plain-code.md).
{% endtab %}
{% endtabs %}

## Next

* [Collisions and triggers](touches.md): react to what your bodies hit.
* [Joints](joints.md): hold bodies together.
* [Differences from your engine](differences.md): how forces and kinematic bodies compare with your engine's physics.
