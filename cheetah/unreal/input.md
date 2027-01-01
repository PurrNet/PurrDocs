---
description: Read keys, Enhanced Input actions, the camera and the mouse in Unreal simulated code and Blueprints.
---

# Input in Unreal

In a `SIMULATE(WithOwner)` method, `Input::` gives you the input of the player who owns the Actor. Cheetah sends it to everyone, so you write no networking code.

## Read Enhanced Input actions

This character walks and jumps with your own Input Actions:

{% code title="Walker.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Walker.generated.h"

class UInputAction;

UCLASS()
class AWalker : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<UInputAction> MoveAction;
	UPROPERTY(EditAnywhere) TObjectPtr<UInputAction> JumpAction;
	UPROPERTY(EditAnywhere) float Speed = 500;
	UPROPERTY() int32 Jumps = 0;

	SIMULATE(WithOwner) void Walk()
	{
		const FVector2D In = Input::Axis2D(MoveAction);
		const FVector Way(In.Y, In.X, 0);
		AddActorWorldOffset(Way * Speed * Match::DeltaTime());
		if (Input::Started(JumpAction)) Jumps++;
	}
};
```
{% endcode %}

1. Choose the two assets in the Details panel.
2. Add your Input Mapping Context in your Player Controller or Pawn, as usual.

Mappings, modifiers, triggers and rebinding work as they do everywhere in Unreal.

| You write | You get |
|---|---|
| `Input::Axis(Action)`, `Axis2D`, `Axis3D` | The action's value |
| `Input::Triggered(Action)` | Whether it is triggered this tick |
| `Input::Started(Action)` | Whether this is the first tick it is triggered |
| `Input::Completed(Action)` | Whether it stopped being triggered this tick |

## Read keys and axes

You can also read a key, a button or a stick without an asset:

| You write | You get |
|---|---|
| `Input::IsKeyDown(EKeys::W)` | Whether the key or button is held |
| `Input::WasKeyJustPressed(EKeys::LeftMouseButton)` | Whether it was pressed this tick |
| `Input::WasKeyJustReleased(EKeys::Gamepad_FaceButton_Bottom)` | Whether it was released this tick |
| `Input::Axis2D(EKeys::Gamepad_Left2D)` | A stick |
| `Input::Axis(EKeys::Gamepad_LeftTriggerAxis)` | A trigger |
| `Input::Axis2D(EKeys::Mouse2D)` | How far the mouse moved since the last tick |
| `Input::Axis(EKeys::MouseWheelAxis)` | How far the wheel turned since the last tick |

## Aim with the camera

This archer turns with its owner's camera, and finds what is under their mouse:

{% code title="Archer.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Archer.generated.h"

UCLASS()
class AArcher : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() FVector Target = FVector::ZeroVector;

	SIMULATE(WithOwner) void Aim()
	{
		SetActorRotation(FRotator(0, Input::GetControlRotation().Yaw, 0));

		FHitResult Hit;
		if (Input::GetHitResultUnderCursor(ECC_Visibility, false, Hit))
			Target = Hit.ImpactPoint;
	}
};
```
{% endcode %}

Turn the camera itself as in any Unreal game, with your Player Controller or a Spring Arm.

## Read input in a Blueprint

Start from **Simulated Tick (With Owner)**. The nodes are under **Cheetah > Input**:

| Nodes | For |
|---|---|
| **Match Action Started**, **Triggered**, **Completed**, **Axis**, **Axis 2D**, **Axis 3D** | Enhanced Input. Choose the action on the node |
| **Match Is Key Down**, **Match Was Key Just Pressed**, **Match Was Key Just Released** | Keys and buttons |
| **Match Input Axis**, **Match Input Axis 2D** | Sticks, triggers and the mouse |
| **Match Get Control Rotation**, **Match Get Hit Result Under Cursor By Channel** | The camera and the mouse |

## Send your own values

For a smoothed stick or a target the player picked, send a struct of your own with `Session::SetInput`, or with the **Set Input** node. See [Your own input type](../world/input/your-own-input.md).

## Good to know

* **An action never fires?** Check that its asset is set. An empty one counts as never pressed, and the Output Log warns you. Also check that **Project Settings > Engine > Input > Default Player Input Class** is **EnhancedPlayerInput**.
* **A joining player's camera can be missing for the first few ticks.** For a shot that goes straight ahead, use `GetActorForwardVector()` instead.
* **Only one gamepad per machine works,** and only the first local player's actions are read.

## Next

* [More about input in Unreal](input/details.md): touch, more camera functions and errors.
* [Your own input type](../world/input/your-own-input.md): send values that your own code calculates.
* [Characters](../world/physics/character.md): a character that walks and jumps.
