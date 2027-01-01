---
description: Choose which 2D objects collide with each other, and change it while the game runs.
---

# Layers

Layers choose what collides with what. For example, players can walk through each other, but not through walls.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Set the object's **Layer**, and choose which layers collide in **Project Settings > Physics 2D > Layer Collision Matrix**. Your game uses both as they are.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Set the body's **Collision Layer** and **Collision Mask** in the Inspector. Your game uses both as they are.
{% endtab %}
{% tab title="Three.js" %}
Set the `layer` and `mask` of the body. Each bit is a layer, and two bodies collide if each one's mask has the other's layer:

```ts
import { defineEntity, Physics2D } from "@purrnet/cheetah";

export const Ghost = defineEntity({
    body: new Physics2D.Body({ layer: 2, mask: 1 }),   // only hits layer 1
    circle: new Physics2D.CircleCollider({ radius: 0.5 }),
});
```
{% endtab %}
{% endtabs %}

## Change the layer while the game runs

{% tabs %}
{% tab title="Unity" %}
Set `gameObject.layer` in simulated code. This player walks through whatever the Ghost layer doesn't collide with, for as long as G is held:

```csharp
public class Ghost : SimulatedIdentity
{
    [Simulate]
    void Fade()
    {
        if (Input.GetKey(KeyCode.G))
            gameObject.layer = LayerMask.NameToLayer("Ghost");
        else
            gameObject.layer = LayerMask.NameToLayer("Player");
    }
}
```

## Let two things pass through each other

| Between | Write |
|---|---|
| Two objects | `Physics2D.IgnoreCollision(colliderA, colliderB)` |
| Two layers | `Physics2D.IgnoreLayerCollision(layerA, layerB)` |

To let them collide again, pass `false` as the last argument. This bullet never hits the player who fired it:

```csharp
public class Bullet : SimulatedIdentity
{
    public void FiredBy(GameObject shooter)
    {
        var mine = GetComponent<Collider2D>();
        Physics2D.IgnoreCollision(mine, shooter.GetComponent<Collider2D>());
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Set the layer or the mask in simulated code. This player walks through whatever is on layer 2, for as long as the action is held:

{% code title="ghost.gd" %}
```gdscript
class_name Ghost
extends SimulatedCharacterBody2D


#@simulate
func _fade(_delta: float) -> void:
	if Input.is_action_pressed("ui_select"):
		set_collision_mask_value(2, false)
	else:
		set_collision_mask_value(2, true)
```
{% endcode %}

You can set `collision_layer` and `collision_mask` too.
{% endtab %}
{% tab title="Godot C#" %}
Set the layer or the mask in simulated code. This player walks through whatever is on layer 2, for as long as the action is held:

{% code title="Ghost.cs" %}
```csharp
public partial class Ghost : SimulatedCharacterBody2D
{
    [Simulate]
    void Fade()
    {
        if (Input.IsActionPressed("ui_select"))
            SetCollisionMaskValue(2, false);
        else
            SetCollisionMaskValue(2, true);
    }
}
```
{% endcode %}

You can set `CollisionLayer` and `CollisionMask` too.
{% endtab %}
{% tab title="Three.js" %}
Set `body.layer` or `body.mask` in simulated code. This player walks through whatever is on layer 2, for as long as the key is held:

```ts
import { Physics2D, simulate, Simulated } from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Fader extends Simulated {
    @simulate fade(body: Physics2D.Body, controls: Controls) {
        body.mask = controls.ghost ? 1 : 1 | 2;
    }
}
```

To let only two bodies pass through each other, call `Physics2D.ignoreCollision(a, b)`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Good to know

* **`IgnoreCollision` covers all colliders of both objects.** In Unity it covers only the two you name. To ignore one collider alone, put it on a child object without a `PurrRigidbody2D`.
* **Queries still find an ignored collider,** as in Unity. Use a layer mask to leave it out.
* **Write layer names in the call,** as in `LayerMask.NameToLayer("Ghost")`. A name in a variable gives an error. For a layer you choose in the Inspector, use a `LayerMask` field.
{% endtab %}
{% endtabs %}

## Next

* [Raycasts and queries](queries.md): look at some layers only.
* [One-way platforms](one-way-platforms.md): let bodies through from below.
