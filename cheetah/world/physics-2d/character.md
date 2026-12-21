---
description: Walk a 2D platformer character with the match's character body, with floors, walls, slopes and moving platforms.
---

# Characters

A character is a body your code walks, rather than one that forces push around. It slides along walls, stands on
floors, rides moving platforms, and tells you whether it is on the ground. This is what you use for a platformer hero
that should move exactly as its input says.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal yet: work on it hasn't started.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Unity has no 2D character controller component. Build your character from a `PurrRigidbody2D` instead: set its
`linearVelocity` from input ([Pushing and moving bodies](moving-bodies.md)), check the ground with `IsTouchingLayers`
or a `ContactFilter2D`, and use `Cast` for a kinematic controller, as Unity's own 2D tutorials do. Both are on
[Queries and raycasts](queries.md#asking-what-touches).
{% endtab %}
{% tab title="Godot / Godot C#" %}
## A platformer character

Extend `SimulatedCharacterBody2D`, set `velocity` and call `move_and_slide()`, just as Godot's platformer template does:

{% code title="platformer.gd" %}
```gdscript
class_name Platformer
extends SimulatedCharacterBody2D


func _ready() -> void:
	Simulated.on(tick, _move)


func _move(delta: float) -> void:
	if not is_on_floor():
		velocity.y += 980.0 * delta
	if Input.is_action_just_pressed("ui_accept") and is_on_floor():
		velocity.y = -400.0
	velocity.x = Input.get_axis("ui_left", "ui_right") * 300.0
	move_and_slide()
```
{% endcode %}

{% code title="Walker2D.cs" %}
```csharp
public partial class Walker2D : SimulatedCharacterBody2D
{
    public float Speed = 300f;
    public bool OnGround;

    [Simulate]
    void Step()
    {
        var vel = Velocity;
        if (!IsOnFloor()) vel.Y += 980f * Match.DeltaTime;
        vel.X = Speed;
        Velocity = vel;
        MoveAndSlide();
        OnGround = IsOnFloor();
    }
}
```
{% endcode %}

## How it moves

It moves as a 3D character does ([Characters](../physics/character.md)):

- Its one rectangle, circle or capsule is cast along `velocity * delta` and slid along what it met, up to **Max
  Slides** times.
- What it met is a floor, a wall or a ceiling, judged by **Floor Max Angle** against **Up Direction**.
- It is put back down on a floor within **Floor Snap Length**.
- It is carried by what it stands on, and keeps that speed as it jumps off (`get_platform_velocity()`).
- It pushes the bodies it walks into.

`is_on_floor()`, `is_on_wall()`, `is_on_ceiling()` and their `_only` forms, `get_floor_normal()`, `get_wall_normal()`,
`get_slide_collision_count()`, `get_slide_collision(i)`, `get_last_slide_collision()` (a `KinematicCollision2D`),
`get_real_velocity()`, `get_last_motion()` and `move_and_collide(motion)` work as in Godot, and so does **Floating**
motion mode.

A platform is a `SimulatedAnimatableBody2D` that its own tick moves, as in
[3D](../physics/character.md#moving-platforms-and-pushing-crates).

## What is refused

These are refused (PGD0093):

- A collision's `get_collider_velocity`, `get_depth`, shapes and ids, and `move_and_collide`'s later arguments.
- `move_and_slide()` and the others called on another class.
- A character whose shape isn't one rectangle, circle or capsule.

**Platform On Leave** and the platforms' **Floor** and **Wall Layers** are Godot's defaults, whatever the node says.

## Good to know

A character keeps a pixel from what it stands on and walks into, and a character that starts touching something is
moved a pixel up first. See [Where it differs from your engine](differences.md#where-it-behaves-differently-from-godot).
{% endtab %}
{% endtabs %}

## Next

- [One-way platforms](one-way-platforms.md) to jump up through.
- [Hitting what a player saw](hitting-what-a-player-saw.md) to make characters fair targets.
