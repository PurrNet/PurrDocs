---
description: Hear when two 2D colliders start and stop touching, in simulated code that changes the match or in local code that only shows it.
---

# Collisions and triggers

As in [3D](../physics/touches.md), the match tells you when two colliders start touching and when they stop, and a
touch with a trigger is marked as a trigger's. Hear it in simulated code to change the match (count a coin, take
health), or in a local handler on this machine only, for a sound or a spark ([What only this machine
shows](../../simulated-code/views.md)).

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

## A coin and a crash

{% tabs %}
{% tab title="Unity" %}
This collector counts coins it passes through and loses health when something hits it hard:

```csharp
public class Collector : SimulatedIdentity
{
    public int coins, health = 100;

    [On<Events.Touched2D>]
    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Coin"))
            coins += 1;
    }

    [On<Events.Touched2D>]
    void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.relativeVelocity.magnitude > 8)
            health -= 10;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Save this as `pickup.gd`. When a `Jumper` enters the pickup's area, the pickup disappears:

{% code title="pickup.gd" %}
```gdscript
class_name Pickup
extends SimulatedArea2D

var taken := false


func _ready() -> void:
	Simulated.on(body_entered, _entered)


func _entered(body: Node2D) -> void:
	if body is Jumper and not taken:
		taken = true
		queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Pickup.cs`. When a `Jumper` enters the pickup's area, the pickup disappears:

{% code title="Pickup.cs" %}
```csharp
public partial class Pickup : SimulatedArea2D
{
    public bool Taken;

    [On<Events.Touched2D>]
    void OnTouched(Events.Touched2D t)
    {
        if (Taken) return;
        if (t.Other is Jumper)
        {
            Taken = true;
            QueueFree();
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
This collector counts the triggers it enters and loses health when it meets something fast:

```ts
import { on, Physics2D, Simulated, type i32 } from "@purrnet/cheetah";

export class Collector extends Simulated {
    coins: i32 = 0;
    health: i32 = 100;

    @on(Physics2D.Touched) touched(e: Physics2D.Touched) {
        if (e.trigger) this.coins += 1;
    }

    @on(Physics2D.Hit) hit(e: Physics2D.Hit) {
        if (e.speed > 8) this.health -= 10;
    }
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Collision and trigger messages

Mark `OnCollisionEnter2D`, `OnCollisionStay2D`, `OnTriggerEnter2D` and `OnTriggerStay2D` with `[On<Events.Touched2D>]`,
and `OnCollisionExit2D` and `OnTriggerExit2D` with `[On<Events.Parted2D>]`. The match then sends them on every machine,
as its 2D physics finds two colliders touching, staying in touch, or no longer touching.

Unity's own 2D physics doesn't move a simulated object, and only sends touches for what it moves itself, so an unmarked
message never runs for the match's touches. The build warns about it (PCS0909), and the quick fix adds the mark.

What only shows the touch (a sound, a spark) is marked `[On<Events.Touched2D>, Local]` (or
`[On<Events.Parted2D>, Local]`). It runs on this machine as its simulation sees the touch, changes nothing in the
match, and reads only its own object. If it needs to know what was touched, how hard, or against what, have the
simulated handler keep that in a field.

### Who hears a message

As in Unity, a collision message goes to both bodies' objects, and a trigger message to the trigger's object and to the
object of what came in. Each is sent once per pair of colliders, so a body made of two colliders landing on the floor
hears `OnCollisionEnter2D` twice.

A script on a child of a `PurrRigidbody2D`'s object that has one of the body's colliders (feet, a hitbox) hears that
collider's messages too, both collisions and triggers, as in Unity. Its `collision.otherCollider` is that collider, and
`relativeVelocity` and the contacts are its body's.

### What a message gives you

**Taken:**

- A trigger message's `Collider2D` is the object of the collider that came in, as a query's is:
  `other.GetComponent<Wallet>()`, `other.CompareTag("Player")`, `other.transform.position`.
- A `Collision2D`'s `gameObject` and `transform` (the other body's object), `collider` (the other's collider, as Unity
  2D names it) and `otherCollider` (this object's own), `relativeVelocity`, `contacts`, `contactCount`,
  `GetContact(i)`, and `enabled` (always true: a touch a one-way platform lets through isn't sent).
- A `ContactPoint2D`'s `point`, `normal`, `separation`, `normalImpulse`, `collider`, `otherCollider` and `enabled`.
- A `Collision2D` can be handed to a method of your own, like any value.

**Refused, each with what to write instead:**

| You wrote | Write instead |
|---|---|
| `OnCollisionStay2D` or `OnTriggerStay2D` marked `, Local` (PCS0519) | Keep the state in a field from the simulated Stay handler and show it in a `[View]` method |
| A message that takes something other than Unity's parameter (PCS0519) | `OnCollisionEnter2D(Collision2D collision)`, `OnTriggerEnter2D(Collider2D other)` |
| `collision.rigidbody`, a contact's `rigidbody` (PCS0533) | `collision.gameObject.GetComponent<PurrRigidbody2D>()`; `contact.collider.GetComponentInParent<PurrRigidbody2D>()`: Unity's own `Rigidbody2D` is not a body of the match |
| `collision.otherRigidbody` (PCS0533) | `GetComponent<PurrRigidbody2D>()` |
| `collision.GetContacts(array)` (PCS0533) | `collision.contacts`, or `collision.GetContact(i)` up to `collision.contactCount` |
| A contact's `tangentImpulse`, `relativeVelocity`, `friction`, `bounciness`, `otherRigidbody` (PCS0533) | `normalImpulse`; `collision.relativeVelocity`; the colliders' own values, set in the Inspector; `GetComponent<PurrRigidbody2D>()` |
| `new Collision2D()` (PCS0533) | Nothing: a message is handed the touch its physics found |
| `relativeVelocity`, the contacts, or another object's components, tag or place in an `[On<Events.Touched2D>, Local]` method (PCS0533) | Read them in the simulated handler and keep what is shown in a field, which a `[View]` method shows. A local handler runs at this machine's frame, when the physics and the match have moved on, and is handed only its own object |

### The touch as an event

As in [3D](../physics/touches.md#the-touch-as-an-event), the same touches are also events of the match, with Unity's
2D suffix: `Events.Touched2D`, `Events.Parted2D` and `Events.Hit2D`.

```csharp
public class Spiky : SimulatedIdentity
{
    public int coins, health = 100;

    [On<Events.Touched2D>]
    void OnTouched2D(Events.Touched2D t)
    {
        if (t.trigger) { coins += 1; return; }
        if (t.other.CompareTag("Spikes")) health -= 10; // t.other: the GameObject touched
    }
}
```

`t.collider` is the other's `Collider2D` and `t.thisCollider` is yours (what a `Collision2D` calls `otherCollider`),
the same words as 3D's. A `ContactPoint2D` in `t.contacts` keeps Unity 2D's own names. `Events.Hit2D` has `other`,
`collider`, `thisCollider`, `point`, `normal` and `speed`.

An `[On<Events.Touched2D>, Local]` method is plain C# with Unity's own objects, as in 3D. Its `t.other` and colliders
are null where this machine shows nothing for them or can't say which collider it was.
{% endtab %}
{% tab title="Godot" %}
## Body and area signals

A `SimulatedRigidBody2D` or `SimulatedArea2D` hears `body_entered(body)` and `body_exited(body)`, connected with
`Simulated.on` in `_ready`, as in [3D](../physics/touches.md). A local handler is a function connected with
`Simulated.local(<signal>, fn)` in `_ready`.

An `Area2D` with no script isn't in the match. A simulated one has **Monitoring** and **Monitorable** off in Godot,
because the match does that work instead.
{% endtab %}
{% tab title="Godot C#" %}
## Touched2D and Parted2D

A body or an area hears `[On<Events.Touched2D>]` and `[On<Events.Parted2D>]`. `t.Other` is the node it touched (a
`Node2D`), and `t.Trigger` says whether it was an area's touch. A local handler is a method marked `[On<T>, Local]`.

An `Area2D` with no script isn't in the match. A simulated one has **Monitoring** and **Monitorable** off in Godot,
because the match does that work instead.
{% endtab %}
{% tab title="Three.js" %}
## Touch events

`@on(Physics2D.Touched)` and `@on(Physics2D.Parted)` give `other`, `part`, `otherPart` and `trigger`, and
`@on(Physics2D.Hit)` gives `other`, `part`, `otherPart`, `point`, `normal` and `speed`, as in
[3D](../physics/touches.md). A local handler is a method marked `@on(T) @local`.
{% endtab %}
{% endtabs %}

## Next

- [Queries and raycasts](queries.md), including asking whether a body is touching the ground right now.
- [One-way platforms](one-way-platforms.md), whose let-through touches send nothing.
- [Where it differs from your engine](differences.md) for exactly when touch messages arrive.
