---
description: Get every 3D touch in one method, look up what a Collision has, or take damage by the speed of a crash.
---

# More about 3D collisions

{% tabs %}
{% tab title="Godot C# / Three.js / Unreal" %}
This page is about Unity's collision messages and about GDScript. Everything for your engine is on [Collisions and triggers](../touches.md).
{% endtab %}
{% tab title="Unity" %}
## Get every touch in one method

Mark a method that takes the event itself. It runs for solid touches and for triggers:

```csharp
public class Knight : SimulatedIdentity
{
    public int coins, health = 100;

    [On<Events.Touched>]
    void OnTouched(Events.Touched t)
    {
        if (t.trigger) coins += 1;
        else if (t.relativeVelocity.magnitude > 8) health -= 10;
    }
}
```

| Event | It is sent when | What it has |
|---|---|---|
| `Events.Touched` | A touch starts | `other` (the object it touched), `trigger`, `relativeVelocity`, `contacts`, `collider` (the other's), `thisCollider` (yours) |
| `Events.Parted` | A touch ends | `other`, `trigger`, `collider`, `thisCollider` |
| `Events.Hit` | Two bodies meet faster than 1 meter per second | `other`, `point`, `normal`, `speed` |

With `Local`, `other` and the colliders are Unity's own objects. They are `null` if this machine shows nothing for them, so check first.

## What a message gives you

| Type | Members |
|---|---|
| `Collider`, in a trigger message | `CompareTag`, `GetComponent`, `transform`, `gameObject`, and what a [query's result](../queries.md) has |
| `Collision` | `gameObject`, `transform`, `collider` (the other's), `thisCollider` (yours), `relativeVelocity`, `impulse`, `contacts`, `contactCount`, `GetContact(i)` |
| `ContactPoint` | `point`, `normal`, `separation`, `impulse`, `thisCollider`, `otherCollider` |

You can pass a `Collision` to a method of your own.

## What isn't available

| You want | Do this instead |
|---|---|
| `collision.GetContacts(array)` | Use `collision.contacts`, or `GetContact(i)` up to `contactCount` |
| `collision.rigidbody` | `collision.gameObject.GetComponent<PurrRigidbody>()` |
| `collision.thisRigidbody` | `GetComponent<PurrRigidbody>()` |
| `OnCollisionStay` or `OnTriggerStay` with `Local` | Set a field in the simulated message, and show it in a [view](../../../simulated-code/views.md) |
| `relativeVelocity`, `impulse` or the contacts with `Local` | The same |
{% endtab %}
{% tab title="Godot" %}
## Take damage from a crash

`body_entered` doesn't tell you how fast the two met, and the crash has already slowed the body. Save the speed before the physics step:

{% code title="skiff.gd" %}
```gdscript
class_name Skiff
extends SimulatedRigidBody3D

var health := 100.0
var speed := 0.0


#@simulate @before(Stages.PHYSICS)
func _remember(_delta: float) -> void:
	speed = linear_velocity.length()


#@on(body_entered)
func _crashed(_body: Node3D) -> void:
	if speed > 8.0:
		health -= speed
```
{% endcode %}

For two bodies that both move, save both velocities and use the length of their difference.
{% endtab %}
{% endtabs %}

## Next

* [Joints](../joints.md): hold bodies together.
* [Differences from your engine](../differences.md): exactly when touch messages arrive.
