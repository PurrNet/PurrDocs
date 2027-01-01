---
description: Run code when two 2D objects start or stop touching, to pick up a coin, take damage or play a sound.
---

# Collisions and triggers

Run code when two objects start or stop touching: pick up a coin, take damage, play a sound.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

## React to a hit

{% tabs %}
{% tab title="Unity" %}
Use Unity's messages, with a mark above them. This player picks up coins, and loses health when something hits it hard:

```csharp
public class Collector : SimulatedIdentity
{
    public int coins, health = 100;

    [On<Events.Touched2D>]
    void OnTriggerEnter2D(Collider2D other)
    {
        if (!other.CompareTag("Coin")) return;
        coins += 1;
        Destroy(other.gameObject);
    }

    [On<Events.Touched2D>]
    void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.relativeVelocity.magnitude > 8)
            health -= 10;
    }
}
```

| It runs when | Message | Mark |
|---|---|---|
| A touch starts | `OnCollisionEnter2D`, `OnTriggerEnter2D` | `[On<Events.Touched2D>]` |
| A touch continues | `OnCollisionStay2D`, `OnTriggerStay2D` | `[On<Events.Touched2D>]` |
| A touch ends | `OnCollisionExit2D`, `OnTriggerExit2D` | `[On<Events.Parted2D>]` |

**Don't forget the mark.** Without it, the message never runs for objects of the match.
{% endtab %}
{% tab title="Godot" %}
Attach this script to an `Area2D`. When a `Jumper` enters it, the pickup disappears:

{% code title="pickup.gd" %}
```gdscript
class_name Pickup
extends SimulatedArea2D

var taken := false


#@on(body_entered)
func _entered(body: Node2D) -> void:
	if body is Jumper and not taken:
		taken = true
		queue_free()
```
{% endcode %}

`Jumper` is the class from the [overview](README.md#make-it-jump). For the end of a touch, use `#@on(body_exited)`. Rigid bodies and areas have both signals.
{% endtab %}
{% tab title="Godot C#" %}
Attach this script to an `Area2D`. When a `Jumper` enters it, the pickup disappears:

{% code title="Pickup.cs" %}
```csharp
public partial class Pickup : SimulatedArea2D
{
    public bool Taken;

    [On<Events.Touched2D>]
    void OnTouched(Events.Touched2D t)
    {
        if (Taken || t.Other is not Jumper) return;
        Taken = true;
        QueueFree();
    }
}
```
{% endcode %}

`Jumper` is the class from the [overview](README.md#make-it-jump). Rigid bodies and areas get these events:

| It runs when | Mark | What it has |
|---|---|---|
| A touch starts | `[On<Events.Touched2D>]` | `Other`, and `Trigger`, which is true for an area |
| A touch ends | `[On<Events.Parted2D>]` | `Other`, `Trigger` |
| Two bodies meet faster than 100 pixels per second | `[On<Events.Hit2D>]` | `Other`, `Point`, `Normal`, `Speed` |
{% endtab %}
{% tab title="Three.js" %}
This player counts the triggers it enters, and loses health when something hits it hard:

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

| It runs when | Event | What it has |
|---|---|---|
| A touch starts | `Physics2D.Touched` | `other`, `part`, `otherPart`, `trigger` |
| A touch ends | `Physics2D.Parted` | `other`, `part`, `otherPart`, `trigger` |
| Two bodies meet fast | `Physics2D.Hit` | `other`, `part`, `otherPart`, `point`, `normal`, `speed` |

`other` is the entity it touched. `part` and `otherPart` are the colliders.
{% endtab %}
{% endtabs %}

## Play a sound

{% tabs %}
{% tab title="Unity" %}
Take the event itself, and add `Local` to the mark. The method then runs only on this machine, and can't change the match:

```csharp
public class Bell : SimulatedIdentity
{
    public AudioSource clang;

    [On<Events.Touched2D>, Local]
    void Ring(Events.Touched2D touch) => clang.Play();
}
```

A local method can only read its own object. For a sound that depends on how hard the hit was, keep the speed in a field in the simulated message, and use it in a [view](../../simulated-code/views.md).
{% endtab %}
{% tab title="Godot" %}
Add `@local` to the mark. The function then runs only on this machine, and can't change the match:

{% code title="bell.gd" %}
```gdscript
class_name Bell
extends SimulatedRigidBody2D

@onready var _clang: AudioStreamPlayer2D = $Clang


#@on(body_entered) @local
func _ring(_body: Node2D) -> void:
	_clang.play()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Add `Local` to the mark. The method then runs only on this machine, and can't change the match:

{% code title="Bell.cs" %}
```csharp
public partial class Bell : SimulatedRigidBody2D
{
    [Export] public AudioStreamPlayer2D Clang;

    [On<Events.Touched2D>, Local]
    void Ring(Events.Touched2D t) => Clang.Play();
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Add `@local` to the mark. The method then runs only on this machine, and can't change the match:

```ts
import { local, on, Physics2D, Simulated } from "@purrnet/cheetah";

export class Bell extends Simulated {
    @on(Physics2D.Touched) @local ring(e: Physics2D.Touched) {
        new Audio("/clang.mp3").play();
    }
}
```
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **Both objects get the message,** once for each pair of colliders. A body with two colliders that lands on the floor gets `OnCollisionEnter2D` twice.
* **A script on a child object** gets the messages of the collider on that child, for example for feet or a hitbox.
* **To get the other body,** write `collision.gameObject.GetComponent<PurrRigidbody2D>()`. It is `null` for the ground.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **An `Area2D` without a script** is part of the match only if an exported field of a simulated script points to it.
* **The Remote tree shows Monitoring and Monitorable off** on a simulated area. The match does that work instead.
{% endtab %}
{% tab title="Three.js" %}
* **A trigger** is a collider with `trigger: true`. Bodies pass through it.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity" %}
* [More about collisions](touches/details.md): one method for every touch, and what a `Collision2D` has.
{% endtab %}
{% endtabs %}

* [Raycasts and queries](queries.md): check whether a body is touching the ground right now.
* [Layers](layers.md): choose what can touch at all.
* [Show the match on screen](../../simulated-code/views.md): sounds, sparks and score.
