---
description: Make a 2D platformer character that walks, jumps, slides along walls and rides moving platforms.
---

# Characters

Make a platformer hero that moves exactly as its input says. Your code walks a character, where forces push other
bodies around.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
2D physics isn't available in Unreal. Make a 2D game with 3D bodies held in a plane:

* Set **Project Settings > Physics > Default Degrees of Freedom**, or a Purr Body's **Plane**.
* The collision of Paper2D sprites works with it.

Start with [Physics in Unreal](../../unreal/physics.md).
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Make a platformer character

Unity has no 2D character controller component. Build the character from a `PurrRigidbody2D`:

1. **Move it:** set its `linearVelocity` from input ([Push and move bodies](moving-bodies.md)).
2. **Check the ground:** use `IsTouchingLayers` or a `ContactFilter2D`
   ([Check for ground](queries.md#check-what-a-body-touches)).

If you prefer a kinematic controller, one that only your code moves, use `Cast` as Unity's own 2D tutorials do
([Cast a body's own shape](queries.md#cast-a-bodys-own-shape)).
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Make a platformer character

Extend `SimulatedCharacterBody2D`. Set its velocity, then call `move_and_slide()` (`MoveAndSlide()` in C#), as in Godot's
platformer template.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
{% code title="platformer.gd" %}
```gdscript
class_name Platformer
extends SimulatedCharacterBody2D


func _ready() -> void:
	Simulated.on(tick, _move)


func _move(delta: float) -> void:
	if not is_on_floor():
		velocity += get_gravity() * delta
	if Input.is_action_just_pressed("ui_accept") and is_on_floor():
		velocity.y = -400.0
	velocity.x = Input.get_axis("ui_left", "ui_right") * 300.0
	move_and_slide()
```
{% endcode %}

`Simulated.on(tick, _move)` runs `_move` once every *tick*, a fixed step of the match's time.
{% endtab %}
{% tab title="Godot C#" %}
This one walks to the right by itself. To steer it, set `vel.X` from input.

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
        if (!IsOnFloor()) vel += GetGravity() * Match.DeltaTime;
        vel.X = Speed;
        Velocity = vel;
        MoveAndSlide();
        OnGround = IsOnFloor();
    }
}
```
{% endcode %}

`[Simulate]` runs `Step` once every *tick*, a fixed step of the match's time.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Make a moving platform

Use a `SimulatedAnimatableBody2D` and move it in its own tick, as in
[3D](../physics/character.md#moving-platforms-and-pushing-crates). A character standing on it is carried along. When the
character jumps off, it keeps the platform's speed (`get_platform_velocity()`).

## How it moves

It moves as a [3D character](../physics/character.md) does:

- It moves along `velocity * delta` and slides along what it meets, up to **Max Slides** times.
- **Floor Max Angle** and **Up Direction** decide whether it met a floor, a wall or a ceiling.
- It is put back down on a floor that is within **Floor Snap Length**.
- It pushes the bodies it walks into.

## What you can use

These work as in Godot:

- **What it touches:** `is_on_floor()`, `is_on_wall()`, `is_on_ceiling()` and their `_only` forms, `get_floor_normal()`,
  `get_wall_normal()`.
- **What it hit:** `get_slide_collision_count()`, `get_slide_collision(i)` and `get_last_slide_collision()`, which gives
  a `KinematicCollision2D`.
- **How it moved:** `get_real_velocity()`, `get_last_motion()`.
- **Moving without sliding:** `move_and_collide(motion)`.
- **Floating** motion mode.

## Limits

- The character's shape must be one rectangle, circle or capsule.
- It keeps one pixel away from what it stands on and walks into. If it starts out touching something, it is first moved
  up a pixel.
- **Platform On Leave** and the platforms' **Floor** and **Wall Layers** always have Godot's defaults, whatever the node
  says.

[Differences from your engine](differences.md#differences-from-godot) has the rest.

## If you get an error

These give an error (PGD0093):

- Another shape than one rectangle, circle or capsule.
- `move_and_slide()` and the other character functions, called on another class.
- A collision's `get_collider_velocity`, `get_depth`, shapes and ids.
- The later arguments of `move_and_collide`. Pass only the motion.
{% endtab %}
{% tab title="Three.js" %}
This section has no 2D character for Three.js. Move a [body](moving-bodies.md) from input, and check the ground with
[a short ray](queries.md).
{% endtab %}
{% endtabs %}

## Next

- [One-way platforms](one-way-platforms.md) to jump up through.
- [Raycasts and queries](queries.md) to check what is around the character.
- [Lag compensation](hitting-what-a-player-saw.md) to make characters fair targets.
