---
description: Walk a 3D character with the match's character controller, with slopes, steps, ground checks, moving platforms and pushing.
---

# Characters

A character is a capsule (or a similar simple shape) that your code walks, rather than one that forces push around.
It climbs ground up to a slope limit and steps up to a step height, slides along what it meets, and tells you whether
it is standing on the ground. It can also block a dynamic body.

This is what you use for players and NPCs that should move exactly as their input says, not tumble like a crate.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Characters are only partly available in Unreal so far. Walking, steps, slopes, jumping, falling, crouching and
platforms that move work, through a component with Unreal's names. Pushing isn't built yet, and the names may still
change.
{% endhint %}
{% endtab %}
{% endtabs %}

## A walking, jumping character

{% tabs %}
{% tab title="Unity" %}
The owner's input walks the character and makes it jump; gravity is added by hand, as in Unity's own tutorials:

```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 6, jump = 5, gravity = -20;
    CharacterController controller;
    float fall;
    [On<Events.EarlySpawned>] void OnEarlySpawned() { controller = GetComponent<CharacterController>(); }
    [Simulate, With(typeof(Owner))]
    void OnTick()
    {
        if (controller.isGrounded && fall < 0) fall = -2;
        var move = new Vector3(Input.GetAxisRaw("Horizontal"), 0, Input.GetAxisRaw("Vertical"));
        controller.Move(move * speed * Match.deltaTime);
        if (Input.GetButtonDown("Jump") && controller.isGrounded) fall = jump;
        fall += gravity * Match.deltaTime;
        controller.Move(Vector3.up * fall * Match.deltaTime);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="hero.gd" %}
```gdscript
class_name Hero
extends SimulatedCharacterBody3D

var speed := 5.0
var jump_speed := 6.0


func _ready() -> void:
	Simulated.on(tick, _step)


func _step(delta: float) -> void:
	velocity.x = Input.get_axis("ui_left", "ui_right") * speed
	if is_on_floor():
		if Input.is_action_just_pressed("ui_accept"):
			velocity.y = jump_speed
	else:
		velocity.y -= 9.8 * delta
	move_and_slide()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Hero.cs" %}
```csharp
public partial class Hero : SimulatedCharacterBody3D
{
    public float Speed = 5f;
    public float JumpSpeed = 6f;
    public bool WantsToJump;

    [Simulate]
    void Step()
    {
        var vel = Velocity;
        vel.X = Speed;
        if (IsOnFloor())
        {
            if (WantsToJump) vel.Y = JumpSpeed;
        }
        else
        {
            vel.Y -= 9.8f * Match.DeltaTime;
        }
        Velocity = vel;
        MoveAndSlide();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
The controller takes the place of a body on the entity:

```ts
import { defineEntity, Match, Physics3D, simulate, Simulated, Vec3, type f32 } from "@purrnet/cheetah";

export class HeroState extends Simulated {
    speed: f32 = 5;
    fall: f32 = 0;
    grounded = false;

    @simulate step(controller: Physics3D.CharacterController) {
        const dt = Match.deltaTime;
        if (controller.isGrounded && this.fall < 0) this.fall = -2;
        this.fall += -20 * dt;
        controller.move(new Vec3(this.speed * dt, this.fall * dt, 0));
        this.grounded = controller.isGrounded;
    }
}

export const Hero = defineEntity({
    state: HeroState,
    controller: new Physics3D.CharacterController({ radius: 0.4, height: 1.8, slopeLimit: 45, stepOffset: 0.35 }),
});
```
{% endtab %}
{% endtabs %}

## How the character moves

{% tabs %}
{% tab title="Unity" %}
A `CharacterController` on your object belongs to the match, with the Inspector's Height, Radius, Center, Slope Limit,
Step Offset, Skin Width and Min Move Distance. Your code moves it as Unity's tutorials do (above). The package's
`PurrCharacterController` is the same, with a **Rewind** toggle ([Hitting what a player
saw](hitting-what-a-player-saw.md)).

- `Move` moves it at the call: the next line reads the new `transform.position` and `isGrounded`.
- It climbs ground up to Slope Limit and steps up to Step Offset, slides along what it meets, and stays Skin Width
  from what it touches.
- `SimpleMove`, `velocity`, `collisionFlags` and the settings are read and set as in Unity.
- When it is off (`enabled = false`, or unticked in the Inspector), a `Move` doesn't move it and everything passes
  through it. `detectCollisions = false` lets bodies through, while its own moves still meet them.
- A body that comes at it is stopped by it, and none pushes it.
- It passes through triggers, which hear it come and go.
- A `PurrRigidbody` on the same object is left out, with a warning: the controller moves the object.
- **Make Simulated** ports a script that moves one.

**Refused (PCS0533):**

- Another object's controller (`other.GetComponent<CharacterController>().Move(...)`): move it in a method of that
  object's own class, which other code can call.
- `enableOverlapRecovery` (it is always on).
- `new CharacterController()`: put one on the object in the Inspector.
- A Collider's other members through it (`attachedRigidbody`, `bounds`, `ClosestPoint`).
{% endtab %}
{% tab title="Godot / Godot C#" %}
Extend `SimulatedCharacterBody3D`, set `velocity` and call `move_and_slide()` (in C#, `Velocity` and `MoveAndSlide()`),
as in Godot.

Its one shape (a box, sphere or capsule) is cast along `velocity * delta`, stopped where it meets what its mask has,
and slid along what it met, up to **Max Slides** times. What it met is a floor, a wall or a ceiling, judged by **Floor
Max Angle** against **Up Direction**. A floor doesn't slide it down (**Stop On Slope**), and while it stood on a floor
and isn't going up, it is put back down on it within **Floor Snap Length**. It pushes the bodies it walks into.

{% hint style="warning" %}
The call computes the slide and contacts immediately, but the physics step applies the movement later in the tick. So
reading `position` (`Position` in C#) just after the call still gives the starting point. Assigning a respawn position
then leaves the slide pending, so a falling character can end up below the spawn point. For a stationary respawn, set
the position and clear velocity before calling `move_and_slide()` (`MoveAndSlide()` in C#).
{% endhint %}

What you can read after a move:

- `is_on_floor()`, `is_on_wall()`, `is_on_ceiling()` and their `_only` forms, `get_floor_normal()` and
  `get_wall_normal()` read what its last move left.
- What it stands on takes it along (a body code moves or turns, or one with a speed), and it keeps that speed as it
  jumps or walks off. `get_platform_velocity()` is that speed.
- `get_slide_collision_count()`, `get_slide_collision(i)` and `get_last_slide_collision()` give what its move met, as a
  `KinematicCollision3D` with `get_normal()`, `get_position()`, `get_collider()`, `get_travel()`, `get_remainder()` and
  `get_angle(up)`. `get_real_velocity()` and `get_last_motion()` work too.
- `move_and_collide(motion)` moves it once along `motion` and gives what stopped it, or `null`.
- In **Floating** motion mode, everything it meets is a wall: nothing is a floor or a ceiling, nothing snaps it or
  takes it along, and it doesn't slide along what it meets more squarely than **Wall Min Slide Angle**.

`move_and_slide()` and the others called on another class, or a character whose shape isn't one box, sphere or
capsule, are refused (PGD0093; PGC0003 in C#).
{% endtab %}
{% tab title="Three.js" %}
Put a `Physics3D.CharacterController` on the entity in place of a body. It is a kinematic capsule.

- Its `radius`, `height`, `offset`, `slopeLimit` (degrees), `stepOffset`, `skinWidth`, `minMoveDistance`, `enabled` and
  `detectCollisions` are set in `defineEntity`, and read and set in simulated code.
- `controller.move(motion)` moves it by `motion` meters at the call, and returns its collision flags (1 sides, 2 above,
  4 below).
- `simpleMove(speed)` moves it at `speed` meters per second with gravity, and returns whether it is on the ground.
- `isGrounded`, `velocity` and `collisionFlags` read what its last move left.
- When it is off (`enabled` false), a move does nothing and nothing meets it. `detectCollisions` false lets bodies
  through, while its own moves still meet them.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
## Moving platforms and pushing crates

### Platforms that carry

A platform is a `SimulatedAnimatableBody3D` (or `2D`) that its own tick moves. A character standing on it rides along,
and its `get_platform_velocity()` is the platform's speed. This one moves back and forth along x:

{% code title="platform.gd" %}
```gdscript
class_name Platform
extends SimulatedAnimatableBody3D

@export var speed := 2.0
@export var distance := 6.0
var travelled := 0.0
var direction := 1.0


func _ready() -> void:
	Simulated.on(tick, _move)


func _move(delta: float) -> void:
	position += Vector3(direction * speed * delta, 0.0, 0.0)
	travelled += speed * delta
	if travelled >= distance:
		travelled = 0.0
		direction = -direction
```
{% endcode %}

{% code title="Platform.cs" %}
```csharp
public partial class Platform : SimulatedAnimatableBody3D
{
    [Export] public float Speed = 2f;
    [Export] public float Distance = 6f;
    public float Travelled;
    public float Direction = 1f;

    [Simulate]
    void Move()
    {
        Position += new Vector3(Direction * Speed * Match.DeltaTime, 0f, 0f);
        Travelled += Speed * Match.DeltaTime;
        if (Travelled >= Distance)
        {
            Travelled = 0f;
            Direction = -Direction;
        }
    }
}
```
{% endcode %}

A moving or turning 3D platform carries loose rigid bodies by friction. Set **Physics Material Override** on the deck
and the crate. With friction 1 on both, the crate accelerates with the deck. With friction 0 on either, the deck can
slide underneath it. For a loose crate, a scriptless `RigidBody3D` with a `CollisionShape3D` is enough.

The build copies **Friction** and **Bounce** from the override. Without one, Box3D uses friction 0.6 and bounce 0.
Box3D combines friction by taking the square root of the product, and uses the larger bounce. Godot's **Rough** and
**Absorbent** flags have no effect in the match.

To check determinism, compare the same crate at the same tick across peers or replays. Two crates on identical decks
can tip differently after a reversal. To compare scripted and scriptless decks, keep the crate's position and scene
order fixed between runs and change only the deck script.

### Pushing crates

A crate is a rigid body with a collision shape (the `Crate` on the [physics overview](README.md#a-crate-that-jumps);
one with no script is in the match too). A character pushes the bodies it walks into, as hard as it moves: a heavier
crate gives way less. For a stronger shove, push what it slid into:

{% code title="pusher.gd" %}
```gdscript
class_name Pusher
extends SimulatedCharacterBody3D

@export var speed := 5.0
@export var shove := 3.0


func _ready() -> void:
	Simulated.on(tick, _walk)


func _walk(delta: float) -> void:
	var input := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	velocity.x = input.x * speed
	velocity.z = input.y * speed
	if not is_on_floor():
		velocity.y -= 9.8 * delta
	move_and_slide()
	for i in range(get_slide_collision_count()):
		var hit := get_slide_collision(i)
		if hit.get_collider() is Crate:
			(hit.get_collider() as Crate).apply_central_impulse(-hit.get_normal() * shove)
```
{% endcode %}

{% code title="Pusher.cs" %}
```csharp
public partial class Pusher : SimulatedCharacterBody3D
{
    [Export] public float Speed = 5f;
    [Export] public float Shove = 3f;

    [Simulate, With(typeof(Owner))]
    void Walk()
    {
        Vector2 input = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down");
        var vel = Velocity;
        vel.X = input.X * Speed;
        vel.Z = input.Y * Speed;
        if (!IsOnFloor()) vel.Y -= 9.8f * Match.DeltaTime;
        Velocity = vel;
        MoveAndSlide();
        for (int i = 0; i < GetSlideCollisionCount(); i++)
        {
            var hit = GetSlideCollision(i);
            if (hit.GetCollider() is Crate crate)
                crate.ApplyCentralImpulse(-hit.GetNormal() * Shove);
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unity" %}
## Moving platforms

A moving platform is a kinematic `PurrRigidbody` sent with `MovePosition`, as in Unity: what rides it goes along, and
what is in its way is pushed. See [A body sent to a place](moving-bodies.md#a-body-sent-to-a-place).
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
A character's moves meet the world as the last physics step left it, so the order walkers are moved in changes
nothing. A `Move` in the match's very first tick meets nothing. These and the measured differences from PhysX's
controller are listed on [Where it differs from your engine](differences.md).
{% endtab %}
{% tab title="Godot / Godot C#" %}
Start a character clear of the floor, check spawn points when a player joins, and leave riders room to move aside.
The details are on [Where it differs from your engine](differences.md#where-it-behaves-differently-from-godot).
{% endtab %}
{% endtabs %}

## Next

- [Hitting what a player saw](hitting-what-a-player-saw.md) to make characters fair targets.
- [Input](../input/README.md) for reading the owner's input in simulated code.
