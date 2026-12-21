---
description: Define an input type of your own, fill it from the devices once a tick or from your own script every frame, and control how guesses treat each field.
---

# Your own input type

Sometimes reading keys one by one isn't enough. You may want to read a stick and a button together, send where the mouse
points, or send a value your own code works out: mouse look with your own smoothing, an on-screen joystick, an aim
assist. For that, you give the game an input type of your own. The player's machine fills it, the match sends it, and
your simulated methods receive the owner's copy every tick.

There are two ways to fill it, and you can combine them:

- **From the devices, once a tick**, in a sample method on the input itself.
- **From your own script, every frame**, by handing the match the latest values.

## Filling it from the devices

{% tabs %}
{% tab title="Unity / Godot C# / Three.js" %}
The player's machine fills your input from its `Devices` once a tick. The match sends it, and hands it to a tick method
of each object that player owns.

Each button has three readings:

- `pressed`: held at any time since the last tick;
- `down`: going down this tick;
- `up`: going up this tick.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
An input is a struct that implements `IInput`, with a `Sample` method:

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

    [Simulate, With(typeof(Owner))]
    void Kick(in Aim aim)                                   // the owner's Aim, that tick
    {
        aimedAt = aim.at;
        if (aim.kick) kicks++;
    }
}
```
{% endcode %}

`Devices` has the `keyboard` (each key by its position: `w`, `space`, `leftShift`, `upArrow`, `digit1`...), the `mouse`
(`left`, `right`, `middle`, `position`, `delta`, `scroll`), the first `gamepad`, the `touchscreen` and the `pointer`.
{% endtab %}
{% tab title="Godot C#" %}
An input is a struct that implements `IInput`, with a `Sample` method:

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

    [Simulate, With<Owner>]
    void Kick(in Aim aim)                                   // the owner's Aim, that tick
    {
        AimedAt = aim.At;
        if (aim.Kick) Kicks++;
    }
}
```
{% endcode %}

`Devices` has the `keyboard` (each key by its position: `w`, `space`, `upArrow`, `digit1`...) and the `mouse` (`left`,
`right`, `middle`, `position`, `delta`). `Sample` may read the Input Map too, the way a tick method does
(`Input.GetVector("left", "right", "up", "down")`). A `Sample` that reads only Godot's `Input` takes no parameter:
`public void Sample()`.
{% endtab %}
{% tab title="Three.js" %}
An input is a class that extends `Input`, with a `sample` method:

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

| You read | What it is |
|---|---|
| `devices.keyboard.w`, `space`, `leftShift`, `upArrow`, `digit1`, `f1`, `numpad0` and the rest | A key, by its position on the keyboard |
| `devices.mouse.left`, `right`, `middle`, `back`, `forward`; `position`, `delta`, `scroll` | The mouse's buttons; its position on the game's element in pixels from the bottom left, how far it moved, and the wheel |
| `devices.gamepad.leftStick`, `rightStick`, `leftTrigger`, `rightTrigger`, `buttonSouth` and the rest, `dpad.up`, `connected` | The first gamepad, by the standard mapping |
| `devices.pointer.position`, `delta`, `press`, `touch` | The mouse or the first finger, and whether it is a touch |

With the `canvas` option of `Simulation.load`, the mouse, touches and the screen's size are measured on that element,
and keys typed into the page's own fields (`input`, `textarea`, `select`) stay with the page.

In `sample`, two taps of Space or two left clicks on consecutive ticks each give a `down`, even when `pressed` stays
true across both ticks. Holding the button gives one `down`, even when the keyboard auto-repeats. Several presses
before the same sample share one boolean, so use a [command](../../simulated-code/commands.md) per action if each one
must count.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
{% hint style="info" %}
In GDScript, an input has no sample method of its own. Fill it from a plain script, as the next section shows. Your
simulated code can also read the Input Map directly: see [Keys, buttons and actions](keys-and-buttons.md).
{% endhint %}
{% endtab %}
{% endtabs %}

## Filling it from your own script

When a value is worked out by your own code (mouse look with your own smoothing, an on-screen joystick, an aim assist),
that code sets the input itself, every frame. First, say what the input holds:

{% tabs %}
{% tab title="Unity" %}
{% code title="PlayerControls.cs" %}
```csharp
using PurrNet.Cheetah.Unity;                            // PurrRunner

public struct PlayerInput : IInput
{
    [Absolute] public float yaw;                        // where they face: a guess keeps it
    public Vector2 move;
    [DontPredict] public bool jump;                     // a guess lets go of it at once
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

The struct and the plain MonoBehaviour that fills it live in the same file here. `[Absolute]` and `[DontPredict]` are
explained [below](#how-a-guest-guesses-other-players-input).
{% endtab %}
{% tab title="Godot" %}
Say what the input holds in a script of its own:

{% code title="aim.gd" %}
```gdscript
class_name Aim
extends SimulatedInput

var yaw := 0.0
var move := Vector2.ZERO
var jump := false


func _init() -> void:
	Simulated.absolute(yaw)                             # where they face: a guess keeps it
	Simulated.dont_predict(jump)                        # a guess lets go of it at once
```
{% endcode %}

A plain script fills one and hands it over each frame:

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

`Simulated.absolute` and `Simulated.dont_predict` are explained [below](#how-a-guest-guesses-other-players-input).
{% endtab %}
{% tab title="Godot C#" %}
{% code title="PlayerControls.cs" %}
```csharp
public struct PlayerInput : IInput
{
    [Absolute] public float Yaw;                        // where they face: a guess keeps it
    public Vector2 Move;
    [DontPredict] public bool Jump;                     // a guess lets go of it at once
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

The struct and the plain node that fills it live in the same file here. `[Absolute]` and `[DontPredict]` are explained
[below](#how-a-guest-guesses-other-players-input).
{% endtab %}
{% tab title="Three.js" %}
Declare the input and the simulated class that uses it:

{% code title="walker.ts" %}
```ts
import { absolute, dontPredict, Events, type i32, Input, Match, on, Quat, simulate, Simulated, Vec2, Vec3 } from "@purrnet/cheetah";

export class PlayerInput extends Input {
    @absolute yaw = 0;                                  // where they face: a guess keeps it
    move = Vec2.zero;
    @dontPredict jump = false;                          // a guess lets go of it at once
}

export class Walker extends Simulated {
    speed = 5;
    jumps: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) { Walker.spawn({ owner: e.player }); }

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

The page fills one and hands it over each frame:

{% code title="main.ts" %}
```ts
import { Simulation, Vec2 } from "@purrnet/cheetah";
import { game } from "./game/game.js";
import { PlayerInput } from "./walker.js";

const sim = await Simulation.load(game);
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

Each tick, `sample(devices)` starts with the values the page last submitted through `sim.setInput(input)`. Changes made
inside `sample` apply to that tick only. To keep something between key presses, such as a selected lane, store it on
the page and submit it with `sim.setInput` when it changes.

`@absolute` and `@dontPredict` are explained [below](#how-a-guest-guesses-other-players-input).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
Simulated code takes the input as a parameter:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Walker : SimulatedIdentity
{
    public float speed = 5f;
    public int jumps;

    [Simulate, With(typeof(Owner))]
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

A handler of the node's own signals takes the input the same way, after the signal's own parameters, and either one can
hand it on to a helper. The input's own functions can be called too, as long as all they read is its fields.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Walker.cs" %}
```csharp
public partial class Walker : SimulatedIdentity
{
    public float Speed = 5f;
    public int Jumps;

    [Simulate, With<Owner>]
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

### Both at once

{% tabs %}
{% tab title="Unity / Godot C# / Three.js" %}
To have the input also read the devices itself, give it a sample method as [above](#filling-it-from-the-devices). It
runs once a tick on the player's machine, after the values you set: the fields hold your values, and the sample method
can change them.
{% endtab %}
{% tab title="Godot" %}
In GDScript, the plain script that calls `Purr.set_input` is where you read devices, and your simulated code can read
the Input Map beside the input.
{% endtab %}
{% endtabs %}

## Rules for setting input

- **The last value you set is what every tick sends**, until you set another. So set totals (the yaw so far), not how
  far the mouse moved this frame: a tick can span several frames, and a frame can span several ticks.
- **During a match, a bool stays true until it is sampled locally.** A sample belongs to a tick, so if your player
  object spawns later, it can't read that earlier sample. To accept a tap during loading, keep it in your local
  controls until your own player object is ready, then submit it once. Clear the pending tap if you leave. To test
  startup, log the value on the object's first tick as well as in the frame where you pressed the button.
- **A game has one input type**, made of numbers, bools, vectors and enums. Simulated code can still read the devices
  beside it.

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
- **The first local sample uses the values still held when the match starts.** A press released in the menu before the
  match starts doesn't carry over. A tap during connection can reach a tick before the first frame that shows your
  player.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
- `SetInput` with any other struct sets nothing, and the Console says which struct the game's input is.
{% endtab %}
{% tab title="Godot" %}
- A field can be a node of the match too (`var target: Player`), and a field whose name starts with `_` stays on this
  machine.
- `Purr.set_input` with an input the running game doesn't have returns `false`, and the Output panel says which one it
  has.
{% endtab %}
{% tab title="Godot C#" %}
- `SetInput` with an input the running game doesn't have sets nothing, and the Output panel says which one it has.
{% endtab %}
{% tab title="Three.js" %}
- The fields are copied, so you can keep one object and change it, as `main.ts` does above.
- If a press and its release both happen while frames have stopped, changing the object alone loses the press. Call
  `sim.setInput(input)` when the press happens. A later call with `false` still leaves that press in the next local
  sample. For keyboard or mouse input, `sample` can also read the button's `down` directly.
- A local sample can still reach the host late. Use a [command](../../simulated-code/commands.md) for an action that
  must count.
- `setInput` with anything else throws, and says which class the game's input is.
{% endtab %}
{% endtabs %}

## How a guest guesses other players' input

A guest doesn't wait for other players' input before it moves their objects. It predicts that input from their last
samples, so their objects keep moving smoothly. Each field of your input tells the guess what to do:

- **An ordinary field** is kept for 0.15 seconds, then goes back to its default, as if the player let go. That way a
  held button doesn't stay held for ever in the guess.
- **An absolute field** is kept however long the guess goes on. Use it for a field that says where or which: where the
  player faces, a point in the world, the weapon they chose.
- **A field marked not to predict** goes back to its default at once. Use it for a one-tick action such as a jump, so
  other players don't see it held down.

{% tabs %}
{% tab title="Unity" %}
Mark fields with `[Absolute]` and `[DontPredict]`.
{% endtab %}
{% tab title="Godot" %}
Mark fields with `Simulated.absolute(field)` and `Simulated.dont_predict(field)` in the input's `_init`.
{% endtab %}
{% tab title="Godot C#" %}
Mark fields with `[Absolute]` and `[DontPredict]`.
{% endtab %}
{% tab title="Three.js" %}
Mark fields with `@absolute` and `@dontPredict`.
{% endtab %}
{% endtabs %}

These rules only apply while a guest predicts another player's input. They never expire input on the server. Choosing
the right marking for a held button matters more than it looks: [Taps, holds and late input](presses-and-holds.md)
shows what goes wrong with the wrong one.
