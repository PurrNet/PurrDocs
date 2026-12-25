---
description: Run code when two 2D objects start or stop touching, to pick up a coin, take damage or play a sound.
---

# Collisions and triggers

Run code when two objects start or stop touching: pick up a coin, take damage, play a sound.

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

## React to a touch

{% tabs %}
{% tab title="Unity" %}
This collector counts the coins it passes through, and loses health when something hits it hard:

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

- These are Unity's own message names. The mark `[On<Events.Touched2D>]` makes the match send them, on every machine.
- `OnTriggerEnter2D` runs for a *trigger*, a collider that bodies pass through (**Is Trigger**).
- `OnCollisionEnter2D` runs for a solid touch.

**Don't forget the mark.** Without it, the message never runs for the match's touches. The build warns you (PCS0909), and
the quick fix adds it.

## Choose a message

| It runs when | Message | Mark |
|---|---|---|
| A touch starts | `OnCollisionEnter2D`, `OnTriggerEnter2D` | `[On<Events.Touched2D>]` |
| A touch goes on | `OnCollisionStay2D`, `OnTriggerStay2D` | `[On<Events.Touched2D>]` |
| A touch ends | `OnCollisionExit2D`, `OnTriggerExit2D` | `[On<Events.Parted2D>]` |

A trigger message takes a `Collider2D`, and a collision message takes a `Collision2D`. Common uses:

- `other.CompareTag("Player")`, `other.GetComponent<Wallet>()` and `other.transform.position`.
- `collision.gameObject`, the other body's object.
- `collision.relativeVelocity`, how fast they met.
- `collision.GetContact(0).point`, where they met.

## Play a sound or a spark

Add `Local` to the mark for something that only shows the touch: `[On<Events.Touched2D>, Local]` or
`[On<Events.Parted2D>, Local]`. The method then runs on this machine only, and can't change the match.

A local method can read only its own object. If it needs to know what was touched, or how hard, keep that in a field from
the simulated message. Then show the field in a `[View]` method.

[Showing the match on screen](../../simulated-code/views.md) has more on what only this machine shows.

## Hear touches as an event

One method can hear every touch, solid or trigger:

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

| Event | What it has |
|---|---|
| `Events.Touched2D`, when a touch starts | `other` (the object touched), `trigger`, `contacts`, `collider` (the other's), `thisCollider` (yours) |
| `Events.Hit2D`, when two bodies hit | `other`, `collider`, `thisCollider`, `point`, `normal`, `speed` |

`Events.Parted2D` is sent when a touch ends. They all work as
[in 3D](../physics/touches.md#the-touch-as-an-event).

## Details

### Who hears a message

- A collision message goes to both bodies' objects, as in Unity.
- A trigger message goes to the trigger's object, and to the object of what came in.
- Each is sent once per pair of colliders. If a body made of two colliders lands on the floor, it hears
  `OnCollisionEnter2D` twice.
- A script on a child object with one of the body's colliders (feet, a hitbox) hears that collider's messages too. Its
  `collision.otherCollider` is that collider. `relativeVelocity` and the contacts are its body's.

### What a message gives you

- **A trigger's `Collider2D`** is the object of the collider that came in, as in a [query](queries.md).
- **A `Collision2D`** has:
  - `gameObject` and `transform`, the other body's object;
  - `collider`, the other's collider, and `otherCollider`, your own, as Unity 2D names them;
  - `relativeVelocity`, `contacts`, `contactCount` and `GetContact(i)`;
  - `enabled`, which is always true. A touch that a one-way platform lets through isn't sent.
- **A `ContactPoint2D`** has `point`, `normal`, `separation`, `normalImpulse`, `collider`, `otherCollider` and `enabled`.
- You can pass a `Collision2D` to a method of your own.

### Names in the event

- What the event calls `thisCollider`, a `Collision2D` calls `otherCollider`.
- `t.contacts` holds `ContactPoint2D`s, which keep Unity 2D's own names.
- In a local event method, you get Unity's own objects. `t.other` and the colliders are null when this machine shows
  nothing for them, or can't say which collider it was.

## If you get an error

| You write | Write instead |
|---|---|
| `OnCollisionStay2D` or `OnTriggerStay2D` marked `, Local` (PCS0519) | Keep the state in a field from the simulated Stay handler and show it in a `[View]` method |
| A message that takes something other than Unity's parameter (PCS0519) | `OnCollisionEnter2D(Collision2D collision)`, `OnTriggerEnter2D(Collider2D other)` |
| `collision.rigidbody`, a contact's `rigidbody` (PCS0533) | `collision.gameObject.GetComponent<PurrRigidbody2D>()`; `contact.collider.GetComponentInParent<PurrRigidbody2D>()`: Unity's own `Rigidbody2D` is not a body of the match |
| `collision.otherRigidbody` (PCS0533) | `GetComponent<PurrRigidbody2D>()` |
| `collision.GetContacts(array)` (PCS0533) | `collision.contacts`, or `collision.GetContact(i)` up to `collision.contactCount` |
| A contact's `tangentImpulse`, `relativeVelocity`, `friction`, `bounciness`, `otherRigidbody` (PCS0533) | `normalImpulse`; `collision.relativeVelocity`; the colliders' own values, set in the Inspector; `GetComponent<PurrRigidbody2D>()` |
| `new Collision2D()` (PCS0533) | Nothing: a message is handed the touch its physics found |
| `relativeVelocity`, the contacts, or another object's components, tag or place in an `[On<Events.Touched2D>, Local]` method (PCS0533) | Read them in the simulated handler and keep what is shown in a field, which a `[View]` method shows. A local handler runs at this machine's frame, when the physics and the match have moved on, and is handed only its own object |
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

- `SimulatedArea2D` is an area that is part of the match. Bodies pass through it.
- `Simulated.on(body_entered, _entered)` runs `_entered` on every machine when a body enters.

## Choose a signal

| It runs when | Signal |
|---|---|
| A touch starts | `body_entered(body)` |
| A touch ends | `body_exited(body)` |

A `SimulatedRigidBody2D` and a `SimulatedArea2D` have both. Connect them with `Simulated.on` in `_ready`, as in
[3D](../physics/touches.md).

## Play a sound or a spark

Connect with `Simulated.local(<signal>, fn)` in `_ready` instead. The function then runs on this machine only, and can't
change the match. [Showing the match on screen](../../simulated-code/views.md) has more on what only this machine shows.

## Details

- An `Area2D` with no script isn't part of the match.
- A simulated area has **Monitoring** and **Monitorable** off in Godot, because the match does that work instead.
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

- `SimulatedArea2D` is an area that is part of the match. Bodies pass through it.
- `[On<Events.Touched2D>]` runs `OnTouched` on every machine when something touches it.

## Choose an event

| It runs when | Mark |
|---|---|
| A touch starts | `[On<Events.Touched2D>]` |
| A touch ends | `[On<Events.Parted2D>]` |

Bodies and areas hear both. `t.Other` is the node it touched, a `Node2D`. `t.Trigger` is true for an area's touch.

## Play a sound or a spark

Mark the method `[On<T>, Local]`, such as `[On<Events.Touched2D>, Local]`. It then runs on this machine only, and can't
change the match. [Showing the match on screen](../../simulated-code/views.md) has more on what only this machine shows.

## Details

- An `Area2D` with no script isn't part of the match.
- A simulated area has **Monitoring** and **Monitorable** off in Godot, because the match does that work instead.
{% endtab %}
{% tab title="Three.js" %}
This collector counts the triggers it enters, and loses health when it meets something fast:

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

- `e.trigger` is true when one of the two is a *trigger*, a collider that bodies pass through.
- `e.speed` is how fast they met.

## Choose an event

| It runs when | Event | What it has |
|---|---|---|
| A touch starts | `Physics2D.Touched` | `other`, `part`, `otherPart`, `trigger` |
| A touch ends | `Physics2D.Parted` | `other`, `part`, `otherPart`, `trigger` |
| Two bodies hit | `Physics2D.Hit` | `other`, `part`, `otherPart`, `point`, `normal`, `speed` |

They work as [in 3D](../physics/touches.md).

## Play a sound or a spark

Mark the method `@on(T) @local`. It then runs on this machine only, and can't change the match. [Showing the match
on screen](../../simulated-code/views.md) has more on what only this machine shows.
{% endtab %}
{% endtabs %}

## Next

- [Raycasts and queries](queries.md) to check whether a body is touching the ground right now.
- [One-way platforms](one-way-platforms.md), which send nothing for a body they let through.
- [Differences from your engine](differences.md) for exactly when touch messages arrive.
