---
description: Look up every setting and function of a Purr Body, and move a part of an Actor in simulated code.
---

# Physics in Unreal

A match can't use Unreal's own physics, because it gives slightly different results on two machines. Use these components instead, with the collision your level and Actors already have:

| Instead of | Add |
|---|---|
| **Simulate Physics** | **Purr Body**, on this page |
| **Character Movement Component** | [**Purr Character Movement**](physics/character-movement.md) |
| **Chaos Vehicles** | [**Purr Car** and **Purr Wheel**](../world/physics/cars.md) |

Physics Constraints, Physical Materials and Collision Presets work as they are. To make your first falling crate, start with [Physics](../world/physics/README.md).

## Purr Body settings

| Setting | What it does |
|---|---|
| **Type** | **Dynamic** falls and is pushed. **Kinematic** moves only when your code moves the Actor |
| **Mass** | In kilograms. 0 uses the size of its shapes and the density of their Physical Materials |
| **Center Of Mass Offset** | Moves its center of mass. Lower it, and a car tips over less |
| **Gravity Scale** | How much of the World Settings' gravity pulls it |
| **Linear Damping**, **Angular Damping** | How quickly it slows down |
| **Use CCD** | For small and fast bodies, so they don't pass through other moving bodies |
| **Rewind** | Lets a shot hit it [where the shooter saw it](../world/physics/hitting-what-a-player-saw.md) |
| **Plane** | Keeps it in a plane, for a 2D game |
| **Lock Translation**, **Lock Rotation** | Stops it moving along an axis, or turning about one |

## Purr Body functions

They have Unreal's names and units. In a Blueprint, they are nodes of the Purr Body.

| For | Functions |
|---|---|
| A single push | `AddImpulse`, `AddImpulseAtLocation`, `AddRadialImpulse`, `AddAngularImpulseInDegrees` |
| A push for one tick | `AddForce`, `AddForceAtLocation`, `AddRadialForce`, `AddTorqueInDegrees` |
| Its speed | `GetPhysicsLinearVelocity`, `SetPhysicsLinearVelocity`, `GetPhysicsLinearVelocityAtPoint`, `GetPhysicsAngularVelocityInDegrees`, `SetPhysicsAngularVelocityInDegrees` |
| Its weight | `GetMass`, `SetMassOverrideInKg`, `GetCenterOfMass`, `SetCenterOfMass` |
| Its settings | `SetSimulatePhysics` (dynamic or kinematic), `SetEnableGravity`, `SetLinearDamping`, `SetAngularDamping`, `SetUseCCD`, `SetEnableRewind` |
| What it collides with | `SetCollisionResponseToChannel`, `SetCollisionResponseToAllChannels`, `SetCollisionObjectType` |
| Sleep | `IsAnyRigidBodyAwake`, `WakeAllRigidBodies`, `PutAllRigidBodiesToSleep` |

The functions that turn a body also have an `InRadians` form.

## Move a part of an Actor

A door's panel or a turret's barrel can move while its Actor stands still. Name the component in a `UPROPERTY`, and move it in simulated code:

{% code title="HingedDoor.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Components/StaticMeshComponent.h"
#include "HingedDoor.generated.h"

UCLASS()
class AHingedDoor : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<USceneComponent> Hinge;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UStaticMeshComponent> Panel;
	UPROPERTY() bool bOpen = false;
	UPROPERTY() float Angle = 0;

	AHingedDoor()
	{
		Hinge = CreateDefaultSubobject<USceneComponent>(TEXT("Hinge"));
		Hinge->SetupAttachment(RootComponent);
		Panel = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Panel"));
		Panel->SetupAttachment(Hinge);
		Panel->SetRelativeLocation(FVector(50, 0, 0));
	}

	SIMULATE() void Swing()
	{
		const float To = bOpen ? 90 : 0;
		Angle = FMath::FInterpConstantTo(Angle, To, Match::DeltaTime(), 180);
		Hinge->SetRelativeRotation(FRotator(0, Angle, 0));
	}
};
```
{% endcode %}

What is attached to the part moves along, and so does its collision. Use `SetRelativeLocation`, `AddLocalRotation`, `GetComponentLocation`, `GetForwardVector` and the others as you always do. None of them sweeps, so trace first if something can be in the way.

Some parts can't be moved this way:

| The part | Do this instead |
|---|---|
| The Actor's root | Move the Actor, with `SetActorLocation` or `SetActorRotation` |
| A component on a bone | Read the bone from its Purr Animator: `Animator->GetSocketLocation(TEXT("hand_r"))` |
| A camera with **Use Pawn Control Rotation** | Read where the player looks: `Input::GetControlRotation()` |
| A Purr Wheel, a Physics Constraint, an animated Skeletal Mesh | You can read its place, but not move it |
| Another Actor that is attached to the part | It follows the Actor's root. Make it a component |

## Good to know

* **To use the result of the physics step,** write `SIMULATE(After = Stages::Physics)`. Other methods run before the step.
* **For a 2D game,** set **Plane** on each Purr Body, or **Project Settings > Physics > Default Degrees of Freedom** for all of them. The collision of Paper2D sprites works too.
* **To save time,** you can turn off [Unreal's own collision](../world/physics/plain-code.md#use-unreals-own-collision) of simulated Actors.

## Next

* [Collisions and triggers](../world/physics/touches.md): react to a hit.
* [Raycasts and queries](../world/physics/queries.md): line traces and overlaps in simulated code.
* [Body and collider settings](../world/physics/bodies-and-colliders/details.md): what the match takes from your level.
* [Differences from your engine](../world/physics/differences.md): what behaves differently from Chaos.
