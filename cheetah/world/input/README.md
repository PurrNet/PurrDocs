---
description: Read each player's keys, buttons, sticks and pointer in simulated code, without writing any networking code.
---

# Player input

Read player input directly in your simulated code. Cheetah sends it over the network for you.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/aBgGFdXmb5k" when="available" %}
{% endtab %}
{% endtabs %}

## Read a key

{% tabs %}
{% tab title="Unity" %}
This turret turns while its owner holds A or D, or moves the left stick:

```csharp
public class Turret : SimulatedIdentity
{
    public float speed = 90f;

    [Simulate]
    void Turn()
    {
        float turn = Input.GetAxisRaw("Horizontal");
        transform.Rotate(0f, turn * speed * Match.deltaTime, 0f);
    }
}
```

Use Unity's `Input` as you normally would. Each player only controls the objects they [own](../../simulated-code/ownership.md). The host controls the ones that nobody owns.
{% endtab %}
{% tab title="Godot" %}
This character walks using four actions from your Input Map:

{% code title="mover.gd" %}
```gdscript
class_name Mover
extends SimulatedIdentity

@export var speed := 5.0


#@simulate
func _move(delta: float) -> void:
	var input := Input.get_vector("move_left", "move_right", "move_forward", "move_back")
	position += Vector3(input.x, 0.0, input.y) * speed * delta
```
{% endcode %}

Use Godot's `Input` as you normally would. Each player only controls the nodes they [own](../../simulated-code/ownership.md). The host controls the ones that nobody owns.
{% endtab %}
{% tab title="Godot C#" %}
This character walks using four actions from your Input Map:

{% code title="Mover.cs" %}
```csharp
public partial class Mover : SimulatedIdentity
{
    [Export] public float Speed = 5f;

    [Simulate]
    void Move()
    {
        Vector2 input = Input.GetVector("move_left", "move_right", "move_forward", "move_back");
        Position += new Vector3(input.X, 0f, input.Y) * Speed * Match.DeltaTime;
    }
}
```
{% endcode %}

Use Godot's `Input` as you normally would. Each player only controls the nodes they [own](../../simulated-code/ownership.md). The host controls the ones that nobody owns.
{% endtab %}
{% tab title="Three.js" %}
This character walks with WASD. It reads its input from `Controls`, a class you write:

{% code title="mover.ts" %}
```ts
import { Match, simulate, Simulated, Vec3 } from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Mover extends Simulated {
    speed = 5;

    @simulate move(controls: Controls) {             // the owner's input
        this.position = this.position.add(new Vec3(controls.move.x, 0, -controls.move.y).scale(this.speed * Match.deltaTime));
    }
}
```
{% endcode %}

`Controls` holds what the player presses:

{% code title="controls.ts" %}
```ts
import { Input, Vec2, type Devices } from "@purrnet/cheetah";

export class Controls extends Input {
    move = Vec2.zero;

    sample(devices: Devices) {
        const k = devices.keyboard;
        this.move = new Vec2((k.d.pressed ? 1 : 0) - (k.a.pressed ? 1 : 0), (k.w.pressed ? 1 : 0) - (k.s.pressed ? 1 : 0));
    }
}
```
{% endcode %}

* `sample` runs on the player's own machine, once per *tick* (a fixed step of the match's time). It fills the fields from the keyboard and other devices.
* Only those fields are sent.
* Take `Controls` as a parameter in a `@simulate` method, and Cheetah fills it in. Each player only controls the objects they [own](../../simulated-code/ownership.md). The host controls the ones that nobody owns.

The fields can be numbers, booleans, vectors and the like. Text, lists, maps and sets give an error (`PTS0001`). [Your own input type](your-own-input.md) explains input classes in detail.
{% endtab %}
{% tab title="Unreal" %}
This turret turns while its owner holds A or D:

{% code title="Turret.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Turret.generated.h"

UCLASS()
class ATurret : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 90;

	SIMULATE(WithOwner) void Turn()
	{
		const float Way = Input::IsKeyDown(EKeys::D) - Input::IsKeyDown(EKeys::A);
		AddActorWorldRotation(FRotator(0, Way * Speed * Match::DeltaTime(), 0));
	}
};
```
{% endcode %}

Each player only controls the Actors they [own](../../simulated-code/ownership.md). `WithOwner` skips the ones that nobody owns.

For axes and Enhanced Input actions, see [Input in Unreal](../../unreal/input.md).
{% endtab %}
{% endtabs %}

## Custom input

Not all input is a key press: a smoothed stick, an on-screen joystick or an aim assist, for example. Calculate it in an ordinary script, and send the result as custom input.

{% tabs %}
{% tab title="Unity" %}
Create a struct that implements `IInput`, and fill it from an ordinary script:

{% code title="AimControls.cs" %}
```csharp
public struct Aim : IInput
{
    public float turn;
}

// Every frame, on the player's own machine
public class AimControls : MonoBehaviour
{
    float turn;

    void Update()
    {
        turn = Mathf.MoveTowards(turn, Input.GetAxisRaw("Horizontal"), 4f * Time.deltaTime);
        PurrRunner.current.SetInput(new Aim { turn = turn });
    }
}
```
{% endcode %}

In simulated code, take it as a parameter. The turret now speeds up and slows down smoothly:

{% code title="Turret.cs" %}
```csharp
public class Turret : SimulatedIdentity
{
    public float speed = 90f;

    [Simulate]
    void Turn(in Aim aim)                   // the owner's input
    {
        transform.Rotate(0f, aim.turn * speed * Match.deltaTime, 0f);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
Create a script that extends `SimulatedInput`:

{% code title="steps.gd" %}
```gdscript
class_name Steps
extends SimulatedInput

var move := Vector2.ZERO
```
{% endcode %}

Fill it from an ordinary node:

{% code title="controls.gd" %}
```gdscript
extends Node

var steps := Steps.new()


func _process(delta: float) -> void:
	var wanted := Input.get_vector("move_left", "move_right", "move_forward", "move_back")
	steps.move = steps.move.move_toward(wanted, 6.0 * delta)
	Purr.set_input(steps)
```
{% endcode %}

In simulated code, take it as a parameter. The character now speeds up and slows down smoothly:

{% code title="mover.gd" %}
```gdscript
class_name Mover
extends SimulatedIdentity

@export var speed := 5.0


#@simulate
func _move(delta: float, steps: Steps) -> void:
	position += Vector3(steps.move.x, 0.0, steps.move.y) * speed * delta
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Create a struct that implements `IInput`, fill it from an ordinary node, and take it as a parameter in simulated code. The character now speeds up and slows down smoothly:

{% code title="Steps.cs" %}
```csharp
public struct Steps : IInput
{
    public Vector2 Move;
}
```
{% endcode %}

{% code title="Controls.cs" %}
```csharp
// Every frame, on the player's own machine
public partial class Controls : Node
{
    Vector2 move;

    public override void _Process(double delta)
    {
        Vector2 wanted = Input.GetVector("move_left", "move_right", "move_forward", "move_back");
        move = move.MoveToward(wanted, 6f * (float)delta);
        Session.SetInput(new Steps { Move = move });
    }
}
```
{% endcode %}

{% code title="Mover.cs" %}
```csharp
public partial class Mover : SimulatedIdentity
{
    [Export] public float Speed = 5f;

    [Simulate]
    void Move(in Steps steps) => Position += new Vector3(steps.Move.X, 0f, steps.Move.Y) * Speed * Match.DeltaTime;
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
`Controls` above is custom input already. Besides `sample`, your page can fill its fields with `sim.setInput`.
{% endtab %}
{% tab title="Unreal" %}
Create a struct that derives from `FMatchInput`, fill it in `Tick`, and take it as a parameter in simulated code. The turret now speeds up and slows down smoothly:

{% code title="Turret.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Turret.generated.h"

USTRUCT()
struct FAim : public FMatchInput
{
	GENERATED_BODY()

	UPROPERTY() float Turn = 0;
};

UCLASS()
class ATurret : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 90;
	float Eased = 0;                                    // no UPROPERTY: this machine's own

	virtual void Tick(float DeltaSeconds) override;     // every frame, on this machine

	SIMULATE(WithOwner) void Turn(const FAim& Aim);     // every tick, with the owner's input
};
```
{% endcode %}

{% code title="Turret.cpp" %}
```cpp
#include "Turret.h"

#include "GameFramework/PlayerController.h"

void ATurret::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	const APlayerController* Player = GetWorld()->GetFirstPlayerController();
	if (!IsOwner() || !Player) return;
	const float Wanted = Player->IsInputKeyDown(EKeys::D) - Player->IsInputKeyDown(EKeys::A);
	Eased = FMath::FInterpConstantTo(Eased, Wanted, DeltaSeconds, 4);
	FAim Aim;
	Aim.Turn = Eased;
	Session::SetInput(Aim);
}

void ATurret::Turn(const FAim& Aim)
{
	AddActorWorldRotation(FRotator(0, Aim.Turn * Speed * Match::DeltaTime(), 0));
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

You can still read keys as well. For more, see [Your own input type](your-own-input.md).

## Input or a command

Use input for what a player does in the world. For a button in a menu, send a [command](../../simulated-code/commands.md) instead.

| Use | For | Examples |
|---|---|---|
| **Input** | Movement, and actions that need exact timing | Moving, aiming, jumping, picking up, kicking a ball |
| **A command** | Choices that can wait a tick or two | Buying an item, picking a team, a ping on the map |

## Good to know

* **A key press counts for one tick,** not one frame. If a player taps a key between two ticks, the next tick still sees it. For very short taps and long holds, see [Taps, holds and late input](presses-and-holds.md).
* **A [view](../../simulated-code/views.md) reads the local player's input,** no matter who owns the object.

{% tabs %}
{% tab title="Unity" %}
* **To skip objects that nobody owns,** mark the method `[Simulate, With<Owner>]`.
* **`GetAxis` isn't smoothed.** It returns the same value as `GetAxisRaw`.
* **`Camera.main` is the owner's camera** in simulated code. It is read once per tick.
{% endtab %}
{% tab title="Godot C#" %}
* **To skip nodes that nobody owns,** mark the method `[Simulate, With<Owner>]`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
* **Only one gamepad per machine works.** A second one is ignored.
{% endtab %}
{% endtabs %}

## Next

* [Keys, buttons and actions](keys-and-buttons.md): everything you can read from the keyboard, mouse and gamepad.
* [Camera, pointer and touch](camera-and-pointer.md): aim with the mouse, and read fingers on a touch screen.
* [Taps, holds and late input](presses-and-holds.md): count presses and holds reliably.
* [Your own input type](your-own-input.md): other ways to fill it, and how other machines guess its values.
