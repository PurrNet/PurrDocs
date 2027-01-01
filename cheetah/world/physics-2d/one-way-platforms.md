---
description: Make 2D platforms that bodies jump up through and then stand on.
---

# One-way platforms

A one-way platform lets a body jump up through it, and holds the body once it lands on top.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% tab title="Three.js" %}
Cheetah has no one-way platforms for the web. You can come close with [layers](layers.md): leave the platform's layer out of the character's `mask` while it moves up.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Make a one-way platform

Set it up as in any Unity project:

1. Add a `PlatformEffector2D` to the platform.
2. Tick **Used By Effector** on its collider.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Make a one-way platform

Tick **One Way Collision** on the platform's `CollisionShape2D` or `CollisionPolygon2D`, or on a tile's polygon in the TileSet. The shape is solid from its top, and bodies pass through it from below and from the sides.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Drop down through it

Give the player a second layer that doesn't collide with platforms in the **Layer Collision Matrix**, and switch to it while S is held. Only this player drops, and everyone else keeps standing:

```csharp
public class Dropper : SimulatedIdentity
{
    [Simulate]
    void Drop()
    {
        if (Input.GetKey(KeyCode.S))
            gameObject.layer = LayerMask.NameToLayer("Dropping");
        else
            gameObject.layer = LayerMask.NameToLayer("Player");
    }
}
```

## Change a platform while the game runs

Your code can read and set every setting of the effector. This gate drops everyone who stands on it when it opens:

```csharp
public class Gate : SimulatedIdentity
{
    PlatformEffector2D effector;

    void Awake() => effector = GetComponent<PlatformEffector2D>();

    public void Open() => effector.rotationalOffset = 180;
    public void Close() => effector.rotationalOffset = 0;
}
```

To change another object's effector, use a field: `public PlatformEffector2D platform;`.
{% endtab %}
{% tab title="Godot" %}
## Drop down through it

Put only your one-way platforms on layer 2. Take that layer out of the character's mask while down is held. Only this player drops, and everyone else keeps standing:

{% code title="dropper.gd" %}
```gdscript
class_name Dropper
extends SimulatedCharacterBody2D


#@simulate
func _drop(_delta: float) -> void:
	if Input.is_action_pressed("ui_down"):
		set_collision_mask_value(2, false)
	else:
		set_collision_mask_value(2, true)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
## Drop down through it

Put only your one-way platforms on layer 2. Take that layer out of the character's mask while down is held. Only this player drops, and everyone else keeps standing:

{% code title="Dropper.cs" %}
```csharp
public partial class Dropper : SimulatedCharacterBody2D
{
    [Simulate]
    void Drop()
    {
        if (Input.IsActionPressed("ui_down"))
            SetCollisionMaskValue(2, false);
        else
            SetCollisionMaskValue(2, true);
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
## Good to know

* **A body that stops inside the platform falls back down.**
* **The platform can move and turn.** Its one-way side turns with it.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* **You get one message, on landing.** Unity also sends `OnCollisionEnter2D` for a body that passes up through the platform. Cheetah doesn't.
* **A tilted body can fall through at a platform's corner,** if it touches outside the **Surface Arc**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **One Way Collision Margin does nothing.**
{% endtab %}
{% endtabs %}

## Next

* [Characters](character.md): make the character that jumps on these platforms.
* [Layers](layers.md): choose what collides with what.
