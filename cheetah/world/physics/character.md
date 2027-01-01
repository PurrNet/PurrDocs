---
description: Make a 3D player or NPC that walks, jumps, climbs steps and slopes, rides platforms and pushes crates.
---

# Characters

A character is a capsule that your code walks. It climbs slopes and steps, slides along walls, and doesn't tumble like a crate.

## Walk and jump

{% tabs %}
{% tab title="Unity" %}
Add a `CharacterController` and this script to your player:

```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 6, jump = 5, gravity = -20;
    CharacterController controller;
    float fall;

    void Awake() => controller = GetComponent<CharacterController>();

    [Simulate]
    void Walk()
    {
        if (controller.isGrounded)
            fall = Input.GetButtonDown("Jump") ? jump : -2;
        fall += gravity * Match.deltaTime;

        float x = Input.GetAxisRaw("Horizontal");
        float z = Input.GetAxisRaw("Vertical");
        var move = new Vector3(x * speed, fall, z * speed);
        controller.Move(move * Match.deltaTime);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Attach this script to a `CharacterBody3D` with one `CollisionShape3D`:

{% code title="hero.gd" %}
```gdscript
class_name Hero
extends SimulatedCharacterBody3D

@export var speed := 5.0
@export var jump_speed := 6.0


#@simulate
func _walk(delta: float) -> void:
	var way := Input.get_vector(
			"ui_left", "ui_right", "ui_up", "ui_down")
	velocity.x = way.x * speed
	velocity.z = way.y * speed
	if not is_on_floor():
		velocity += get_gravity() * delta
	elif Input.is_action_just_pressed("ui_accept"):
		velocity.y = jump_speed
	move_and_slide()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Attach this script to a `CharacterBody3D` with one `CollisionShape3D`:

{% code title="Hero.cs" %}
```csharp
public partial class Hero : SimulatedCharacterBody3D
{
    [Export] public float Speed = 5f;
    [Export] public float JumpSpeed = 6f;

    [Simulate]
    void Walk()
    {
        var way = Input.GetVector(
            "ui_left", "ui_right", "ui_up", "ui_down");
        var velocity = Velocity;
        velocity.X = way.X * Speed;
        velocity.Z = way.Y * Speed;
        if (!IsOnFloor())
            velocity += GetGravity() * Match.DeltaTime;
        else if (Input.IsActionJustPressed("ui_accept"))
            velocity.Y = JumpSpeed;
        Velocity = velocity;
        MoveAndSlide();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Give the entity a `Physics3D.CharacterController` in place of a body:

{% code title="hero.ts" %}
```ts
import {
    defineEntity, Match, Physics3D, simulate, Simulated, Vec3, type f32,
} from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class HeroState extends Simulated {
    speed: f32 = 5;
    fall: f32 = 0;

    @simulate walk(
        controller: Physics3D.CharacterController, controls: Controls,
    ) {
        if (controller.isGrounded) this.fall = controls.jump ? 6 : -2;
        this.fall += -20 * Match.deltaTime;
        const x = controls.move.x * this.speed;
        const z = -controls.move.y * this.speed;
        const move = new Vec3(x, this.fall, z);
        controller.move(move.scale(Match.deltaTime));
    }
}

export const Hero = defineEntity({
    state: HeroState,
    controller: new Physics3D.CharacterController({
        radius: 0.4, height: 1.8,
    }),
});
```
{% endcode %}

`Controls` is your [input class](../input/README.md), here with a `move` and a `jump`.
{% endtab %}
{% tab title="Unreal" %}
**Purr Character Movement** takes the place of Unreal's Character Movement Component:

{% code title="Walker.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "PurrCharacterMovement.h"
#include "Components/CapsuleComponent.h"
#include "InputAction.h"
#include "Walker.generated.h"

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
		auto* Capsule = CreateDefaultSubobject<UCapsuleComponent>(
			TEXT("Capsule"));
		Capsule->SetCollisionProfileName(TEXT("Pawn"));
		RootComponent = Capsule;
		Movement = CreateDefaultSubobject<UPurrCharacterMovement>(
			TEXT("Movement"));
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

In a Blueprint, make a Capsule Collision the root, choose **Add > Purr Character Movement**, and use its nodes.
{% endtab %}
{% endtabs %}

## Set slopes and steps

{% tabs %}
{% tab title="Unity" %}
| On the `CharacterController` | What it does |
|---|---|
| **Slope Limit** | The steepest ground it climbs |
| **Step Offset** | The highest step it climbs |
| **Skin Width** | The gap it keeps from what it touches |
{% endtab %}
{% tab title="Godot / Godot C#" %}
| In the Inspector | What it does |
|---|---|
| **Floor Max Angle** | The steepest ground it stands on. Steeper ground is a wall |
| **Floor Snap Length** | Keeps it on the ground when it walks down a slope or a step |
| **Stop On Slope** | It doesn't slide down when it stands still |
| **Max Slides** | How often it can change direction in one move, for example in a corner |
{% endtab %}
{% tab title="Three.js" %}
| In `CharacterController({ ... })` | What it does |
|---|---|
| `slopeLimit` | The steepest ground it climbs. 45 degrees by default |
| `stepOffset` | The highest step it climbs. 0.3 meters by default |
| `skinWidth` | The gap it keeps from what it touches |
{% endtab %}
{% tab title="Unreal" %}
| On the Purr Character Movement | What it does |
|---|---|
| **Walkable Floor Angle** | The steepest ground it climbs |
| **Max Step Height** | The highest step it climbs |

{% endtab %}
{% endtabs %}

## Ride platforms and push crates

{% tabs %}
{% tab title="Unity" %}
As in Unity, a platform that moves sideways doesn't take the character along. Keep the platform's speed in a field, and add it to your move:

```csharp
// In Walk, before controller.Move
if (Physics.Raycast(transform.position, Vector3.down, out var hit, 1.3f)
    && hit.collider.TryGetComponent(out MovingPlatform platform))
    move += platform.velocity;
```

`MovingPlatform` is the script on your [platform](moving-bodies.md#move-a-body-yourself).

The character also stops at a crate. To push it, find the crate with a [query](queries.md) and call `AddForce` on its body.
{% endtab %}
{% tab title="Three.js" %}
A platform that moves sideways doesn't take the character along, and the character stops at a crate. Find what is under it or in front of it with a [raycast](queries.md). Then add the platform's speed to your `move`, or push the crate's body.
{% endtab %}
{% tab title="Godot" %}
A character that stands on a [lift or a moving platform](moving-bodies.md#move-a-body-yourself) rides along. It stops at a crate, as always in Godot. To push the crate, add this after `move_and_slide()`:

```gdscript
	for i in range(get_slide_collision_count()):
		var hit := get_slide_collision(i)
		if hit.get_collider() is Crate:
			var crate := hit.get_collider() as Crate
			crate.apply_central_impulse(-hit.get_normal() * shove)
```

`Crate` is the class from the [overview](README.md#make-it-jump), and `shove` is how hard you push, such as `3.0`.
{% endtab %}
{% tab title="Godot C#" %}
A character that stands on a [lift or a moving platform](moving-bodies.md#move-a-body-yourself) rides along. It stops at a crate, as always in Godot. To push the crate, add this after `MoveAndSlide()`:

```csharp
for (int i = 0; i < GetSlideCollisionCount(); i++)
{
    var hit = GetSlideCollision(i);
    if (hit.GetCollider() is Crate crate)
        crate.ApplyCentralImpulse(-hit.GetNormal() * Shove);
}
```

`Crate` is the class from the [overview](README.md#make-it-jump), and `Shove` is how hard you push, such as `3f`.
{% endtab %}
{% tab title="Unreal" %}
A character that stands on a [lift or a moving platform](moving-bodies.md#move-a-body-yourself) rides along. It also pushes the bodies it walks into. Set how hard under **Physics Interaction**, or turn that off with **Enable Physics Interaction**.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **To teleport the character,** set `transform.position`. Its next `Move` starts there.
* **Don't add a `PurrRigidbody` to it.** The controller moves the object, so the build leaves the body out.
* **A crate that hits the character stops.** It doesn't push the character away.
* **To read `isGrounded` in a HUD,** use a `PurrCharacterController`. It is the same component, and scripts outside the match can read it too.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **To respawn, set the position and a velocity of zero before `move_and_slide()`.** After it, the move of this tick is added to your spawn point.
* **Place it a little above the floor in your scene.** A character that starts inside the floor can get stuck.
* **The shape is one box, sphere or capsule.** For another shape, give it two and disable one.
{% endtab %}
{% tab title="Three.js" %}
* **To teleport the character,** set the entity's position. Its next `move` starts there.
* **A character needs no `Physics3D.Body`.** The controller moves the entity.
{% endtab %}
{% tab title="Unreal" %}
* **`ACharacter` can't be simulated.** Put its Skeletal Mesh and Animation Blueprint on a simulated Actor. See [Animation](../animation.md).
* **Swimming, flying and root motion** aren't available.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
* [More about 3D characters](character/details.md): everything you can read and set.
{% endtab %}
{% tab title="Unreal" %}
* [Purr Character Movement](../../unreal/physics/character-movement.md): crouch, double jump, and everything you can set.
{% endtab %}
{% endtabs %}

* [Player input](../input/README.md): read the owner's input in simulated code.
* [Lag compensation](hitting-what-a-player-saw.md): make characters fair targets.
