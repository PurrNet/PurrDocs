---
description: Choose which 3D colliders meet with layers and masks, change a body's layer as the game runs, and turn a collider off or into a trigger from code.
---

# Layers

Layers decide what meets what. Each collider is on a layer and meets the layers it is set to meet, and a query meets
the layers its mask has. Your code can move a body to another layer as the game runs: a ghost that walks through the
living, a dead enemy that falls through the floor.

## A body that changes layer

{% tabs %}
{% tab title="Unity" %}
When the ghost's health runs out, it moves to the "Ghost" layer, which passes the living by if your Layer Collision
Matrix says so:

```csharp
public class Ghost : SimulatedIdentity
{
    public int health = 3;

    [Simulate]
    void Die()
    {
        if (health <= 0)
            gameObject.layer = LayerMask.NameToLayer("Ghost"); // passes the living by, if the matrix says so
    }
}
```
{% endtab %}
{% tab title="Godot" %}
When the ghost's health runs out, it moves to layer 2 and stops meeting layer 1, so it falls through whatever is
there:

{% code title="ghost.gd" %}
```gdscript
class_name Ghost
extends SimulatedRigidBody3D

var health := 3


func _ready() -> void:
	Simulated.on(tick, _die)


func _die(_delta: float) -> void:
	if health <= 0:
		collision_layer = 2
		set_collision_mask_value(1, false)   # falls through what is on layer 1
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
When the ghost's health runs out, it moves to layer 2 and stops meeting layer 1, so it falls through whatever is
there:

{% code title="Ghost.cs" %}
```csharp
public partial class Ghost : SimulatedRigidBody3D
{
    public int Health = 3;

    [Simulate]
    void Die()
    {
        if (Health <= 0)
        {
            CollisionLayer = 2;
            SetCollisionMaskValue(1, false);   // falls through what is on layer 1
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Layers are set on the body. Here the floor is on layer 1 and meets layers 1 and 4, so a spirit on layer 2 falls
through it:

```ts
import { defineEntity, Physics3D, Vec3 } from "@purrnet/cheetah";

// The floor meets layers 1 and 4 (mask 5): a body on layer 2 falls through it
export const Ground = defineEntity({
    body: new Physics3D.Body({ type: "static", layer: 1, mask: 5 }),
    box: new Physics3D.BoxCollider({ size: new Vec3(60, 1, 60) }),
});

export const Spirit = defineEntity({
    body: new Physics3D.Body({ layer: 2, mask: 2 }),
    box: new Physics3D.BoxCollider(),
});
```
{% endtab %}
{% endtabs %}

## How layers meet

{% tabs %}
{% tab title="Unity" %}
Each collider is on its object's **Layer**, and meets what the **Layer Collision Matrix** (Project Settings > Physics)
has its layer meet, as in Unity. purr reads both when it builds the game. In simulated code a layer is its number and
a mask is its bits:

```csharp
public class Swimmer : SimulatedIdentity
{
    public LayerMask ground; // set in the Inspector
    public bool grounded, swimming;

    [Simulate]
    void Look()
    {
        grounded = Physics.Raycast(transform.position, Vector3.down, out RaycastHit hit, 1.1f, ground);
        if (grounded && hit.collider.gameObject.layer == LayerMask.NameToLayer("Water"))
            swimming = true;
    }
}
```

**Taken:**

- A `LayerMask` field (what the Inspector sets is what the match starts with), local or parameter, and `mask.value`.
- `LayerMask.NameToLayer("Water")` and `LayerMask.GetMask("Ground", "Water")`, with each name written in the call or
  kept in a `const string`.
- `gameObject.layer` read, of this object and of another (`other.gameObject.layer`, `hit.collider.gameObject.layer`).
- `Physics.GetIgnoreLayerCollision(a, b)`, which reads the project's matrix.

### Setting `gameObject.layer`

Setting `gameObject.layer`, of this object or another, in a statement of its own, moves the object and every collider
on it to that layer. From then on it meets what the layer's row of the matrix meets, in 3D and in 2D. A layer outside
0 to 31 changes nothing, where Unity's gives an error.

When does it take effect? The object's own colliders are on the new layer from the step of the tick that sets it, so
a query after that step meets them there and one before it doesn't. A second collider of a kind on the object follows
from that step or the next. A 2D object that was on Default, whose row meets every layer, is on its new layer from the
next tick's step.

The GameObject Unity shows is put on that layer too, in the frame the tick is shown, so a camera's culling mask,
Unity's own queries and plain C# all read the layer the code gave it.

A layer name is looked up in your project's **Tags and Layers** when the game is built, so it costs nothing while the
game runs. A name your project doesn't have is -1 and no bit, as in Unity, and the build warns about it.

**Refused, each with what to write instead:**

| You wrote | Write instead |
|---|---|
| `gameObject.layer += 1`, or a set inside another expression (PCS0533) | Set it whole, in a statement of its own: `gameObject.layer = LayerMask.NameToLayer("Ghost");` |
| `LayerMask.NameToLayer(name)` or `GetMask(name)` with a name worked out while the game runs (PCS0538) | Write the name in the call, or make it a `const string`. For a layer the Inspector chooses, use a `LayerMask` field |
| `LayerMask.GetMask(names)` with an array (PCS0533) | Write each name in the call: `LayerMask.GetMask("Ground", "Water")` |
| `LayerMask.LayerToName` (PCS0533) | Compare numbers: `layer == LayerMask.NameToLayer("Enemy")` |
| `Physics.IgnoreLayerCollision` (PCS0533) | Set it in the Layer Collision Matrix (Project Settings > Physics) |
| **Include Layers**, **Exclude Layers** and **Layer Override Priority** on a `PurrRigidbody` or a `Collider` (PCS0533) | Put the object on a layer that meets what it should |
{% endtab %}
{% tab title="Godot / Godot C#" %}
A body is on its **Collision Layer** and meets by its **Collision Mask**, as in Godot: two bodies meet where either
one's mask has the other's layer. An area meets by its own mask.

A body's own code reads and sets its layers:

- `collision_layer` and `collision_mask`, with `=` or `|=` and a number written there;
- `set_collision_layer_value(n, on)` and `set_collision_mask_value(n, on)`, with `n` and `on` written there;
- `get_collision_layer_value(n)`.

In C# these are `CollisionLayer`, `CollisionMask`, `SetCollisionLayerValue` and the others. The change takes effect in
the next step. Any other way of setting them is refused (PGD0090).
{% endtab %}
{% tab title="Three.js" %}
A body's `layer` is its bits, and its `mask` is the layers it meets (`-1`, the default, meets every layer). Two bodies
meet where each one's mask has the other's layer. A query's `mask` says which layers it meets.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
### Area query limits

In both 2D and 3D, check a single bit with `GetCollisionLayerValue(3)` or `GetCollisionMaskValue(3)`.

For reliable one-sided contacts after a layer change, make the change in a method on the concrete body. Other nodes
can call that method.

If your queries only need solids, leave `CollideWithAreas` at its default. Writing that option in a game with a
zero-mask Area, or with Area masks that change at runtime, can force an approximate filter for the whole game. A
solid may then miss a contact requested only by the other solid, or meet an unintended body. If you also need Area
queries, use fixed nonzero Area masks where possible, and test contacts before and after each layer change.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Turning a collider off

An object's own code can turn its collider off and on, or make it a trigger:

- **`GetComponent<Collider>().enabled`**, of your object's own collider, set in a statement of its own, turns it off
  and on. This works with `GetComponent<BoxCollider>()` and the other kinds too, through `gameObject` or `transform`,
  or through a field your class keeps it in. While it is off, nothing meets it and no query finds it. When it is on
  again, it meets what its object's layer meets. It changes in the step of the tick that sets it.
- `collider.enabled` read, of any collider (`hit.collider.enabled`), says whether it is on.
- **`isTrigger`** of your own collider, read or set, makes it a trigger or solid again from that tick's step. What
  rests on it falls through, and `[On<Events.Touched>] OnTriggerEnter` and `[On<Events.Parted>] OnTriggerExit` hear
  what comes in and goes out.

```csharp
public class Trapdoor : SimulatedIdentity
{
    public bool opened, gone;
    Collider door;
    void Awake() { door = GetComponent<Collider>(); } // kept: every use of `door` is your object's own collider

    [Simulate]
    void Drop()
    {
        if (opened)
            door.isTrigger = true; // what stands on the trapdoor falls through
        if (gone)
            door.enabled = false;
    }
}
```

A field counts as your own collider where every line that gives it a value gives it `GetComponent<...>()` of your own
object. A field the Inspector shows (`public`, `[SerializeField]`) counts only where `Awake` or `Start` gives it so, in
a statement of its own, since the Inspector might give it another object's collider.

Off is kept separate from the layer: a layer set while the collider is off leaves it off, and when it is on again it
is on the new layer. A collider that is off in the Inspector, on an object whose class turns its collider on and off,
is in the match, off, so code can turn it on.

### One kind of collider per switchable object

The match turns off every collider of a kind on the object's own body at once, and makes them triggers at once. So
**an object whose class turns its collider off, makes it a trigger, or asks whether it is one, has one kind of
collider on it.** A `BoxCollider` and a `SphereCollider` on it are an error when the game is built, at that object.
The error tells you to keep on it the collider its code turns off, and to put the others on a child object, where
each is a part of the body with a switch of its own. A second collider of the same kind is fine: it is a part of its
own, which stays on.

### Good to know

- **An off collider still weighs.** While a collider is off, or a trigger from code, its shape still counts in its
  body's mass, and the body's center of mass stays where the shapes put it. Unity takes an off collider and a trigger
  out of both. (A `PurrRigidbody`'s mass is yours either way.)
- A non-convex `MeshCollider` is never made a trigger, as in Unity.

**Refused (PCS0533), each with what to write instead:**

- Another object's collider set (`hit.collider.enabled = false`, `other.isTrigger = true`), or another's `isTrigger`
  read, as the build can't tell which objects it may be. Do it in a method of that object's own class, which other
  code can call (`door.Open()`), or tell triggers apart by their layer.
- A field the Inspector may fill with another object's collider: keep it out of the Inspector, or give it
  `GetComponent` in `Awake`.
- A set inside another expression, or `&=`: set it whole, `GetComponent<Collider>().enabled = false;`.
{% endtab %}
{% endtabs %}

## Next

- [Queries and raycasts](queries.md) to use masks in your queries.
- [Collisions and triggers](touches.md) to hear what a trigger lets in.
- [2D layers](../physics-2d/layers.md) if your game is 2D.
