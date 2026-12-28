---
description: Send your own values as input, read from the devices or worked out by your own script.
---

# Your own input type

Send your own values as player input: a stick and a button together, smoothed mouse look, an on-screen joystick or an aim assist.

You define an *input type* with the fields you want. The player's machine fills it. Your simulated methods receive the copy of the player who owns the object, once every *tick* (a fixed step of the match's time).

There are two ways to fill it:

| Fill it | When |
|---|---|
| [From the devices](#fill-it-from-the-devices), once a tick | You read keys, buttons, sticks or the mouse directly |
| [From your own script](#fill-it-from-your-own-script), every frame | Your own code works the value out: smoothing, a touch joystick, an aim assist |

You can also [use both](#use-both-at-once).

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
For Unreal, see [Input in Unreal](../../unreal/input.md), which shows input of your own with `Session::SetInput`.
{% endhint %}
{% endtab %}
{% endtabs %}

## Fill it from the devices

{% tabs %}
{% tab title="Unity" %}
Write a struct that implements `IInput`, with a `Sample` method. Then take it as a parameter in a `[Simulate]` method:

{% code title="Kicker.cs" %}
```csharp
public struct Aim : IInput
{
    public Vector2 at;
    public bool kick;

    void Sample(in Devices devices)
    {
        at = devices.mouse.position;
        kick = devices.keyboard.space.down || devices.mouse.left.down;
    }
}

public class Kicker : SimulatedIdentity
{
    public int kicks;
    public Vector2 aimedAt;

    [Simulate]
    void Kick(in Aim aim)                                   // the owner's Aim, that tick
    {
        aimedAt = aim.at;
        if (aim.kick) kicks++;
    }
}
```
{% endcode %}

`Sample` runs on the player's machine, once a tick. The match sends the fields for you.

`Devices` has:

* the `keyboard`, with each key by its position: `w`, `space`, `leftShift`, `upArrow`, `digit1`...
* the `mouse`: `left`, `right`, `middle`, `position`, `delta`, `scroll`
* the first `gamepad`
* the `touchscreen`
* the `pointer`
{% endtab %}
{% tab title="Godot" %}
{% hint style="info" %}
In GDScript, an input has no sample method. Fill it from a plain script, as the next section shows. Your simulated code can also read the Input Map directly: see [Keys, buttons and actions](keys-and-buttons.md).
{% endhint %}
{% endtab %}
{% tab title="Godot C#" %}
Write a struct that implements `IInput`, with a `Sample` method. Then take it as a parameter in a `[Simulate]` method:

{% code title="Kicker.cs" %}
```csharp
public struct Aim : IInput
{
    public Vector2 At;
    public bool Kick;

    public void Sample(Devices devices)
    {
        At = devices.mouse.position;
        Kick = devices.keyboard.space.down || devices.mouse.left.down;
    }
}

public partial class Kicker : SimulatedIdentity
{
    public int Kicks;
    public Vector2 AimedAt;

    [Simulate]
    void Kick(in Aim aim)                                   // the owner's Aim, that tick
    {
        AimedAt = aim.At;
        if (aim.Kick) Kicks++;
    }
}
```
{% endcode %}

`Sample` runs on the player's machine, once a tick. The match sends the fields for you.

`Devices` has:

* the `keyboard`, with each key by its position: `w`, `space`, `upArrow`, `digit1`...
* the `mouse`: `left`, `right`, `middle`, `position`, `delta`

`Sample` can read the Input Map too: `Input.GetVector("left", "right", "up", "down")`. If it reads only Godot's `Input`, it takes no parameter: `public void Sample()`.
{% endtab %}
{% tab title="Three.js" %}
Write a class that extends `Input`, with a `sample` method:

{% code title="aim.ts" %}
```ts
import { Input, Vec2, type Devices } from "@purrnet/cheetah";

export class Aim extends Input {
    at = Vec2.zero;
    kick = false;

    sample(devices: Devices) {
        const k = devices.keyboard;
        let x = devices.gamepad.leftStick.x;
        let y = devices.gamepad.leftStick.y;
        if (k.a.pressed) x = -1;
        if (k.d.pressed) x = 1;
        if (k.w.pressed) y = 1;
        if (k.s.pressed) y = -1;
        this.at = new Vec2(x, y);
        this.kick = k.space.down || devices.mouse.left.down;
    }
}
```
{% endcode %}

`sample` runs on the player's machine, once a tick. The match sends the fields for you. A `@simulate` method that takes an `Aim` as a parameter receives the owner's.

| You read | What it is |
|---|---|
| `devices.keyboard.w`, `space`, `leftShift`, `upArrow`, `digit1`, `f1`, `numpad0` and the rest | A key, by its position on the keyboard |
| `devices.mouse.left`, `right`, `middle`, `back`, `forward` | The mouse's buttons |
| `devices.mouse.position` | Its position on the game's element, in pixels from the bottom left |
| `devices.mouse.delta`, `scroll` | How far it moved, and the wheel |
| `devices.gamepad.leftStick`, `rightStick`, `leftTrigger`, `rightTrigger`, `buttonSouth` and the rest, `dpad.up`, `connected` | The first gamepad, by the standard mapping |
| `devices.pointer.position`, `delta`, `press`, `touch` | The mouse or the first finger, and whether it is a touch |
{% endtab %}
{% tab title="Unreal" %}
In Unreal, simulated code reads the devices itself, with `Input::`. See [Input in Unreal](../../unreal/input.md). For values that your own code works out, see the next section.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C# / Three.js" %}
Each button has three readings:

* `pressed`: held at any time since the last tick
* `down`: going down this tick
* `up`: going up this tick
{% endtab %}
{% endtabs %}

## Fill it from your own script

Here your own code sets the input every frame.

{% tabs %}
{% tab title="Unity" %}
**1. Say what the input holds, and fill it from a MonoBehaviour.** Both live in the same file here:

{% code title="PlayerControls.cs" %}
```csharp
using PurrNet.Cheetah.Unity;                            // PurrRunner

public struct PlayerInput : IInput
{
    [Absolute] public float yaw;                        // where they face: a guess keeps it
    public Vector2 move;
    [DontExtrapolate] public bool jump;                 // a guess lets go of it at once
}

public class PlayerControls : MonoBehaviour             // plain Unity, every frame
{
    float yaw;

    void Update()
    {
        yaw += Input.GetAxisRaw("Mouse X");
        PurrRunner.current.SetInput(new PlayerInput
        {
            yaw = yaw,
            move = new Vector2(Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical")),
            jump = Input.GetKey(KeyCode.Space),
        });
    }
}
```
{% endcode %}

* `SetInput` hands over the latest values, each frame.
* `[Absolute]` and `[DontExtrapolate]` say how other machines guess the field. They are explained [below](#how-a-guest-guesses-other-players-input).
{% endtab %}
{% tab title="Godot" %}
**1. Say what the input holds**, in a script of its own:

{% code title="aim.gd" %}
```gdscript
class_name Aim
extends SimulatedInput

var yaw := 0.0
var move := Vector2.ZERO
var jump := false


func _init() -> void:
	Simulated.absolute(yaw)                             # where they face: a guess keeps it
	Simulated.dont_extrapolate(jump)                    # a guess lets go of it at once
```
{% endcode %}

`Simulated.absolute` and `Simulated.dont_extrapolate` say how other machines guess the field. They are explained [below](#how-a-guest-guesses-other-players-input).

**2. Fill it from a plain script**, each frame:

{% code title="controls.gd" %}
```gdscript
extends Node                                            # plain Godot, every frame

var aim := Aim.new()


func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseMotion:
		aim.yaw -= event.relative.x * 0.005


func _process(_delta: float) -> void:
	aim.move = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	aim.jump = Input.is_action_pressed("ui_accept")
	Purr.set_input(aim)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
**1. Say what the input holds, and fill it from a plain node.** Both live in the same file here:

{% code title="PlayerControls.cs" %}
```csharp
public struct PlayerInput : IInput
{
    [Absolute] public float Yaw;                        // where they face: a guess keeps it
    public Vector2 Move;
    [DontExtrapolate] public bool Jump;                 // a guess lets go of it at once
}

public partial class PlayerControls : Node              // plain Godot, every frame
{
    float yaw;

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event is InputEventMouseMotion moved) yaw -= moved.Relative.X * 0.005f;
    }

    public override void _Process(double delta)
    {
        Session.SetInput(new PlayerInput
        {
            Yaw = yaw,
            Move = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down"),
            Jump = Input.IsActionPressed("ui_accept"),
        });
    }
}
```
{% endcode %}

* `SetInput` hands over the latest values, each frame.
* `[Absolute]` and `[DontExtrapolate]` say how other machines guess the field. They are explained [below](#how-a-guest-guesses-other-players-input).
{% endtab %}
{% tab title="Three.js" %}
**1. Declare the input, and the simulated class that uses it:**

{% code title="walker.ts" %}
```ts
import { absolute, dontExtrapolate, Events, type i32, Input, Match, on, Quat, simulate, Simulated, Vec2, Vec3 } from "@purrnet/cheetah";

export class PlayerInput extends Input {
    @absolute yaw = 0;                                  // where they face: a guess keeps it
    move = Vec2.zero;
    @dontExtrapolate jump = false;                      // a guess lets go of it at once
}

export class Walker extends Simulated {
    speed = 5;
    jumps: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        for (const theirs of Walker.findAll())
            if (theirs.owner === e.player) return;      // they came back, and still have it
        Walker.spawn({ owner: e.player });
    }

    @simulate walk(input: PlayerInput) {                // the owner's, on every machine
        const facing = Quat.euler(0, input.yaw, 0);
        const moved = facing.rotate(new Vec3(input.move.x, 0, input.move.y)).scale(this.speed * Match.deltaTime);
        this.position = this.position.add(moved);
        this.rotation = facing;
        if (input.jump) this.jumps++;
    }
}
```
{% endcode %}

`@absolute` and `@dontExtrapolate` say how other machines guess the field. They are explained [below](#how-a-guest-guesses-other-players-input).

**2. Fill it from the page**, each frame:

{% code title="main.ts" %}
```ts
import { Simulation, Vec2 } from "@purrnet/cheetah";
import { game } from "./game/game.js";
import { PlayerInput } from "./walker.js";

const sim = await Simulation.load(game, { start: true });
const input = new PlayerInput();
let stick = Vec2.zero;                                  // your on-screen joystick's
addEventListener("mousemove", e => { input.yaw -= e.movementX * 0.005; });
addEventListener("keydown", e => {
    if (e.code !== "Space" || e.repeat) return;
    input.jump = true;
    sim.setInput(input);                               // remember the press even if frames stop
    input.jump = false;                                // the next frame sends the release
});

function frame() {
    input.move = stick;
    sim.setInput(input);
    sim.frame();
    requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
Say what the input holds, in a `USTRUCT` that derives from `FMatchInput`:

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

	UPROPERTY(BlueprintReadWrite, meta = (Absolute)) float Yaw = 0;            // where they face: a guess keeps it
	UPROPERTY(BlueprintReadWrite) FVector2D Move = FVector2D::ZeroVector;
	UPROPERTY(BlueprintReadWrite, meta = (DontExtrapolate)) bool bJump = false;    // a guess lets go of it at once
};

UCLASS()
class APilot : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 500;
	UPROPERTY() int32 Jumps = 0;
	FVector2D Stick = FVector2D::ZeroVector;                                   // no UPROPERTY: this machine's own

	virtual void Tick(float DeltaSeconds) override;                            // plain Unreal, every frame

	SIMULATE(WithOwner) void Fly(const FPilotInput& In);                       // the owner's, on every machine
};
```
{% endcode %}

`Tick` fills it and hands it over each frame. `Fly` runs with it once a tick:

{% code title="Pilot.cpp" %}
```cpp
#include "Pilot.h"

#include "GameFramework/PlayerController.h"

void APilot::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	const APlayerController* Player = GetWorld()->GetFirstPlayerController();
	if (!IsOwner() || !Player) return;
	const FVector2D Wants(Player->IsInputKeyDown(EKeys::W) - Player->IsInputKeyDown(EKeys::S), Player->IsInputKeyDown(EKeys::D) - Player->IsInputKeyDown(EKeys::A));
	Stick = FMath::Vector2DInterpTo(Stick, Wants, DeltaSeconds, 8);
	FPilotInput In;
	In.Yaw = Player->GetControlRotation().Yaw;
	In.Move = Stick;
	In.bJump = Player->IsInputKeyDown(EKeys::SpaceBar);
	Session::SetInput(In);
}

void APilot::Fly(const FPilotInput& In)
{
	const FRotator Facing(0, In.Yaw, 0);
	AddActorWorldOffset(Facing.RotateVector(FVector(In.Move.X, In.Move.Y, 0)) * Speed * Match::DeltaTime());
	SetActorRotation(Facing);
	if (In.bJump) Jumps++;
}
```
{% endcode %}

In a Blueprint, use **Set Input** in Event Tick, and the event **Simulated Tick (Pilot Input)**.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
**2. Take the input as a parameter in simulated code:**

```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 5f;
    public int jumps;

    [Simulate]
    void OnTick(in PlayerInput input)                   // the owner's, on every machine
    {
        Quaternion facing = Quaternion.Euler(0f, input.yaw, 0f);
        transform.localPosition += facing * new Vector3(input.move.x, 0f, input.move.y) * speed * Match.deltaTime;
        transform.localRotation = facing;
        if (input.jump) jumps++;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
**3. Take the input as a parameter in simulated code:**

{% code title="walker.gd" %}
```gdscript
class_name Walker
extends SimulatedIdentity

@export var speed := 5.0
var jumps := 0


func _ready() -> void:
	Simulated.on(tick, _step)


func _step(delta: float, aim: Aim) -> void:             # the owner's, on every machine
	var facing := Quaternion(Vector3.UP, aim.yaw)
	position += facing * Vector3(aim.move.x, 0.0, aim.move.y) * speed * delta
	quaternion = facing
	if aim.jump:
		jumps += 1
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
**2. Take the input as a parameter in simulated code:**

{% code title="Walker.cs" %}
```csharp
public partial class Walker : SimulatedIdentity
{
    public float Speed = 5f;
    public int Jumps;

    [Simulate]
    void OnTick(in PlayerInput input)                   // the owner's, on every machine
    {
        Quaternion facing = new Quaternion(Vector3.Up, input.Yaw);
        Position += facing * new Vector3(input.Move.X, 0f, input.Move.Y) * Speed * Match.DeltaTime;
        Quaternion = facing;
        if (input.Jump) Jumps++;
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

### Two things to know

* **Set totals, not changes.** Every tick sends the last value you set. A tick can span several frames, and a frame can span several ticks. So send the yaw so far, not how far the mouse moved this frame.
* **A game has one input type.** Its fields are numbers, bools, vectors and enums. Simulated code can still read the devices beside it.

## Use both at once

{% tabs %}
{% tab title="Unity / Godot C# / Three.js" %}
Give the input a sample method as [above](#fill-it-from-the-devices), and set it from your script too. The sample method runs once a tick, after the values you set. Its fields already hold your values, and it can change them.
{% endtab %}
{% tab title="Godot" %}
Read the devices in the plain script that calls `Purr.set_input`. Your simulated code can also read the Input Map beside the input.
{% endtab %}
{% tab title="Unreal" %}
Set your input with `Session::SetInput`. Your simulated code can also read the devices beside it.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Three.js" %}
What `sample` changes lasts for that tick only. To keep something between key presses, such as a selected lane, store it on the page and submit it with `sim.setInput` when it changes.
{% endtab %}
{% endtabs %}

## How a guest guesses other players' input

A *guest* is a player who joined the match. Their machine doesn't wait for other players' input. It guesses it from the last values it received, so other players keep moving smoothly.

You choose how each field is guessed:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Field | The guess | Use it for |
|---|---|---|
| Ordinary | Keeps the value for 0.15 seconds, then goes back to the default, as if the player let go | Movement, most buttons |
| `[Absolute]` | Keeps the value until a new one arrives | Where or which: the direction a player faces, a point in the world, the chosen weapon |
| `[DontExtrapolate]` | Goes back to the default at once | A one-tick action, such as a jump |
{% endtab %}
{% tab title="Godot" %}
| Field | The guess | Use it for |
|---|---|---|
| Ordinary | Keeps the value for 0.15 seconds, then goes back to the default, as if the player let go | Movement, most buttons |
| `Simulated.absolute(field)` | Keeps the value until a new one arrives | Where or which: the direction a player faces, a point in the world, the chosen weapon |
| `Simulated.dont_extrapolate(field)` | Goes back to the default at once | A one-tick action, such as a jump |

Write the marks in the input's `_init`.
{% endtab %}
{% tab title="Three.js" %}
| Field | The guess | Use it for |
|---|---|---|
| Ordinary | Keeps the value for 0.15 seconds, then goes back to the default, as if the player let go | Movement, most buttons |
| `@absolute` | Keeps the value until a new one arrives | Where or which: the direction a player faces, a point in the world, the chosen weapon |
| `@dontExtrapolate` | Goes back to the default at once | A one-tick action, such as a jump |
{% endtab %}
{% tab title="Unreal" %}
| Field | The guess | Use it for |
|---|---|---|
| Ordinary | Keeps the value for 0.15 seconds, then goes back to the default, as if the player let go | Movement, most buttons |
| `meta = (Absolute)` | Keeps the value until a new one arrives | Where or which: the direction a player faces, a point in the world, the chosen weapon |
| `meta = (DontExtrapolate)` | Goes back to the default at once | A one-tick action, such as a jump |
{% endtab %}
{% endtabs %}

This only applies while a guest guesses another player's input. Input never times out on the server.

{% tabs %}
{% tab title="Unity" %}
### Write your own guess

Add an `Extrapolate` method to the input. It runs on other players' input before each guessed tick, and never on real input. This one fades their movement out, so they [overshoot less when they stop](../../multiplayer/settings.md#other-players-overshoot-when-they-stop):

```csharp
void Extrapolate()
{
    move *= 0.7f;       // lower: less overshoot, but shown further behind
}
```

It can only use the input's own fields.
{% endtab %}
{% tab title="Godot C#" %}
### Write your own guess

Add an `Extrapolate` method to the input. It runs on other players' input before each guessed tick, and never on real input. This one fades their movement out, so they [overshoot less when they stop](../../multiplayer/settings.md#other-players-overshoot-when-they-stop):

```csharp
public void Extrapolate()
{
    Move *= 0.7f;       // lower: less overshoot, but shown further behind
}
```

It can only use the input's own fields.
{% endtab %}
{% endtabs %}

For a held button, the wrong choice can show things that didn't happen. See [Taps, holds and late input](presses-and-holds.md).

## Details

* **During a match, a bool that you set to true stays true until the next tick reads it.** So a short tap between two ticks isn't lost.
* **A tap during loading isn't kept for you.** Each input belongs to one tick, so a player object that spawns later can't read it. To accept such a tap, keep it in your local controls and submit it once your player object is ready. Clear it if the player leaves.
* **To test startup**, log the value on the object's first tick, and in the frame where you pressed the button.

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
* **The first tick uses the values still held when the match starts.** A press released in the menu before that doesn't carry over. A tap while connecting can reach a tick before the first frame that shows your player.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* **`SetInput` with any other struct sets nothing.** The Console names the struct that the game uses.
{% endtab %}
{% tab title="Godot" %}
* **A field can also be a node of the match**: `var target: Player`.
* **A field whose name starts with `_`** stays on this machine.
* **`Purr.set_input` with an input the running game doesn't have** returns `false`. The Output panel names the one it has.
* **A handler of the node's own signals can take the input too**, after the signal's own parameters. Any handler can pass the input on to a helper.
* **You can call the input's own functions** in simulated code, if they read only its fields.
{% endtab %}
{% tab title="Godot C#" %}
* **`SetInput` with an input the running game doesn't have sets nothing.** The Output panel names the one it has.
{% endtab %}
{% tab title="Three.js" %}
* **The fields are copied.** You can keep one object and change it, as `main.ts` does above.
* **Submit a press when it happens.** If a press and its release both happen while frames have stopped, changing the object alone loses the press. Call `sim.setInput(input)` in the key handler. A later call with `false` still leaves that press for the next tick. For the keyboard or the mouse, `sample` can also read the button's `down`.
* **Input can still reach the host late.** Use a [command](../../simulated-code/commands.md) for an action that must count.
* **`setInput` with anything else throws.** The error names the class the game uses.
* **With the `canvas` option of `Simulation.load`**, the mouse, touches and the screen's size are measured on that element. Keys typed into the page's own fields (`input`, `textarea`, `select`) stay with the page.
* **Quick taps in `sample`**: two taps of Space or two left clicks on consecutive ticks each give a `down`, even when `pressed` stays true across both ticks. Holding the button gives one `down`, even when the keyboard auto-repeats.
* **Several presses within one tick count as one.** Use a [command](../../simulated-code/commands.md) per action if each one must count.
{% endtab %}
{% endtabs %}

## Next

* [Taps, holds and late input](presses-and-holds.md): count presses and holds reliably.
* [Keys, buttons and actions](keys-and-buttons.md): read devices without an input type.
* [Commands](../../simulated-code/commands.md): send a single request to the match.
