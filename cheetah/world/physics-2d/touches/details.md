---
description: Get every 2D touch in one method, and look up what a Collision2D has in simulated code.
---

# More about 2D collisions

{% tabs %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
This page is about Unity's collision messages. Everything for your engine is on [Collisions and triggers](../touches.md).
{% endtab %}
{% tab title="Unity" %}
## Get every touch in one method

Mark a method that takes the event itself. It runs for solid touches and for triggers:

```csharp
public class Spiky : SimulatedIdentity
{
    public int coins, health = 100;

    [On<Events.Touched2D>]
    void OnTouched(Events.Touched2D t)
    {
        if (t.trigger) coins += 1;
        else if (t.other.CompareTag("Spikes")) health -= 10;
    }
}
```

| Event | It is sent when | What it has |
|---|---|---|
| `Events.Touched2D` | A touch starts | `other` (the object it touched), `trigger`, `contacts`, `collider` (the other's), `thisCollider` (yours) |
| `Events.Parted2D` | A touch ends | `other`, `trigger`, `collider`, `thisCollider` |
| `Events.Hit2D` | Two bodies meet fast | `other`, `collider`, `thisCollider`, `point`, `normal`, `speed` |

With `Local`, `other` and the colliders are Unity's own objects. They are `null` if this machine shows nothing for them, so check first.

## What a message gives you

| Type | Members |
|---|---|
| `Collider2D`, in a trigger message | `CompareTag`, `GetComponent`, `transform`, `gameObject`, and what a [query's result](../queries.md) has |
| `Collision2D` | `gameObject`, `transform`, `collider` (the other's), `otherCollider` (yours), `relativeVelocity`, `contacts`, `contactCount`, `GetContact(i)` |
| `ContactPoint2D` | `point`, `normal`, `separation`, `normalImpulse`, `collider`, `otherCollider` |

You can pass a `Collision2D` to a method of your own.

## What isn't available

| You want | Do this instead |
|---|---|
| `collision.GetContacts(array)` | Use `collision.contacts`, or `GetContact(i)` up to `contactCount` |
| `collision.rigidbody` | `collision.gameObject.GetComponent<PurrRigidbody2D>()` |
| `collision.otherRigidbody` | `GetComponent<PurrRigidbody2D>()` |
| A contact's `relativeVelocity` | `collision.relativeVelocity` |
| A contact's `tangentImpulse` | There is only `normalImpulse` |
| `OnCollisionStay2D` or `OnTriggerStay2D` with `Local` | Set a field in the simulated message, and show it in a [view](../../../simulated-code/views.md) |
{% endtab %}
{% endtabs %}

## Next

* [Joints](../joints.md): hold bodies together.
* [Differences from your engine](../differences.md): exactly when touch messages arrive.
