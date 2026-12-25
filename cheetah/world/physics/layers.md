---
description: Choose which 3D colliders meet, move a body to another layer as the game runs, and turn a collider off from code.
---

# Layers

Layers decide which bodies collide and which pass through each other. You can also change a body's layer as the game runs. For example, a ghost can walk through the living.

A *mask* is a set of layers. Raycasts and other [queries](queries.md) use one to choose what they look at.

## Choose what collides

{% tabs %}
{% tab title="Unity" %}
1. Set each object's **Layer** at the top of the Inspector.
2. In **Project Settings > Physics**, tick which layers meet in the **Layer Collision Matrix**.

The match uses both, as Unity does. purr reads them when it builds the game.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In the Inspector, set these on each body:

* **Collision Layer:** the layers it is on.
* **Collision Mask:** the layers it looks for.

As in Godot, two bodies meet where either one's mask has the other's layer. An area uses only its own mask.
{% endtab %}
{% tab title="Three.js" %}
Set `layer` and `mask` on the body. Here a spirit on layer 2 falls through the floor:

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

* `layer` is the layers the body is on, as bits.
* `mask` is the layers it meets, as bits. The default, `-1`, meets every layer.
* Two bodies meet where **each** one's mask has the other's layer.
{% endtab %}
{% tab title="Unreal" %}
Use Unreal's own collision settings. Collision Presets work as they are.

* **The layer** is a component's **Object Type**.
* **What it meets** is its **Collision Responses**.

Two bodies stop each other where each blocks the other's type. Your project's own object and trace channels work too, the first 16 of them.

A component set to **Query Only** never stops a body, whatever it answers.

## Change a layer during the match

Call the Purr Body in simulated code. When this ghost's health runs out, it passes the living by:

{% code title="Ghost.h" %}
```cpp
UCLASS()
class AGhost : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY() int32 Health = 3;

	SIMULATE() void Die()
	{
		if (Health <= 0)
			Body->SetCollisionResponseToChannel(ECC_Pawn, ECR_Ignore);   // passes the living by
	}
};
```
{% endcode %}

* `SetCollisionResponseToChannel`, `SetCollisionResponseToAllChannels` and `SetCollisionObjectType` change every collision component of the Actor.
* The responses are `ECR_Block`, `ECR_Overlap` and `ECR_Ignore`.

## Turn a collider off

Call `SetCollisionEnabled` on a collision component that your class has in a `UPROPERTY`:

{% code title="Vault.h" %}
```cpp
#include "Components/BoxComponent.h"

UCLASS()
class AVault : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UBoxComponent> Door;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UStaticMeshComponent> Grate;
	UPROPERTY() bool bLocked = true;

	SIMULATE() void Watch()
	{
		Door->SetCollisionEnabled(bLocked ? ECollisionEnabled::QueryAndPhysics : ECollisionEnabled::NoCollision);
	}
};

UCLASS()
class AAlarm : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) TObjectPtr<AVault> Vault;
	UPROPERTY() bool bRings = false;

	SIMULATE() void Listen()
	{
		if (bRings && Vault && !Vault->Grate->IsCollisionEnabled())
			Vault->Grate->SetCollisionEnabled(ECollisionEnabled::QueryAndPhysics);   // another Actor's
	}
};
```
{% endcode %}

| Setting | What it does |
|---|---|
| `NoCollision` | Nothing meets it, and no trace finds it |
| `QueryOnly` | Stops nothing. Traces and overlaps still find it |
| `PhysicsOnly` | Stops bodies. No trace finds it |
| `QueryAndPhysics` | Does both |

It changes in the physics step of the tick that sets it. In a Blueprint, use the component's **Set Collision Enabled** node.

A component that is off weighs nothing while another one of the Actor is solid. To keep the Actor's mass, set the Purr Body's **Mass**.

To turn the whole Actor off, write `SetActorEnableCollision(false)`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Change a layer during the match

Set `gameObject.layer` in simulated code. When this ghost's health runs out, it moves to the "Ghost" layer:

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

From then on, the object and every collider on it meet what the new layer's row of the matrix meets. This works for your own object and for another one, in 3D and in 2D.

Set the layer in a statement of its own, not inside a larger expression.

## Use a mask in a query

Add a `LayerMask` field, set it in the Inspector, and pass it to the query:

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

You can also make a mask from names, with `LayerMask.GetMask("Ground", "Water")`.
{% endtab %}
{% tab title="Godot" %}
## Change a layer during the match

Set the body's layers from its own simulated code. When this ghost's health runs out, it moves to layer 2 and stops meeting layer 1:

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

The body's own code can use:

* `collision_layer` and `collision_mask`, with `=` or `|=`
* `set_collision_layer_value(n, on)` and `set_collision_mask_value(n, on)`
* `get_collision_layer_value(n)`

Write the numbers and `on` directly in the code, as above. Any other way of setting them gives an error (PGD0090). The change takes effect in the next physics step.
{% endtab %}
{% tab title="Godot C#" %}
## Change a layer during the match

Set the body's layers from its own simulated code. When this ghost's health runs out, it moves to layer 2 and stops meeting layer 1:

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

The body's own code can use:

* `CollisionLayer` and `CollisionMask`, with `=` or `|=`
* `SetCollisionLayerValue(n, on)` and `SetCollisionMaskValue(n, on)`
* `GetCollisionLayerValue(n)` and `GetCollisionMaskValue(n)`, to check a single layer

Write the numbers and `on` directly in the code, as above. Any other way of setting them gives an error (PGC0003). The change takes effect in the next physics step.

### Area query limits

These apply in both 2D and 3D:

* **Change a layer in the body's own class.** For one-sided contacts to be reliable, make the change in a method on the concrete body. Other nodes can call that method.
* **If your queries only need solids, don't write `CollideWithAreas`.** Some games have an Area with a zero mask, or Area masks that change at runtime. There, writing it can force an approximate filter for the whole game. A solid may then miss a contact that only the other solid asks for, or meet a body it shouldn't.
* **If you need Area queries,** use fixed Area masks that aren't zero where you can. Test contacts before and after each layer change.
{% endtab %}
{% tab title="Three.js" %}
## Use a mask in a query

Pass `mask` to a query to choose which layers it meets, such as `Physics3D.raycast(from, to, { mask: 1 })`. See [Raycasts and queries](queries.md).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Turn a collider off

An object's own code can turn its collider off and on, or make it a trigger:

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

* **`door.enabled = false`** turns the collider off. Nothing meets it and no query finds it. Set it to `true` to turn it on again.
* **`door.isTrigger = true`** makes it a trigger. What rests on it falls through, and `[On<Events.Touched>] OnTriggerEnter` and `[On<Events.Parted>] OnTriggerExit` hear what comes in and goes out. Set it to `false` to make it solid again.

Both take effect in the physics step of the tick that sets them. Write each in a statement of its own. `GetComponent<BoxCollider>()` and the other kinds work too, and so do `gameObject` and `transform`.

**Give the object one kind of collider.** Suppose your code switches a collider. A `BoxCollider` and a `SphereCollider` on that object then give an error when the game is built. Keep the one your code switches, and put the others on a child object. Each is then a part of the body with its own switch. This rule also applies if your code only reads `isTrigger`.

## Details

### Layers in code

These work in simulated code, where a layer is its number and a mask is its bits:

* A `LayerMask` field, local or parameter, and `mask.value`. The match starts with what the Inspector sets.
* `LayerMask.NameToLayer("Water")` and `LayerMask.GetMask("Ground", "Water")`. Write each name in the call, or keep it in a `const string`.
* `gameObject.layer` of any object, such as `other.gameObject.layer` or `hit.collider.gameObject.layer`.
* `Physics.GetIgnoreLayerCollision(a, b)`, which reads the project's matrix.

Layer names are looked up in **Tags and Layers** when the game is built, so they cost nothing while it runs. A name your project doesn't have is -1 and no bit, as in Unity. The build warns about it.

### When a layer change takes effect

* **The object's own colliders** change in the physics step of the tick that sets the layer. A query before that step still finds them on the old layer.
* **A second collider of the same kind** changes in that step or the next.
* **A 2D object that was on Default,** whose row meets every layer, changes in the next tick's step.
* **The GameObject Unity shows** changes in the frame that shows the tick. A camera's culling mask, Unity's own queries and plain C# then see the new layer.
* **A layer outside 0 to 31** changes nothing. Unity gives an error.

### Colliders that are off

* **You can read `collider.enabled` of any collider,** such as `hit.collider.enabled`.
* **A second collider of the same kind on the object stays on.** It is a part of its own.
* **Off is separate from the layer.** If you set a layer while the collider is off, it stays off. When it is on again, it is on the new layer.
* **A collider can start off.** If it is off in the Inspector and the object's class turns it on and off, it is in the match, off. Code can turn it on.
* **An off collider still weighs.** Its shape still counts in the body's mass and center of mass. The same is true of a trigger made from code. Unity takes both out. A `PurrRigidbody`'s mass is what you set, either way.
* **A non-convex `MeshCollider` can't become a trigger,** as in Unity.
* **A field counts as your own collider** if every line that sets it uses `GetComponent<...>()` of your own object. For a `public` or `[SerializeField]` field, that line must be in `Awake` or `Start`, in a statement of its own.

## If you get an error

### Layers

| You wrote | Write instead |
|---|---|
| `gameObject.layer += 1`, or a set inside another expression (PCS0533) | Set it whole, in a statement of its own: `gameObject.layer = LayerMask.NameToLayer("Ghost");` |
| `LayerMask.NameToLayer(name)` or `GetMask(name)` with a name worked out while the game runs (PCS0538) | Write the name in the call, or make it a `const string`. For a layer the Inspector chooses, use a `LayerMask` field |
| `LayerMask.GetMask(names)` with an array (PCS0533) | Write each name in the call: `LayerMask.GetMask("Ground", "Water")` |
| `LayerMask.LayerToName` (PCS0533) | Compare numbers: `layer == LayerMask.NameToLayer("Enemy")` |
| `Physics.IgnoreLayerCollision` (PCS0533) | Set it in the Layer Collision Matrix (Project Settings > Physics) |
| **Include Layers**, **Exclude Layers** or **Layer Override Priority** on a `PurrRigidbody` or a `Collider` (PCS0533) | Put the object on a layer that meets what it should |

### Turning a collider off (PCS0533)

| You wrote | Write instead |
|---|---|
| Another object's collider set: `hit.collider.enabled = false`, `other.isTrigger = true` | A method of that object's own class, which other code can call: `door.Open()` |
| Another object's `isTrigger` read | Tell triggers apart by their layer |
| A field the Inspector may fill with another object's collider | Keep it out of the Inspector, or give it `GetComponent` in `Awake` |
| A set inside another expression, or `&=` | Set it whole: `GetComponent<Collider>().enabled = false;` |
{% endtab %}
{% endtabs %}

## Next

* [Raycasts and queries](queries.md): use masks in your queries.
* [Collisions and triggers](touches.md): hear what a trigger lets in.
* [2D layers](../physics-2d/layers.md): if your game is 2D.
