---
description: Send your own values as player input, such as a camera angle, a smoothed stick or an on-screen joystick.
---

# Your own input type

Use your own input type when a key press isn't enough: the direction a player looks, a smoothed stick, an on-screen joystick or an aim assist. You calculate the values in an ordinary script, and simulated code takes them as a parameter.

## Write an input

This is the input of a first-person character. It has the direction they look, how they move, and a jump:

{% tabs %}
{% tab title="Unity" %}
{% code title="PlayerControls.cs" %}
```csharp
using PurrNet.Cheetah.Unity;

public struct PlayerInput : IInput
{
    [Absolute] public float yaw;
    public Vector2 move;
    [Accumulate] public bool jump;
}

// Every frame, on the player's own machine
public class PlayerControls : MonoBehaviour
{
    float yaw;

    void Update()
    {
        yaw += Input.GetAxisRaw("Mouse X");
        PurrRunner.current.SetInput(new PlayerInput
        {
            yaw = yaw,
            move = new Vector2(
                Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical")),
            jump = Input.GetKeyDown(KeyCode.Space),
        });
    }
}
```
{% endcode %}

{% code title="Walker.cs" %}
```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 5f;
    public int jumps;

    [Simulate]
    void Walk(in PlayerInput input)
    {
        Quaternion facing = Quaternion.Euler(0f, input.yaw, 0f);
        Vector3 way = facing * new Vector3(input.move.x, 0f, input.move.y);
        transform.localPosition += way * speed * Match.deltaTime;
        transform.localRotation = facing;
        if (input.jump) jumps++;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% code title="player_input.gd" %}
```gdscript
class_name PlayerInput
extends SimulatedInput

#@absolute
var yaw := 0.0
var move := Vector2.ZERO
#@accumulate
var jump := false
```
{% endcode %}

Fill it from an ordinary node:

{% code title="player_controls.gd" %}
```gdscript
extends Node

var input := PlayerInput.new()


func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseMotion:
		input.yaw -= event.relative.x * 0.005
	if event.is_action_pressed("ui_accept"):
		input.jump = true


func _process(_delta: float) -> void:
	input.move = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	Purr.set_input(input)
```
{% endcode %}

{% code title="walker.gd" %}
```gdscript
class_name Walker
extends SimulatedIdentity

@export var speed := 5.0
var jumps := 0


#@simulate
func _walk(delta: float, input: PlayerInput) -> void:
	quaternion = Quaternion(Vector3.UP, input.yaw)
	var way := quaternion * Vector3(input.move.x, 0.0, input.move.y)
	position += way * speed * delta
	if input.jump:
		jumps += 1
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="PlayerControls.cs" %}
```csharp
public struct PlayerInput : IInput
{
    [Absolute] public float Yaw;
    public Vector2 Move;
    [Accumulate] public bool Jump;
}

// Every frame, on the player's own machine
public partial class PlayerControls : Node
{
    float yaw;

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event is InputEventMouseMotion moved)
            yaw -= moved.Relative.X * 0.005f;
    }

    public override void _Process(double delta)
    {
        Session.SetInput(new PlayerInput
        {
            Yaw = yaw,
            Move = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down"),
            Jump = Input.IsActionJustPressed("ui_accept"),
        });
    }
}
```
{% endcode %}

{% code title="Walker.cs" %}
```csharp
public partial class Walker : SimulatedIdentity
{
    [Export] public float Speed = 5f;
    public int Jumps;

    [Simulate]
    void Walk(in PlayerInput input)
    {
        Quaternion = new Quaternion(Vector3.Up, input.Yaw);
        Vector3 way = Quaternion * new Vector3(input.Move.X, 0f, input.Move.Y);
        Position += way * Speed * Match.DeltaTime;
        if (input.Jump) Jumps++;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="walker.ts" %}
```ts
import {
    absolute, accumulate, type i32, Input, Match, Quat, simulate, Simulated, Vec2, Vec3,
} from "@purrnet/cheetah";

export class PlayerInput extends Input {
    @absolute yaw = 0;
    move = Vec2.zero;
    @accumulate jump = false;
}

export class Walker extends Simulated {
    speed = 5;
    jumps: i32 = 0;

    @simulate walk(input: PlayerInput) {
        this.rotation = Quat.euler(0, input.yaw, 0);
        const way = this.rotation.rotate(new Vec3(input.move.x, 0, input.move.y));
        this.position = this.position.add(way.scale(this.speed * Match.deltaTime));
        if (input.jump) this.jumps++;
    }
}
```
{% endcode %}

Fill it from the page. `joystick` is your own on-screen joystick here:

{% code title="controls.ts" %}
```ts
import { type Simulation, Vec2 } from "@purrnet/cheetah";
import { PlayerInput } from "./walker.js";

const input = new PlayerInput();
export const joystick = { x: 0, y: 0 };

addEventListener("mousemove", (e) => { input.yaw -= e.movementX * 0.005; });
addEventListener("mousedown", () => { input.jump = true; });

// Call it every frame, before sim.frame()
export function sendInput(sim: Simulation) {
    input.move = new Vec2(joystick.x, joystick.y);
    sim.setInput(input);
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Pilot.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Pilot.generated.h"

USTRUCT(BlueprintType)
struct FPilotInput : public FMatchInput
{
	GENERATED_BODY()

	UPROPERTY(BlueprintReadWrite, meta = (Absolute)) float Yaw = 0;
	UPROPERTY(BlueprintReadWrite) FVector2D Move = FVector2D::ZeroVector;
	UPROPERTY(BlueprintReadWrite, meta = (Accumulate)) bool bJump = false;
};

UCLASS()
class APilot : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 500;
	UPROPERTY() int32 Jumps = 0;

	virtual void Tick(float DeltaSeconds) override;

	SIMULATE(WithOwner) void Fly(const FPilotInput& In);
};
```
{% endcode %}

`Tick` fills it every frame, on the player's own machine:

{% code title="Pilot.cpp" %}
```cpp
#include "Pilot.h"

#include "GameFramework/PlayerController.h"

void APilot::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	const APlayerController* Player = GetWorld()->GetFirstPlayerController();
	if (!IsOwner() || !Player) return;

	FPilotInput In;
	In.Yaw = Player->GetControlRotation().Yaw;
	In.Move.X = Player->IsInputKeyDown(EKeys::W) - Player->IsInputKeyDown(EKeys::S);
	In.Move.Y = Player->IsInputKeyDown(EKeys::D) - Player->IsInputKeyDown(EKeys::A);
	In.bJump = Player->WasInputKeyJustPressed(EKeys::SpaceBar);
	Session::SetInput(In);
}

void APilot::Fly(const FPilotInput& In)
{
	const FRotator Facing(0, In.Yaw, 0);
	const FVector Way = Facing.RotateVector(FVector(In.Move.X, In.Move.Y, 0));
	AddActorWorldOffset(Way * Speed * Match::DeltaTime());
	SetActorRotation(Facing);
	if (In.bJump) Jumps++;
}
```
{% endcode %}

In a Blueprint, fill it with **Set Input** in Event Tick, and read it with **Simulated Tick (Pilot Input)**.
{% endtab %}
{% endtabs %}

## Choose how each field is sent

Your machine sends one input per tick. It doesn't wait for the other players' input. When theirs is late, it guesses it, so their characters keep moving smoothly. Mark a field to say what should happen:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Field | What is sent | The guess for other players | Use it for |
|---|---|---|---|
| No mark | The last value you set | Keeps it for 0.15 seconds, then the default | Movement, held buttons |
| `[Absolute]` | The last value you set | Keeps it until a new one arrives | A direction, a target, the chosen weapon |
| `[Accumulate]` | The sum of what you set since the last tick | The default | A tap, mouse movement, the wheel |
| `[DontExtrapolate]` | The last value you set | The default | A button others should never see held too long |
{% endtab %}
{% tab title="Godot" %}
| Field | What is sent | The guess for other players | Use it for |
|---|---|---|---|
| No mark | The last value you set | Keeps it for 0.15 seconds, then the default | Movement, held buttons |
| `#@absolute` | The last value you set | Keeps it until a new one arrives | A direction, a target, the chosen weapon |
| `#@accumulate` | The sum of what you set since the last tick | The default | A tap, mouse movement, the wheel |
| `#@dont_extrapolate` | The last value you set | The default | A button others should never see held too long |

Write the mark on the line above the field.
{% endtab %}
{% tab title="Three.js" %}
| Field | What is sent | The guess for other players | Use it for |
|---|---|---|---|
| No mark | The last value you set | Keeps it for 0.15 seconds, then the default | Movement, held buttons |
| `@absolute` | The last value you set | Keeps it until a new one arrives | A direction, a target, the chosen weapon |
| `@accumulate` | The sum of what you set since the last tick | The default | A tap, mouse movement, the wheel |
| `@dontExtrapolate` | The last value you set | The default | A button others should never see held too long |
{% endtab %}
{% tab title="Unreal" %}
| Field | What is sent | The guess for other players | Use it for |
|---|---|---|---|
| No mark | The last value you set | Keeps it for 0.15 seconds, then the default | Movement, held buttons |
| `meta = (Absolute)` | The last value you set | Keeps it until a new one arrives | A direction, a target, the chosen weapon |
| `meta = (Accumulate)` | The sum of what you set since the last tick | The default | A tap, mouse movement, the wheel |
| `meta = (DontExtrapolate)` | The last value you set | The default | A button others should never see held too long |
{% endtab %}
{% endtabs %}

## Good to know

* **Send totals, not changes,** unless the field accumulates. A tick can be longer or shorter than a frame, so send the angle itself, not how far the mouse moved.
* **An input holds numbers, bools, vectors and enums.** It can't hold text or lists.
* **You can have several input types,** such as one for moving and one for aiming. See [More about your own input](your-own-input/details.md#use-several-input-types).
* **You can still read keys and buttons** in the same method.

## Next

* [More about your own input](your-own-input/details.md): several types, limits against cheaters, and your own guesses.
* [Taps, holds and late input](presses-and-holds.md): count presses and holds reliably.
* [VR heads and hands](vr.md): send tracked positions.
