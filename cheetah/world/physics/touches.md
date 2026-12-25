---
description: Run code when two 3D colliders start or stop touching, such as picking up a coin or taking damage in a crash.
---

# Collisions and triggers

Run code when two colliders start or stop touching: pick up a coin, take damage from a crash, open a door.

A **trigger** is a collider that bodies pass through. A **solid** collider stops them. You can hear both.

## React to a touch

{% tabs %}
{% tab title="Unity" %}
This wallet counts the coins it touches and loses health when something hits it hard:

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

* `[On<Events.Touched>]` is needed on each message. Without it, the message never runs for the match's touches.
* `OnTriggerEnter` runs when a trigger is involved. Tick **Is Trigger** on the coin's collider.
* `OnCollisionEnter` runs when two solid colliders meet. `relativeVelocity` tells you how fast.
{% endtab %}
{% tab title="Godot" %}
When a `Crate` enters this coin's area, the coin kicks it upward and disappears:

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

* `SimulatedArea3D` is an area that is part of the match. Bodies pass through it.
* `Simulated.on(body_entered, _entered)` runs `_entered` when a body comes in.
* `Crate` is the class from the [physics overview](README.md#push-it-from-code).
{% endtab %}
{% tab title="Godot C#" %}
When something enters this coin's area, the coin disappears. If it was a `Crate`, the coin also kicks it upward:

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

* `SimulatedArea3D` is an area that is part of the match. Bodies pass through it.
* `[On<Events.Touched>]` runs the method when something comes in. `t.Other` is what came in.
* `Crate` is the class from the [physics overview](README.md#push-it-from-code).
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

* `Physics3D.Touched` is sent when two colliders start touching. `e.trigger` is true if one is a trigger.
* `Physics3D.Hit` is sent when two bodies meet fast. `e.speed` tells you how fast.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Wallet.h" %}
```cpp
UCLASS()
class ACoin : public ASimulatedActor
{
	GENERATED_BODY()
};

UCLASS()
class AWallet : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Coins = 0;
	UPROPERTY() int32 Health = 100;

	ON(Touched) void Collect(const FTouched& Touch)
	{
		if (Cast<ACoin>(Touch.Other))
			Coins += 1;
	}

	ON(Hit) void Bump(const FHit& Hit)
	{
		if (Hit.Speed > 800)
			Health -= 10;
	}
};
```
{% endcode %}

* `Touch.Other` is the Actor it touched. It is null for scenery, or for an Actor that is gone.
* `Touch.bSensor` is true where one of the two is a trigger.
* `ON(Hit)` runs for two bodies that meet faster than 1 m a second. It also gives `ImpactPoint`, `ImpactNormal` and `Speed`, in centimeters a second.

In a Blueprint, use **On Touched (Simulated)** and **On Hit (Simulated)**.
{% endtab %}
{% endtabs %}

This code is *simulated*: it runs on every machine as part of the match, so it can change the match.

## Know when a touch ends

{% tabs %}
{% tab title="Unity" %}
Use the message you know from Unity, with the right mark:

| Message | Mark |
|---|---|
| `OnCollisionEnter`, `OnTriggerEnter` | `[On<Events.Touched>]` |
| `OnCollisionStay`, `OnTriggerStay` | `[On<Events.Touched>]` |
| `OnCollisionExit`, `OnTriggerExit` | `[On<Events.Parted>]` |

2D messages, such as `OnCollisionEnter2D`, work the same way for 2D bodies. See [2D collisions and triggers](../physics-2d/touches.md).
{% endtab %}
{% tab title="Godot" %}
Connect the `body_exited(body)` signal with `Simulated.on` in `_ready`. It is sent when a body stops touching, or leaves the area.

Both signals work on a `SimulatedRigidBody3D` and on a `SimulatedArea3D`.
{% endtab %}
{% tab title="Godot C#" %}
Mark a method with `[On<Events.Parted>]`. It runs when a contact or an area overlap ends.
{% endtab %}
{% tab title="Three.js" %}
Mark a method with `@on(Physics3D.Parted)`. It runs when two colliders stop touching.
{% endtab %}
{% tab title="Unreal" %}
Mark a method with `ON(Parted)`. It takes a `const FParted&`, with the same `Other` and `bSensor`. In a Blueprint, use **On Parted (Simulated)**.
{% endtab %}
{% endtabs %}

## Play a sound when things touch

A sound or a spark is not part of the match. Put it in a *local* handler, which runs only on this machine and can't change the match. See [Showing the match on screen](../../simulated-code/views.md).

{% tabs %}
{% tab title="Unity" %}
Add `Local` to the mark:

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

Here you use Unity's own objects, such as an `AudioSource`. `t.other` is `null` where this machine shows nothing for the object, so check it first.

The method can only read its own object. If the sound depends on how hard the touch was, store that in a field in the simulated handler. Then show it from a `[View]` method.
{% endtab %}
{% tab title="Godot" %}
Connect the function with `Simulated.local(<signal>, fn)` in `_ready`. `Simulated.verified` also connects a handler that only shows the touch.
{% endtab %}
{% tab title="Godot C#" %}
Mark the method `[On<Events.Touched>, Local]`. In a local handler you can check Godot's own types, such as `t.Other is StaticBody3D`. The same test in simulated code gives an error (PCS0130).
{% endtab %}
{% tab title="Three.js" %}
Mark the method `@on(Physics3D.Touched) @local`.
{% endtab %}
{% tab title="Unreal" %}
Add `Local` to the mark, and make the method a `UFUNCTION()`: `ON(Touched, Local) UFUNCTION()`. It runs on this machine only.

## If you hear no touch

* **Two triggers don't sense each other.** One of the two has to block something.
* **A component that also blocks** needs **Generate Overlap Events** on to hear what it overlaps.
* **Unreal's own Begin Overlap and Event Hit** run on this machine only. Use the simulated events for the match.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## The touch as an event

You can also hear touches in a method with any name, through three events:

* `Events.Touched`: two colliders start touching, solid or trigger.
* `Events.Parted`: they stop touching.
* `Events.Hit`: two bodies meet fast.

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

| Member | What it is |
|---|---|
| `t.other` | The `GameObject` touched. You can compare it with a `public GameObject target` field: `t.other == target` |
| `t.collider` | The other collider |
| `t.thisCollider` | Your collider |
| `t.contacts` | The pair's `ContactPoint`s, as in a `Collision` |

## Details

### Who hears a message

* **A collision** goes to both bodies' objects.
* **A trigger touch** goes to the trigger's object, to the object of what came in, and to the trigger's `PurrRigidbody`'s object. If what came in has a `PurrRigidbody`, that body's object hears it.
* **Once per pair of colliders.** A body made of two colliders hears `OnCollisionEnter` twice when it lands on the floor.
* **The `PurrRigidbody`'s object hears a touch before its child does** (see [differences](differences.md)).

**Scripts on a child object** hear only triggers. A sword's hitbox or a ground sensor on a child hears its own trigger's messages. An `OnCollisionEnter` on a child, or an `OnTriggerEnter` on a solid child, never runs, in Unity or here. The build warns about it. You can do one of these:

* Hear it on the `PurrRigidbody`'s object. `collision.GetContact(0).thisCollider` tells you which collider touched.
* Make the child's collider a trigger.

### What a message gives you

* **A trigger's `Collider other`** stands for the object of the collider that came in: `other.GetComponent<Wallet>()`, `other.CompareTag("Player")`, `other.transform.position`.
* **A `Collision`** has:
  * the other object: `gameObject`, `transform`, `collider`
  * your collider: `thisCollider`
  * how hard they met: `relativeVelocity`, `impulse`
  * the contacts: `contacts`, `contactCount`, `GetContact(i)` and `foreach (ContactPoint contact in collision)`, as in Unity 6000.0
* **A `ContactPoint`** has `point`, `normal`, `separation`, `impulse`, `thisCollider` and `otherCollider`.

You can pass a `Collision` to a method of your own.

### Local handlers

* **A local handler runs once**, when this machine predicts the tick. If the server's run doesn't find the touch, the sound isn't taken back. To wait for the server, write `OnTouchedLocal([Verified] Events.Touched t)`.
* **`t.collider` and `t.thisCollider` are Unity's own `Collider`s there.** You get the first of its kind on the object. If the touch was on a second one, such as a second `BoxCollider`, you get that. Each is null where the object has more than one it could be.
* **For the end of a touch,** use `[On<Events.Parted>, Local]`.

## If you get an error

| You wrote | Write instead |
|---|---|
| A message with no mark (warning PCS0909) | Add the mark. The quick fix does it for you. Unity's own physics doesn't move a simulated object, so it never sends the message |
| `OnCollisionStay` or `OnTriggerStay` marked `, Local` (PCS0519) | Keep the state in a field from the simulated Stay handler, and show it in a `[View]` method |
| A message with a different parameter than Unity's (PCS0519) | `OnCollisionEnter(Collision collision)`, `OnTriggerEnter(Collider other)` |
| `collision.rigidbody`, `collision.body` (PCS0533) | `collision.gameObject.GetComponent<PurrRigidbody>()` |
| `collision.thisRigidbody` and its velocities (PCS0533) | `GetComponent<PurrRigidbody>()` |
| `collision.GetContacts(array)` (PCS0533) | `collision.contacts`, or `collision.GetContact(i)` up to `collision.contactCount` |
| `new Collision()` (PCS0533) | Remove it. The physics gives your message its `Collision` |
| In an `[On<Events.Touched>, Local]` method: `relativeVelocity`, `impulse`, the contacts, or another object's components, tag or place (PCS0533) | Read them in the simulated handler, keep what you show in a field, and show it in a `[View]` method. A local handler runs later, in this machine's frame, when the match has moved on |
| A broken joint's `j.joint` in a local handler (PCS0533) | The same: read it in the simulated handler |
{% endtab %}
{% tab title="Godot" %}
## Know when a character touches a wall

A character that walks into a wall sends no contact. A `SimulatedCharacterBody3D` is kinematic and a wall is static, and at least one body must be dynamic.

* **To check for a wall,** call `is_on_wall()` after `move_and_slide()`.
* **To find which wall,** use `get_slide_collision(i).get_collider()`.
* **To detect a character at a doorway,** put a `SimulatedArea3D` in front of the wall. Listen for `body_entered` and `body_exited` on the area.

## Take damage from a fast crash

There is no signal for a fast hit. Measure the speed yourself, for example for a skiff that rams a wall:

1. Save the skiff's velocity in simulated code, before the physics step.
2. In `body_entered`, check that the other body is a wall.
3. Use the saved speed for the damage. By then, the physics may already have slowed the skiff.

For two moving bodies, subtract one saved velocity from the other. The length of the result is their relative speed. This measures speed, not the collision impulse.

## Details

* **Layers:** an `Area3D` meets a body where the area's own mask has the body's layer. Its **Monitorable** isn't read.
* **An area needs a script.** An `Area3D` with no script isn't in the match, since nothing would hear it.
* **Connect the signals on the rigid body.** For a ball that hits an animatable gate, connect them on the ball.
* **A freed body still leaves the area, as `null`.** If a crate calls `queue_free()` while inside, `body_exited` runs with `body == null`. Then `body is Crate` is false. To count what is inside, lower the count before you check the type. A crate that leaves normally still matches `body is Crate`.
* **2D can't read the mass.** The coin above uses the crate's `mass` to scale the impulse. In [2D](../physics-2d/README.md), the Inspector's **Mass** affects physics but simulated GDScript can't read it. Use a tuned impulse there instead.
{% endtab %}
{% tab title="Godot C#" %}
## Know when a character touches a wall

A character that walks into a wall sends no contact. A `SimulatedCharacterBody3D` is kinematic and a wall is static, and a solid contact needs at least one dynamic body. `MoveAndSlide()` can also stop the character just short of the wall.

* **To know when it starts or stops pushing a wall,** compare `IsOnWall()` with the previous result after each move.
* **To find which colliders it met,** loop over `GetSlideCollisionCount()` and read `GetSlideCollision(i).GetCollider()`.
* **To detect a character at an entrance, even standing still,** put a `SimulatedArea3D` in front of the wall so the character overlaps it. The character can hear both events with `Trigger` set, even though neither object is dynamic.

## Details

* **Area or solid?** `t.Trigger` tells an area contact from a solid one. A solid contact alone doesn't tell you whether the other body is static.
* **What touched?** `t.Other` can be a floor baked from a `StaticBody3D` with no script. In simulated code, test for a simulated script, such as `t.Other is Crate`. Test for Godot's own types only in a [local handler](../../simulated-code/views.md#hear-an-event-on-this-machine).
* **Layers:** an `Area3D` meets a body where the area's own mask has the body's layer. Its **Monitorable** isn't read.
* **An area needs a script.** An `Area3D` with no script isn't in the match, since nothing would hear it.
* **The other node can be gone.** In `[On<Events.Parted>, Local]` and `[On<Events.Parted>, Local, Verified]`, check `p.Other` for `null` first. For example, a projectile may call `QueueFree()` inside an area, and the area can still hear `Parted` afterward.
{% endtab %}
{% tab title="Three.js" %}
## Hear touches for every entity of a kind

Make the handler `static` and take a part as a parameter: `static hit(e: Physics3D.Touched, crate: CrateState)`. It hears the touches of every entity that has that part.

## Details

`Physics3D.Touched` and `Physics3D.Parted` give you:

* `other`: the entity touched, or `null`
* `part` and `otherPart`: the colliders, where a body has several
* `trigger`: whether a trigger was involved

`Physics3D.Hit` gives you `other`, `point`, `normal` and `speed`. It is sent when two bodies meet faster than `Physics3D.hitSpeed`, 1 m/s by default.
{% endtab %}
{% endtabs %}

## Next

* [Layers](layers.md): choose which colliders touch at all.
* [Raycasts and queries](queries.md): ask what is near instead of waiting for a touch.
* [Differences from your engine](differences.md): exactly when touch messages arrive.
