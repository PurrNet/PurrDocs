---
description: Make a 2D platformer character that walks, jumps and rides moving platforms.
---

# Characters

Make a platformer character that walks and jumps from its owner's input.

{% tabs %}
{% tab title="Unreal" %}
Cheetah has no 2D physics in Unreal. [Use 3D bodies that stay in a plane](README.md) instead.
{% endtab %}
{% endtabs %}

## Walk and jump

{% tabs %}
{% tab title="Unity" %}
Give the character a `PurrRigidbody2D` with **Freeze Rotation** on, a collider, and this script:

```csharp
public class Platformer : SimulatedIdentity
{
    public LayerMask ground;
    public float speed = 5, jump = 7;
    PurrRigidbody2D rb;

    void Awake() => rb = GetComponent<PurrRigidbody2D>();

    [Simulate]
    void Move()
    {
        var velocity = rb.linearVelocity;
        velocity.x = Input.GetAxisRaw("Horizontal") * speed;

        if (Input.GetKeyDown(KeyCode.Space) && rb.IsTouchingLayers(ground))
            velocity.y = jump;

        rb.linearVelocity = velocity;
    }
}
```

`ground` is the layer mask of what the character can jump from.
{% endtab %}
{% tab title="Godot" %}
Attach this script to a `CharacterBody2D`. It is Godot's platformer template, marked as simulated:

{% code title="platformer.gd" %}
```gdscript
class_name Platformer
extends SimulatedCharacterBody2D


#@simulate
func _move(delta: float) -> void:
	if not is_on_floor():
		velocity += get_gravity() * delta
	if Input.is_action_just_pressed("ui_accept") and is_on_floor():
		velocity.y = -400.0
	velocity.x = Input.get_axis("ui_left", "ui_right") * 300.0
	move_and_slide()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Attach this script to a `CharacterBody2D`. It is Godot's platformer template, marked as simulated:

{% code title="Platformer.cs" %}
```csharp
public partial class Platformer : SimulatedCharacterBody2D
{
    [Simulate]
    void Move()
    {
        var vel = Velocity;
        if (!IsOnFloor())
            vel += GetGravity() * Match.DeltaTime;
        if (Input.IsActionJustPressed("ui_accept") && IsOnFloor())
            vel.Y = -400f;
        vel.X = Input.GetAxis("ui_left", "ui_right") * 300f;
        Velocity = vel;
        MoveAndSlide();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Use a body that can't turn over, and check the ground with a short ray:

{% code title="player.ts" %}
```ts
import {
    defineEntity, Physics2D, simulate, Simulated, Vec2,
} from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Platformer extends Simulated {
    @simulate move(body: Physics2D.Body, controls: Controls) {
        const from = body.position;
        const to = from.add(new Vec2(0, -0.6));
        const ground = Physics2D.raycast(from, to, { ignore: this });

        let y = body.velocity.y;
        if (controls.jump && ground !== null) y = 7;
        body.velocity = new Vec2(controls.move.x * 5, y);
    }
}

export const Player = defineEntity({
    body: new Physics2D.Body({ fixedRotation: true }),
    box: new Physics2D.BoxCollider({ size: new Vec2(0.8, 1) }),
    state: Platformer,
});
```
{% endcode %}

`Controls` is your [input class](../input/README.md).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## Push what it walks into

As in Godot, a character stops at a crate and doesn't move it. To push it, add this after `move_and_slide()`. `Crate` is your crate's class, a `SimulatedRigidBody2D`:

```gdscript
	for i in range(get_slide_collision_count()):
		var hit := get_slide_collision(i)
		if hit.get_collider() is Crate:
			var crate := hit.get_collider() as Crate
			crate.apply_central_impulse(-hit.get_normal() * 20.0)
```
{% endtab %}
{% tab title="Godot C#" %}
## Push what it walks into

As in Godot, a character stops at a crate and doesn't move it. To push it, add this after `MoveAndSlide()`. `Crate` is your crate's class, a `SimulatedRigidBody2D`:

```csharp
for (int i = 0; i < GetSlideCollisionCount(); i++)
{
    var hit = GetSlideCollision(i);
    if (hit.GetCollider() is Crate crate)
        crate.ApplyCentralImpulse(-hit.GetNormal() * 20f);
}
```
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **Can it jump off walls too?** `IsTouchingLayers` counts every touch. Use a [contact filter](queries/details.md#filter-by-angle-layer-or-trigger) to count only what is below.
* **Does it stick to walls?** Give its collider a Physics Material 2D without friction, as in any Unity game.
* **Cheetah has no 2D character controller,** and neither does Unity. For a kinematic one, move the body yourself and [cast its collider](queries/details.md#cast-your-own-collider) to find what is in the way.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Moving platforms carry the character.** Use a [platform that your code moves](moving-bodies.md#move-a-body-yourself). **Platform On Leave** decides whether a jump keeps its speed.
* **The shape must be one** rectangle, circle or capsule.
* **It keeps one pixel away** from floors and walls.
* **Some settings do nothing:** **Constant Speed**, **Block On Wall**, **Slide On Ceiling**, **Wall Min Slide Angle** outside Floating mode, and the platforms' **Floor Layers** and **Wall Layers**.
* **`move_and_collide()` and `test_move()` work too,** without the margin and recovery arguments. A collision has no `get_depth()` or `get_collider_velocity()`.
{% endtab %}
{% tab title="Three.js" %}
* **Cheetah has no 2D character controller for the web.** In [3D](../physics/character.md) there is one.
{% endtab %}
{% endtabs %}

## Next

* [One-way platforms](one-way-platforms.md): jump up through a platform.
* [Raycasts and queries](queries.md): find what is around the character.
* [Input](../input/README.md): read keys, gamepads and touch.
