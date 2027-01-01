---
description: Look up the settings and functions of a Purr Character Movement, make a side scroller, or write your own movement.
---

# Purr Character Movement

This component walks, jumps and crouches a simulated Actor, with the settings and functions of Unreal's Character Movement Component. For a first character, see [Walk and jump](../../world/physics/character.md#walk-and-jump).

## Functions

Call these in simulated code. In a Blueprint, they are nodes of the component.

| Function | What it does |
|---|---|
| `AddMovementInput(Direction, Scale)` | Walks that way in this tick. A shorter direction is slower, like a stick held halfway |
| `Jump()` | Jumps from the ground, or in the air while it has jumps left |
| `Crouch()`, `UnCrouch()` | Crouches, and stands up as soon as there is room |
| `Launch(Speed, bXYOverride, bZOverride)` | Throws it, for a jump pad or a hit |
| `StopMovement()` | Stops it |
| `Velocity`, `IsMovingOnGround()`, `IsFalling()`, `IsCrouching()`, `JumpCurrentCount` | What it is doing. `Tick` can read these too |

**To react when it lands,** write an `ON(Landed)` method. Its `FLanded` has the `Speed` of the fall.

## Settings

| Group | Settings |
|---|---|
| **Walking** | **Max Walk Speed**, **Max Acceleration**, **Ground Friction**, **Braking Deceleration Walking**, **Max Step Height**, **Walkable Floor Angle** |
| **Crouching** | **Max Walk Speed Crouched**, **Crouched Half Height** |
| **Jumping and Falling** | **Jump Z Velocity**, **Jump Max Count**, **Jump Max Hold Time**, **Gravity Scale**, **Air Control**, **Falling Lateral Friction**, **Braking Deceleration Falling** |
| **Rotation** | **Orient Rotation To Movement**, **Rotation Rate** |
| **Planar Movement** | **Constrain to Plane**, **Plane Constraint Normal** |
| **Physics Interaction** | **Enable Physics Interaction**, **Push Force Factor**, **Initial Push Force Factor**, **Push Force Scaled To Mass**, **Mass**, **Standing Downward Force Scale** |

## Jump higher while the key is held

1. Set **Jump Max Hold Time**, such as 0.3 seconds.
2. Call `Jump()` while `Input::Triggered(JumpAction)` is true. The character keeps rising until the key is up or the time is over.

For the same height every time, use `Input::Started(JumpAction)`. For a double jump, set **Jump Max Count** to 2.

## Make a side scroller

Tick **Constrain to Plane**. The character then stays in the plane you placed it in, whatever pushes it. **Plane Constraint Normal** is the direction the plane faces: (0, 1, 0) is the XZ plane, and (1, 0, 0) the YZ plane.

## Write your own movement

To change how fast it speeds up and slows down, derive from `UPurrCharacterMovement` and override `NextVelocity` or `Move`.

To do all of it yourself, leave the component out and move the Actor's capsule:

{% code title="Slider.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Slider.generated.h"

UCLASS()
class ASlider : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() FVector Speed = FVector(300, 0, 0);

	SIMULATE() void Slide()
	{
		const float Tick = Match::DeltaTime();
		Speed.Z += Match::GravityZ() * Tick;
		// Climbs steps of 45 cm and slopes of 45 degrees
		const FCapsuleMove Met = Match::MoveCapsule(Speed * Tick, 45, 45);
		if (Met.bFloor) Speed.Z = 0;
	}
};
```
{% endcode %}

| Function | What it does |
|---|---|
| `Match::MoveCapsule(Motion, Step, Angle)` | Moves the Actor along `Motion`, up steps and along walls. It returns `bFloor`, `bCeiling` and `bSide` |
| `Match::FloorMotion()` | How far the ground under it moves in this tick, for riding a lift |
| `Match::CapsuleHalfHeight()`, `Match::SetCapsuleHalfHeight(Height)` | Reads or changes its height. Setting it returns false where there is no room |
| `Match::GravityZ()` | The World Settings' gravity |

## Good to know

* **The Actor's root must be a Capsule Collision that blocks.** Without one, the character walks through everything, and the Output Log warns you.
* **When it crouches,** the Actor stays in place and its capsule gets shorter. Lower the mesh and the camera in `Tick` while `IsCrouching()`.
* **On a moving platform,** `Velocity` is its speed relative to the platform.
* **Swimming, flying and root motion** aren't available.

## Next

* [Characters](../../world/physics/character.md): walk, jump and ride platforms.
* [Input in Unreal](../input.md): the keys and actions a character reads.
* [Animation](../../world/animation.md): play a walk cycle.
