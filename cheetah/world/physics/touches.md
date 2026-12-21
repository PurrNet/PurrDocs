---
description: Hear when two 3D colliders start and stop touching, in simulated code that changes the match or in local code that only shows it.
---

# Collisions and triggers

The match tells you when two colliders start touching and when they stop. A touch with a trigger is marked as a
trigger's, so one handler can tell a coin pickup from a crash.

You can hear a touch in two places:

- In **simulated code**, which may change the match: add a coin, take health, destroy the pickup. This runs on every
  machine.
- In a **local handler**, which only runs on this machine and is for things like a sound or a spark. It can't change
  the match. See [What only this machine shows](../../simulated-code/views.md).

{% tabs %}
{% tab title="Unity" %}
A local handler is a method marked `[On<T>, Local]`.
{% endtab %}
{% tab title="Godot" %}
A local handler is a function connected with `Simulated.local(<signal>, fn)` in `_ready`.
{% endtab %}
{% tab title="Godot C#" %}
A local handler is a method marked `[On<T>, Local]`.
{% endtab %}
{% tab title="Three.js" %}
A local handler is a method marked `@on(T) @local`.
{% endtab %}
{% endtabs %}

## A coin and a crash

{% tabs %}
{% tab title="Unity" %}
This wallet counts coins it walks through and loses health when something hits it hard:

```csharp
public class Wallet : SimulatedIdentity
{
    public int coins, health = 100;

    [On<Events.Touched>]
    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Coin"))
            coins += 1;
    }

    [On<Events.Touched>]
    void OnCollisionEnter(Collision collision)
    {
        if (collision.relativeVelocity.magnitude > 8)
            health -= 10;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Save this as `coin.gd`. When a `Crate` enters the coin's area, the coin kicks it upward and disappears:

{% code title="coin.gd" %}
```gdscript
class_name Coin
extends SimulatedArea3D

var taken := false


func _ready() -> void:
	Simulated.on(body_entered, _entered)


func _entered(body: Node3D) -> void:
	if body is Crate and not taken:
		(body as Crate).apply_central_impulse(Vector3.UP * 5.0 * (body as Crate).mass)
		taken = true
		queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Coin.cs`. When a `Crate` enters the coin's area, the coin kicks it upward and disappears:

{% code title="Coin.cs" %}
```csharp
public partial class Coin : SimulatedArea3D
{
    public bool Taken;

    [On<Events.Touched>]
    void OnTouched(Events.Touched t)
    {
        if (Taken) return;
        if (t.Other is Crate crate)
            crate.ApplyCentralImpulse(Vector3.Up * 5f);
        Taken = true;
        QueueFree();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
This purse counts the triggers it enters and loses health when it meets something fast:

```ts
import { on, Physics3D, Simulated, type i32 } from "@purrnet/cheetah";

export class Purse extends Simulated {
    coins: i32 = 0;
    health: i32 = 100;

    @on(Physics3D.Touched) touched(e: Physics3D.Touched) {
        if (e.trigger) this.coins += 1;           // it came into a trigger
    }

    @on(Physics3D.Hit) hit(e: Physics3D.Hit) {
        if (e.speed > 8) this.health -= 10;       // met something fast
    }
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Collision and trigger messages

Mark `OnCollisionEnter`, `OnCollisionStay`, `OnTriggerEnter` and `OnTriggerStay` with `[On<Events.Touched>]`, and
`OnCollisionExit` and `OnTriggerExit` with `[On<Events.Parted>]`. The match then sends them on every machine, as its
physics finds two colliders touching, staying in touch, or no longer touching. `OnCollisionEnter2D` and the other 2D
messages are sent to 2D bodies the same way ([2D collisions and triggers](../physics-2d/touches.md)).

Why the mark? Unity's own physics doesn't move a simulated object, and only sends touches for what it moves itself,
so an unmarked message never runs for the match's touches. The build warns about it (PCS0909), and the quick fix adds
the mark.

What only shows the touch (a sound, a spark) is marked `[On<Events.Touched>, Local]` (or `[On<Events.Parted>, Local]`).
It runs on this machine as its simulation sees the touch, changes nothing in the match, and reads only its own object.
If it needs to know what was touched, how hard, or against what, have the simulated handler keep that in a field.

### Who hears a message

As in Unity, a collision message goes to both bodies' objects, and a trigger message goes to the trigger's object and
to the object of what came in. Each is sent once per pair of colliders, so a body made of two colliders landing on the
floor hears `OnCollisionEnter` twice.

A script on a child of a `PurrRigidbody`'s object that holds one of the body's triggers (a sword's hitbox, a ground
sensor) hears that trigger's messages, as in Unity. `OnTriggerEnter` goes to the trigger's object, to the object of
what came in (its `PurrRigidbody`'s object where it has one), and to the trigger's `PurrRigidbody`'s object.

A solid collider's object hears nothing. PhysX sends a solid collider's collisions, and its touch of another object's
trigger, to its body's object alone, and so does the match. So an `OnCollisionEnter` on a child's object, or an
`OnTriggerEnter` on a solid child's object, never runs, in Unity or here, and the build warns about it. Hear it on the
`PurrRigidbody`'s object instead, where `collision.GetContact(0).thisCollider` tells you which collider touched, or make
the child's collider a trigger.

The `PurrRigidbody`'s object hears a touch before the child's object does (see [differences](differences.md)).

### What a message gives you

**Taken:**

- A trigger message's `Collider` is the object of the collider that came in, as a query's is:
  `other.GetComponent<Wallet>()`, `other.CompareTag("Player")`, `other.transform.position`.
- A `Collision`'s `gameObject` and `transform` (the other body's object), `collider` (the other collider's object),
  `thisCollider`, `relativeVelocity`, `contacts`, `contactCount`, `GetContact(i)`, `impulse`, and
  `foreach (ContactPoint contact in collision)` (as in Unity 6000.0).
- A `ContactPoint`'s `point`, `normal`, `separation`, `impulse`, `thisCollider` and `otherCollider`.
- A `Collision` can be handed to a method of your own, like any value.

**Refused, each with what to write instead:**

| You wrote | Write instead |
|---|---|
| `OnCollisionStay` or `OnTriggerStay` marked `, Local` (PCS0519) | Keep the state in a field from the simulated Stay handler and show it in a `[View]` method |
| A message that takes something other than Unity's parameter (PCS0519) | `OnCollisionEnter(Collision collision)`, `OnTriggerEnter(Collider other)` |
| `collision.rigidbody`, `collision.body` (PCS0533) | `collision.gameObject.GetComponent<PurrRigidbody>()`: Unity's own `Rigidbody` is not a body of the match |
| `collision.thisRigidbody` and its velocities (PCS0533) | `GetComponent<PurrRigidbody>()` |
| `collision.GetContacts(array)` (PCS0533) | `collision.contacts`, or `collision.GetContact(i)` up to `collision.contactCount` |
| `new Collision()` (PCS0533) | Nothing: a message is handed the touch its physics found |
| `relativeVelocity`, `impulse`, the contacts, or another object's components, tag or place in an `[On<Events.Touched>, Local]` method (PCS0533) | Read them in the simulated handler and keep what is shown in a field, which a `[View]` method shows. A local handler runs at this machine's frame, when the physics and the match have moved on, and is handed only its own object |

### The touch as an event

The same touches are also events of the match, which a method of any name can hear: `Events.Touched` when two
colliders start touching, `Events.Parted` when they stop, and `Events.Hit` when two bodies meet fast.

```csharp
public class Knight : SimulatedIdentity
{
    public int health = 100;
    public GameObject theirs;

    [On<Events.Touched>]
    void OnTouched(Events.Touched t)
    {
        if (t.trigger) return;                         // a trigger's touch and a solid one are one event
        if (t.other.CompareTag("Player")) { }          // t.other: the GameObject touched
        if (t.relativeVelocity.magnitude > 8)
            health -= 10;
    }

    [On<Events.Parted>] void OnParted(Events.Parted p) { }                   // p.other, p.collider, p.thisCollider, p.trigger
    [On<Events.Hit>] void OnHit(Events.Hit h) { if (h.speed > 8) health -= 10; } // h.other, h.point, h.normal, h.speed
}
```

`t.collider` is the other collider, as in a `Collision`, and `t.thisCollider` is yours. What was touched is a
`GameObject`, so you can compare it with a `public GameObject target` field (`t.other == target`): everything that can
be touched came from a scene object or a prefab. `t.contacts` are the pair's `ContactPoint`s, as in a `Collision`.

### Local touch events

An `[On<Events.Touched>, Local]` method is plain C# that Unity's runner calls on this machine when it hears the touch,
with Unity's own objects:

```csharp
public class Bell : SimulatedIdentity
{
    public AudioSource clang;

    [On<Events.Touched>, Local]
    void OnTouchedLocal(Events.Touched t)
    {
        if (t.other != null && t.other.CompareTag("Metal"))
            clang.Play();
    }
}
```

- `t.other` is null where this machine shows nothing for it.
- `t.collider` and `t.thisCollider` are Unity's own `Collider`s: the first of its kind on the object, or a second one of
  a kind (a second `BoxCollider`) where the touch was on it. Each is null where the object has more than one it could
  be.
- It runs once, when this machine predicts the tick, and isn't taken back if the server's run doesn't find the touch.
  `OnTouchedLocal([Verified] Events.Touched t)` runs only once the server has confirmed it.
- `relativeVelocity` and `contacts` are refused there (PCS0533), as is a broken joint's `j.joint`. Read them in the
  simulated handler and keep what is shown in a field.
{% endtab %}
{% tab title="Godot" %}
## Body and area signals

A `SimulatedRigidBody3D` or `SimulatedArea3D` hears touches through its signals, connected with `Simulated.on` in
`_ready`: `body_entered(body)` when another body starts touching it (or comes into the area), and `body_exited(body)`
when it stops. `Simulated.local` and `Simulated.verified` connect handlers that only show the touch ([What only this
machine shows](../../simulated-code/views.md)).

An `Area3D` meets a body where its own mask has the body's layer. Its **Monitorable** isn't read, and an `Area3D` with
no script isn't in the match, since nothing would hear it.

## Good to know

- **A character walking into a wall sends no contact.** A `SimulatedCharacterBody3D` is kinematic. When it walks into a
  `StaticBody3D`, neither body is dynamic, so the pair produces no solid contact event. Check `is_on_wall()` after
  `move_and_slide()`, and use `get_slide_collision(i).get_collider()` to identify the wall. To detect a character at a
  doorway, put a `SimulatedArea3D` in front of the wall and listen for `body_entered` and `body_exited` on the area.
- **A freed body still leaves the area.** If a crate leaves a `SimulatedArea3D`, the simulated `body_exited(body)`
  handler can still match `body is Crate`. If the crate calls `queue_free()` while inside, the area still hears the
  exit, but `body == null` and the type check fails. To count all occupants, decrement the count before checking the
  body's type.
- **Connect the signals on the rigid body.** For a ball striking an animatable gate, connect the signals on the rigid
  ball. The 3D crate example uses the rigid body's `mass` to scale the impulse. In [2D](../physics-2d/README.md), the
  Inspector's **Mass** affects physics but simulated GDScript can't read it, so give the ball a tuned impulse directly.
- **There is no separate high-speed hit signal.** For a skiff that takes damage ramming a fixed wall, save its
  incoming velocity in simulated code before the physics step. In `body_entered`, check that the other body is a wall
  and use the saved speed for damage: the solver may already have slowed the skiff by then. For two moving bodies,
  use the length of the difference between their incoming velocities as the relative speed. This measures speed, not
  the collision impulse.
{% endtab %}
{% tab title="Godot C#" %}
## Touched and Parted

Use `[On<Events.Touched>]` and `[On<Events.Parted>]` for the start and end of a physics contact or area overlap. A
solid contact needs at least one dynamic body.

The other node, `t.Other`, can be a floor baked from a `StaticBody3D` with no script. In simulation, test for a
simulated script, such as `t.Other is Crate`. Use `t.Trigger` to tell an area contact from a solid one. A solid
contact alone doesn't tell you whether the other body is static.

An `Area3D` meets a body where its own mask has the body's layer. Its **Monitorable** isn't read, and an `Area3D` with
no script isn't in the match, since nothing would hear it.

## Good to know

- **A character walking into a wall sends no contact.** A `SimulatedCharacterBody3D` is kinematic. When it walks into a
  `StaticBody3D`, `MoveAndSlide()` can stop it just short of the wall, and even if their shapes touch, this pair sends
  no solid contact events. After each move, compare `IsOnWall()` with the previous result to detect when the
  character starts or stops pushing against a wall. To see which colliders it met, loop over
  `GetSlideCollisionCount()` and read `GetSlideCollision(i).GetCollider()`.
- **Use an area for an entrance.** For an entrance that detects a character even when it stands still, put a
  `SimulatedArea3D` in front of the wall so the character overlaps it. The character can hear both events with
  `Trigger` set, even though neither object is dynamic.
- **Godot type checks belong in local handlers.** To check the Godot type with `t.Other is StaticBody3D`, use a
  [local handler](../../simulated-code/views.md#a-local-handler-when-this-machine-hears-an-event) such as `[On<Events.Touched>, Local]`. The same type test in
  simulation gives PCS0130.
- **The other node can be gone.** In `[On<Events.Parted>, Local]` and `[On<Events.Parted>, Local, Verified]`, check
  `p.Other` for `null` before using it. For example, if a projectile calls `QueueFree()` while inside an area, the
  area can still hear `Parted` after the projectile is gone.
{% endtab %}
{% tab title="Three.js" %}
## Touch events

`@on(Physics3D.Touched)` and `@on(Physics3D.Parted)` give `other` (the entity touched, or `null`), `part` and
`otherPart` (the colliders, where a body has several), and `trigger`.

`@on(Physics3D.Hit)` gives `other`, `point`, `normal` and `speed`, for a meeting faster than `Physics3D.hitSpeed`
(1 m/s by default).

A `static` handler with a part as a parameter (`static hit(e: Physics3D.Touched, crate: CrateState)`) hears the
touches of every entity that has that part.
{% endtab %}
{% endtabs %}

## Next

- [Layers](layers.md) to control which colliders touch at all.
- [Queries and raycasts](queries.md) to ask what is near instead of waiting for a touch.
- [Where it differs from your engine](differences.md) for exactly when touch messages arrive.
