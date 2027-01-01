---
description: Touch, more camera and mouse functions, and the errors of input in Unreal simulated code.
---

# More about input in Unreal

Look things up here. [Input in Unreal](../input.md) shows the basics.

## The camera and the mouse

All of these are for the player who owns the Actor:

| You write | You get |
|---|---|
| `Input::GetControlRotation()` | How the Player Controller is turned |
| `Input::GetPlayerViewPoint(Location, Rotation)` | Where the camera is and where it looks |
| `Input::GetHitResultUnderCursor(Channel, false, Hit)` | What is under the mouse |
| `Input::GetHitResultAtScreenPosition(At, Channel, false, Hit)` | What is at a place on the screen |
| `Input::DeprojectMousePositionToWorld(From, Way)` | The ray through the mouse. `false` while the mouse isn't over the game |
| `Input::DeprojectScreenPositionToWorld(X, Y, From, Way)` | The ray through a pixel |
| `Input::ProjectWorldLocationToScreen(Place, At)` | The pixel where a place is seen. `false` behind the camera |
| `Input::GetMousePosition(X, Y)`, `Input::GetViewportSize(X, Y)` | The mouse and the screen's size, in pixels |

For the camera of any player, use `FPlayerCamera::Of(Player)`. See [Hiding state from players](../../multiplayer/hiding-state.md).

## Read a finger

A finger is a key, and it has a position on the screen:

{% code title="Swiper.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Swiper.generated.h"

UCLASS()
class ASwiper : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Taps = 0;
	UPROPERTY() FVector Target = FVector::ZeroVector;

	SIMULATE(WithOwner) void Touch()
	{
		if (Input::WasKeyJustPressed(EKeys::TouchKeys[ETouchIndex::Touch1])) Taps++;

		FHitResult Hit;
		if (Input::GetHitResultUnderFinger(ETouchIndex::Touch1, ECC_Visibility, false, Hit))
			Target = Hit.ImpactPoint;
	}
};
```
{% endcode %}

* `Input::GetInputTouchState(ETouchIndex::Touch1, X, Y, bPressed)` gives its position in pixels.
* Write the finger in the code, not in a variable. `Touch1` to `Touch10` work.
* To try it with the mouse, tick **Project Settings > Engine > Input > Use Mouse for Touch**.

In a Blueprint, use **Match Get Input Touch State** and **Match Get Hit Result Under Finger By Channel**.

## If you get an error

| What you wrote | What to do |
|---|---|
| An action of another Actor or in a local variable | Add a `UPROPERTY` for it to this Actor |
| `Input::` in a `COMMAND` | Read it where you send the command, and send the result |
| `Input::` or an input struct in a method that waits | Store what it needs in a `UPROPERTY` in a `SIMULATE` method |
| `Session::SetInput` or **Set Input** in simulated code | Call it in `Tick` or Event Tick |
| Text or an array in an input struct | Send it with a [command](../../simulated-code/commands.md) |
| `FMyInput&` as a parameter | `const FMyInput&` |
| The Blueprint's **Input** pin after a Delay | Set a variable before the Delay, and read the variable |

## Good to know

* **Two Blueprints of one class** can have different actions. If a player owns several Actors of that class, the first one's actions count.
* **When you rebind an action while playing,** keep the kind of key. A stick's action that is rebound to the mouse is limited to 1.
* **Simulated code can't read an action's elapsed time.** Count ticks while it is triggered.
* **A function key you bind in the [console](../../simulated-code/developer-tools.md)** no longer reaches the match.

## Next

* [Input in Unreal](../input.md): the basics.
* [Taps, holds and late input](../../world/input/presses-and-holds.md): count presses reliably.
