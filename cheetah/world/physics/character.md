---
description: Make a player or NPC that walks, jumps, climbs slopes and steps, and rides moving platforms in 3D.
---

# Characters

Make a player or an NPC that moves exactly as its input says, and doesn't tumble like a crate.

A character is a capsule, or a similar simple shape, that your code walks. It climbs slopes and steps, slides along walls, and knows when it stands on the ground.

## Make a character that walks

{% tabs %}
{% tab title="Unity" %}
Add Unity's `CharacterController` and this script to your player. It walks and jumps with its owner's input. The *owner* is the player whose input moves the object.

```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 6, jump = 5, gravity = -20;
    CharacterController controller;
    float fall;
    [On<Events.EarlySpawned>] void OnEarlySpawned() { controller = GetComponent<CharacterController>(); }
    [Simulate]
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

* `[Simulate]` runs `OnTick` once every *tick*, a fixed step of the match's time.
* `controller.Move` moves the character by a distance, so the speed is multiplied by `Match.deltaTime`, the length of a tick.
* You add gravity yourself: `fall` grows each tick, and starts again when the character is on the ground.

The controller uses the Inspector's Height, Radius, Center, Slope Limit, Step Offset, Skin Width and Min Move Distance. To bring in a script you already have that moves one, use **Make Simulated**.
{% endtab %}
{% tab title="Godot" %}
Make a `CharacterBody3D` with one `CollisionShape3D` child, and attach this script. It walks and jumps with its owner's input. The *owner* is the player whose input moves the object.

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
		velocity += get_gravity() * delta
	move_and_slide()
```
{% endcode %}

* `SimulatedCharacterBody3D` replaces `CharacterBody3D`. It makes the character part of the match.
* `Simulated.on(tick, _step)` runs `_step` once every *tick*, a fixed step of the match's time.
* You set `velocity` and call `move_and_slide()`, as in Godot. You add gravity yourself.
{% endtab %}
{% tab title="Godot C#" %}
Make a `CharacterBody3D` with one `CollisionShape3D` child, and attach this script. It walks along x and jumps when `WantsToJump` is set:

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
            vel += GetGravity() * Match.DeltaTime;
        }
        Velocity = vel;
        MoveAndSlide();
    }
}
```
{% endcode %}

* `SimulatedCharacterBody3D` replaces `CharacterBody3D`. It makes the character part of the match.
* `[Simulate]` runs `Step` once every *tick*, a fixed step of the match's time.
* You set `Velocity` and call `MoveAndSlide()`, as in Godot. You add gravity yourself.
{% endtab %}
{% tab title="Three.js" %}
Put a `Physics3D.CharacterController` on the entity, in place of a body. This one walks along x:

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

* `@simulate` runs `step` once every *tick*, a fixed step of the match's time.
* `controller.move` moves the character by a distance in meters, so the speed is multiplied by the length of a tick.
* You add gravity yourself: `fall` grows each tick, and starts again when the character is on the ground.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Walker.h" %}
```cpp
UCLASS()
class AWalker : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPurrCharacterMovement> Movement;
	UPROPERTY(EditDefaultsOnly) TObjectPtr<UInputAction> MoveAction;
	UPROPERTY(EditDefaultsOnly) TObjectPtr<UInputAction> JumpAction;

	AWalker()
	{
		UCapsuleComponent* Capsule = CreateDefaultSubobject<UCapsuleComponent>(TEXT("Capsule"));
		Capsule->SetCollisionProfileName(TEXT("Pawn"));
		RootComponent = Capsule;
		Movement = CreateDefaultSubobject<UPurrCharacterMovement>(TEXT("Movement"));
	}

	SIMULATE(WithOwner) void Walk()
	{
		const FVector2D Way = Input::Axis2D(MoveAction);
		Movement->AddMovementInput(FVector(Way.Y, Way.X, 0));
		if (Input::Triggered(JumpAction)) Movement->Jump();
	}
};
```
{% endcode %}

In a Blueprint, choose **Add > Purr Character Movement** and use its nodes. The Actor's root must be a Capsule Collision.

[Physics in Unreal](../../unreal/physics.md#make-a-character-that-walks) lists every function and setting.
{% endtab %}
{% endtabs %}

## Set slopes and steps

{% tabs %}
{% tab title="Unity" %}
Set these on the `CharacterController`:

* **Slope Limit:** the steepest ground it climbs.
* **Step Offset:** the highest step it climbs.
* **Skin Width:** the gap it keeps from what it touches.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Set these on the character in the Inspector:

* **Floor Max Angle:** the steepest ground that counts as a floor, measured against **Up Direction**. Anything else it meets is a wall or a ceiling.
* **Stop On Slope:** a floor doesn't slide it down.
* **Floor Snap Length:** if it stood on a floor and isn't going up, it is put back down on a floor within this distance.
* **Max Slides:** how many times one move can slide along what it met.
{% endtab %}
{% tab title="Three.js" %}
Set these in `defineEntity`, or change them in simulated code:

* `slopeLimit`: the steepest ground it climbs, in degrees.
* `stepOffset`: the highest step it climbs.
* `skinWidth`: the gap it keeps from what it touches.
{% endtab %}
{% tab title="Unreal" %}
Set these on the **Purr Character Movement**:

* **Walkable Floor Angle:** the steepest ground it climbs.
* **Max Step Height:** the highest step it climbs.

## Ride a lift and push crates

A character goes where the lift it stands on goes. A lift is a kinematic body whose method calls `AddActorWorldOffset`.

It also pushes the bodies it walks into, and presses down on the one it stands on. A crate of 40 kg goes ahead of it, and one of 200 kg slows it down. A crate too heavy for the force stays where it is.

Change this under **Physics Interaction** in its Details. To push nothing, untick **Enable Physics Interaction**.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Ride a moving platform

Make the platform a kinematic `PurrRigidbody` and move it with `MovePosition`. A character on it goes along, and what is in its way is pushed. See [Make a moving platform](moving-bodies.md#make-a-moving-platform).
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Moving platforms and pushing crates

### Make a platform that carries

Make an `AnimatableBody3D` with a collision shape, and move it from its own script. A character standing on it rides along. This one moves back and forth along x:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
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

The character's `get_platform_velocity()` gives the platform's speed. The character keeps that speed when it jumps or walks off.

In 2D, extend `SimulatedAnimatableBody2D` instead.
{% endtab %}
{% tab title="Godot C#" %}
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

The character's `GetPlatformVelocity()` gives the platform's speed. The character keeps that speed when it jumps or walks off.

In 2D, extend `SimulatedAnimatableBody2D` instead.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
### Carry loose crates too

A 3D platform that moves or turns carries loose rigid bodies by friction. For a loose crate, a `RigidBody3D` with a `CollisionShape3D` and no script is enough.

Set **Physics Material Override** on both the platform and the crate:

* With friction 1 on both, the crate speeds up with the platform.
* With friction 0 on either, the platform can slide underneath the crate.

### Push crates

A character already pushes the rigid bodies it walks into, as hard as it moves. A heavier crate gives way less. For a stronger shove, push what it slid into. `Crate` is the class from the [physics overview](README.md#push-it-from-code):
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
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
		velocity += get_gravity() * delta
	move_and_slide()
	for i in range(get_slide_collision_count()):
		var hit := get_slide_collision(i)
		if hit.get_collider() is Crate:
			(hit.get_collider() as Crate).apply_central_impulse(-hit.get_normal() * shove)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Pusher.cs" %}
```csharp
public partial class Pusher : SimulatedCharacterBody3D
{
    [Export] public float Speed = 5f;
    [Export] public float Shove = 3f;

    [Simulate]
    void Walk()
    {
        Vector2 input = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down");
        var vel = Velocity;
        vel.X = input.X * Speed;
        vel.Z = input.Y * Speed;
        if (!IsOnFloor()) vel += GetGravity() * Match.DeltaTime;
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
{% endtabs %}

## What you can read and set

{% tabs %}
{% tab title="Unity" %}
* `Move` moves the character at once. The next line reads the new `transform.position` and `isGrounded`.
* `SimpleMove`, `velocity`, `collisionFlags` and the Inspector's settings work as in Unity.
* `enabled = false`, or unticking it in the Inspector, turns the character off. A `Move` then does nothing, and everything passes through it.
* `detectCollisions = false` lets bodies through. The character's own moves still meet them.

## Details

* **Bodies can't push it.** A body that comes at the character is stopped by it.
* **It passes through triggers.** The triggers hear it come and go.
* **Don't add a `PurrRigidbody` to the same object.** It is left out, with a warning, because the controller moves the object.
* **The order you move characters in doesn't matter.** Each `Move` meets the world as the last physics step left it. In the match's first tick, a `Move` meets nothing.
* **To make a character fair to shoot at,** use the package's `PurrCharacterController`. It is the same, with a **Rewind** toggle. See [Lag compensation](hitting-what-a-player-saw.md).
* **Compared with Unity's controller,** some stops differ by small measured amounts. See [Differences from your engine](differences.md).

## If you get an error

These aren't supported (PCS0533):

| You used | Do this instead |
|---|---|
| Another object's controller: `other.GetComponent<CharacterController>().Move(...)` | Move it in a method of that object's own class. Other code can call that method |
| `enableOverlapRecovery` | Remove it. It is always on |
| `new CharacterController()` | Add the component in the Inspector |
| A Collider's members through the controller: `attachedRigidbody`, `bounds`, `ClosestPoint` | Remove them. They aren't supported on a controller |
{% endtab %}
{% tab title="Godot / Godot C#" %}
The names below are GDScript's. In C#, they are Godot's C# names, such as `IsOnFloor()` for `is_on_floor()`.

After a move, you can read:

* **What it touches:** `is_on_floor()`, `is_on_wall()`, `is_on_ceiling()` and their `_only` forms, `get_floor_normal()` and `get_wall_normal()`.
* **The platform's speed:** `get_platform_velocity()`. A platform is anything under it that code moves or turns, or that has a speed.
* **What it slid into:** `get_slide_collision_count()`, `get_slide_collision(i)` and `get_last_slide_collision()`. Each collision is a `KinematicCollision3D` with `get_normal()`, `get_position()`, `get_collider()`, `get_travel()`, `get_remainder()` and `get_angle(up)`.
* **How it really moved:** `get_real_velocity()` and `get_last_motion()`.

`move_and_collide(motion)` moves it once along `motion`. It gives what stopped it, or `null`.

In **Floating** motion mode, everything it meets is a wall. Nothing is a floor or a ceiling, nothing snaps it, and no platform carries it. If it meets something more squarely than **Wall Min Slide Angle**, it doesn't slide along it.

## Respawn a character

1. Set its position to the spawn point.
2. Set its velocity to zero.
3. Then call `move_and_slide()` (`MoveAndSlide()` in C#).

{% hint style="warning" %}
**The order matters.** The call works out the slide and the contacts at once, but the physics step moves the character later in the tick. `position` (`Position` in C#) still gives the starting point right after the call. If you set a spawn position after the call, the slide is still waiting, and a falling character can end up below the spawn point.
{% endhint %}

Also start a character clear of the floor, check spawn points when a player joins, and leave riders room to move aside. [Differences from your engine](differences.md#place-characters-safely) has the distances.

## Details

* **How a move works.** The character's shape is cast along `velocity * delta`. It stops where it meets what its mask has, then slides along that.
* **Friction and bounce.** The build copies **Friction** and **Bounce** from the Physics Material Override. Without one, they are 0.6 and 0. Between two bodies, friction is the square root of the product, and bounce is the larger one. Godot's **Rough** and **Absorbent** flags have no effect in the match.
* **Checking that machines agree.** Compare the same crate at the same tick across peers or replays. Two crates on identical platforms can tip differently after the platforms reverse. To compare a platform with a script to one without, change only the script, and keep the crate's position and the scene order the same.

## If you get an error

PGD0093 (PGC0003 in C#) has two causes:

* `move_and_slide()` or one of the other calls is used on another class. Extend `SimulatedCharacterBody3D`.
* The character's shape isn't one box, sphere or capsule. Give it exactly one of these.
{% endtab %}
{% tab title="Three.js" %}
On the controller, set these in `defineEntity`. You can also read and set them in simulated code:

* **Shape:** `radius`, `height`, `offset`
* **Movement:** `slopeLimit`, `stepOffset`, `skinWidth`, `minMoveDistance`
* **On or off:** `enabled`. When it is false, a move does nothing and nothing meets the character.
* **Collisions:** `detectCollisions`. When it is false, bodies pass through the character. Its own moves still meet them.

Move it with one of these:

* `controller.move(motion)` moves it by `motion` meters at once. It returns collision flags: 1 for sides, 2 for above, 4 for below.
* `controller.simpleMove(speed)` moves it at `speed` meters per second, with gravity. It returns whether it is on the ground.

After a move, read `isGrounded`, `velocity` and `collisionFlags`.
{% endtab %}
{% tab title="Unreal" %}
* **Read:** `Velocity`, `IsMovingOnGround()`, `IsFalling()` and `IsCrouching()`.
* **Do:** `AddMovementInput`, `Jump`, `Crouch`, `UnCrouch`, `Launch` and `StopMovement`.
* **Hear:** `ON(Landed)` runs when it lands, with how fast it fell.

## Write a movement of your own

Derive from `UPurrCharacterMovement` and override `NextVelocity` or `Move`.

Or move the capsule yourself. `Match::MoveCapsule(Motion, 45, 45)` takes it as far along `Motion` as it can go, up steps of 45 cm and slopes of 45 degrees. It says what it met: `bFloor`, `bCeiling` or `bSide`.

{% hint style="info" %}
Purr Character Movement doesn't swim, fly or use root motion. `ACharacter` itself isn't simulated: put its Skeletal Mesh and Animation Blueprint on a simulated Actor. See [Animation](../animation.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## Next

* [Player input](../input/README.md): read the owner's input in simulated code.
* [Lag compensation](hitting-what-a-player-saw.md): make characters fair targets.
