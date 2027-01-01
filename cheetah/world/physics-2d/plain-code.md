---
description: Read a 2D body's speed or place from a HUD, a camera or another script that isn't simulated.
---

# Physics outside simulated code

A HUD or a camera can show what the match's bodies do. It can read them, but it can't change them. Change bodies in [simulated code](moving-bodies.md).

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

## Show a body's speed

{% tabs %}
{% tab title="Unity" %}
Read the `PurrRigidbody2D` from any script:

```csharp
public class Speedometer : MonoBehaviour
{
    public PurrRigidbody2D car;
    public Text label;

    void Update() =>
        label.text = $"{car.linearVelocity.magnitude:0} m/s";
}
```

| On | You can read |
|---|---|
| `PurrRigidbody2D` | `position`, `rotation`, `linearVelocity`, `angularVelocity`, `bodyType`, `simulated`, `gravityScale`, the dampings, `IsSleeping()`, `IsAwake()` |
| A 2D joint | `reactionForce`, `reactionTorque`, `jointAngle`, `jointSpeed`, `jointTranslation`, `jointLinearSpeed` |

If a plain script sets one of these, nothing changes, and the Console tells you what to write instead.

## Use Unity's own physics

Unity's own 2D physics keeps running. A Unity `Rigidbody2D` is good for things that only this player sees, such as debris. It lands on the level, and passes through the bodies of the match.

To let it hit those bodies too, or to use `Physics2D.Raycast` in `Update`, set **Physics Mirror** on the runner:

| Physics Mirror | What Unity's physics sees | Cost |
|---|---|---|
| **Off** (the default) | Only the level | None |
| **When Asked** | Everything | Only in a frame with a query |
| **Every Frame** | Everything | In every frame where something moved |

## Good to know

* **`OnCollisionEnter2D` in a plain script** runs only when a Unity `Rigidbody2D` touches the object. For touches of the match, use the marked messages in [Collisions and triggers](touches.md).
* **With the mirror on, the match's bodies are static to Unity.** Debris that rests on one isn't carried along.
{% endtab %}
{% tab title="Godot" %}
Copy the value into a field in simulated code:

{% code title="car.gd" %}
```gdscript
class_name Car
extends SimulatedRigidBody2D

var speed := 0.0


#@simulate
func _measure(_delta: float) -> void:
	speed = linear_velocity.length()
```
{% endcode %}

Then read the field in the HUD:

{% code title="speedometer.gd" %}
```gdscript
extends Label

@export var car: Car


func _process(_delta: float) -> void:
	text = "%d px/s" % car.speed
```
{% endcode %}

Don't read `linear_velocity`, `velocity` or `is_on_floor()` in the HUD itself. Godot answers there, not the match, so a moving ball can report a speed of zero.
{% endtab %}
{% tab title="Godot C#" %}
Copy the value into a field in simulated code:

{% code title="Car.cs" %}
```csharp
public partial class Car : SimulatedRigidBody2D
{
    public float Speed;

    [Simulate]
    void Measure() => Speed = LinearVelocity.Length();
}
```
{% endcode %}

Then read the field in the HUD:

{% code title="Speedometer.cs" %}
```csharp
public partial class Speedometer : Label
{
    [Export] public Car Car;

    public override void _Process(double delta) =>
        Text = $"{Car.Speed:0} px/s";
}
```
{% endcode %}

Don't read `LinearVelocity`, `Velocity` or `IsOnFloor()` in the HUD itself. Godot answers there, not the match, so a moving ball can report a speed of zero.
{% endtab %}
{% tab title="Three.js" %}
Your renderer already moves each model with its body. For a speed on a HUD, or anything else that only this machine shows, use a [view](../../simulated-code/views.md).
{% endtab %}
{% endtabs %}

## Next

* [Show the match on screen](../../simulated-code/views.md): everything that only this machine shows.
* [Differences from your engine](differences.md): where the match behaves differently.
