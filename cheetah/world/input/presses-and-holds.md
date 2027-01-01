---
description: Count taps and held buttons reliably, even when a player's input reaches the server late.
---

# Taps, holds and late input

Input can reach the server late. Usually you don't have to care, because Cheetah guesses what is missing and corrects it afterwards. Two cases need a little more care: a quick tap, and the moment a button is released.

| You want | Do this |
|---|---|
| A quick tap that is never lost | Send it in an [accumulating field](your-own-input.md#choose-how-each-field-is-sent) of your own input |
| An action that must happen, but can wait a moment | Send a [command](../../simulated-code/commands.md) |
| A hold that others see until it ends | Send it in an absolute field, as [below](#hold-to-charge-release-to-launch) |
| To know how often something really happened | Count it in simulated code, not in effects |

## Keep a tap that arrives late

If a key press reaches the server after its tick has already run, that tick runs without it. The player then sees a kick that the server never confirms.

An accumulating field fixes that, because a late press counts in a later tick instead. For something that needs the exact moment, such as kicking a moving ball, read the key directly.

## Hold to charge, release to launch

This launcher charges while a button is held, and fires when the player lets go:

{% tabs %}
{% tab title="Unity" %}
{% code title="Launcher.cs" %}
```csharp
public struct ChargeInput : IInput
{
    [Absolute] public bool hold;

    void Sample(in Devices devices) => hold = devices.keyboard.space.pressed;
}

public class Launcher : SimulatedIdentity
{
    public int charge, launches;

    [Simulate]
    void Charge(in ChargeInput input)
    {
        // At most 120 ticks
        if (input.hold) charge = Mathf.Min(charge + 1, 120);
        else if (charge > 0)
        {
            launches++;
            charge = 0;
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% code title="charge_input.gd" %}
```gdscript
class_name ChargeInput
extends SimulatedInput

#@absolute
var hold := false
```
{% endcode %}

{% code title="charge_controls.gd" %}
```gdscript
extends Node

var input := ChargeInput.new()


func _process(_delta: float) -> void:
	input.hold = Input.is_action_pressed("ui_accept")
	Purr.set_input(input)
```
{% endcode %}

{% code title="launcher.gd" %}
```gdscript
class_name Launcher
extends SimulatedIdentity

var charge := 0
var launches := 0


#@simulate
func _charge(_delta: float, input: ChargeInput) -> void:
	if input.hold:
		charge = mini(charge + 1, 120)  # at most 120 ticks
	elif charge > 0:
		launches += 1
		charge = 0
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Launcher.cs" %}
```csharp
public struct ChargeInput : IInput
{
    [Absolute] public bool Hold;

    public void Sample() => Hold = Input.IsActionPressed("ui_accept");
}

public partial class Launcher : SimulatedIdentity
{
    public int Charge, Launches;

    [Simulate]
    void ChargeUp(in ChargeInput input)
    {
        // At most 120 ticks
        if (input.Hold) Charge = Mathf.Min(Charge + 1, 120);
        else if (Charge > 0)
        {
            Launches++;
            Charge = 0;
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="launcher.ts" %}
```ts
import { absolute, Input, simulate, Simulated, type Devices, type i32 } from "@purrnet/cheetah";

export class ChargeInput extends Input {
    @absolute hold = false;

    sample(devices: Devices) { this.hold = devices.keyboard.space.pressed; }
}

export class Launcher extends Simulated {
    charge: i32 = 0;
    launches: i32 = 0;

    @simulate chargeUp(input: ChargeInput) {
        if (input.hold) {
            if (this.charge < 120) this.charge++; // at most 120 ticks
        } else if (this.charge > 0) {
            this.launches++;
            this.charge = 0;
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Launcher.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Launcher.generated.h"

USTRUCT()
struct FChargeInput : public FMatchInput
{
	GENERATED_BODY()

	UPROPERTY(meta = (Absolute)) bool bHold = false;
};

UCLASS()
class ALauncher : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Charge = 0;
	UPROPERTY() int32 Launches = 0;

	virtual void Tick(float DeltaSeconds) override;

	SIMULATE(WithOwner) void ChargeUp(const FChargeInput& In);
};
```
{% endcode %}

{% code title="Launcher.cpp" %}
```cpp
#include "Launcher.h"

#include "GameFramework/PlayerController.h"

void ALauncher::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	const APlayerController* Player = GetWorld()->GetFirstPlayerController();
	if (!IsOwner() || !Player) return;
	FChargeInput In;
	In.bHold = Player->IsInputKeyDown(EKeys::SpaceBar);
	Session::SetInput(In);
}

void ALauncher::ChargeUp(const FChargeInput& In)
{
	// At most 120 ticks
	if (In.bHold) Charge = FMath::Min(Charge + 1, 120);
	else if (Charge > 0)
	{
		Launches++;
		Charge = 0;
	}
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

* **Why absolute?** When another player's input is late, your machine guesses that they let go after 0.15 seconds. You would see a launch that never happened. In an absolute field, the button stays held until their release arrives.
* **Why a limit?** If the release is late, the server also thinks the button is still held. The limit keeps the charge fair.

## Good to know

* **Two quick taps** count as two when you read the key directly, even if both come between two ticks. In an accumulating bool they count as one.
* **An effect can play for a shot that is undone.** For a sound that only plays once the server has confirmed the shot, use a [verified event](../../simulated-code/events.md).
* **To stop the movement but keep the pose,** send the same button in two fields. A plain one stops the movement when input is late. An absolute one keeps the animation going.
* **A button that is already held when the player spawns** counts as a press. To ignore it, send `false` from your script until you have seen the button released.

## Next

* [Your own input type](your-own-input.md): send your own values.
* [Events](../../simulated-code/events.md): react when the server confirms something.
* [Commands](../../simulated-code/commands.md): send a single request to the match.
