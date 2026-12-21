---
description: How simulated code reads each player's keys, buttons, sticks and pointer, and why every machine sees the same input.
---

# Input

Your simulated code reads the players' input, and you write no networking for it. Every tick, each player's input is
sent to the match. A guest predicts its own movement straight away, so the game feels responsive. If that input
reaches the server after the server already ran the tick, the guest rolls back to the server's result and carries on
from there.

Use input for anything the player steers continuously: moving, turning, aiming, holding a button. For a one-off
request that can just as well happen a tick or two later, such as buying an item, send a
[command](../../simulated-code/commands.md) instead and check the price and the balance when the server runs it.

## Whose input it is

A simulated method that runs for an object reads the input of **the player who owns that object**, on every machine.
An object nobody owns reads **the host's** input.

So the same line of code, run on every machine, reads the same player's keys everywhere. Here is an object that the
owner moves or turns:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Turret : SimulatedIdentity
{
    public float speed = 90f;

    [Simulate, With(typeof(Owner))]
    void OnTick()                                    // reads the owner's keys, mouse and camera
    {
        transform.Rotate(0f, Input.GetAxisRaw("Horizontal") * speed * Match.deltaTime, 0f);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="mover.gd" %}
```gdscript
class_name Mover
extends SimulatedIdentity

@export var speed := 5.0


func _ready() -> void:
	Simulated.on(tick, _move)


func _move(delta: float) -> void:                    # reads the owner's actions
	var input := Input.get_vector("move_left", "move_right", "move_forward", "move_back")
	position += Vector3(input.x, 0.0, input.y) * speed * delta
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Mover.cs" %}
```csharp
public partial class Mover : SimulatedIdentity
{
    [Export] public float Speed = 5f;

    [Simulate, With(typeof(Owner))]
    void Move()                                      // reads the owner's actions
    {
        Vector2 input = Input.GetVector("move_left", "move_right", "move_forward", "move_back");
        Position += new Vector3(input.X, 0f, input.Y) * Speed * Match.DeltaTime;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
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
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Three.js" %}
In Three.js, input is a class that extends `Input`. Its `sample` method reads this tick's devices into its fields, on
the player's own machine, and only those fields are sent. A `@simulate` method that takes the input as a parameter,
like `move` above, gets the owner's. An input's fields are numbers, booleans, vectors and the like. Text, lists, maps
and sets are refused (`PTS0001`).

Save this as `controls.ts`:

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

[Your own input type](your-own-input.md) covers input classes in full.
{% endtab %}
{% endtabs %}

In a game for one player, the owner is simply that player. In a game for several, give each player's object its owner
when you create it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Spawner : SimulatedIdentity
{
    public Turret turretPrefab;

    [On<Events.PlayerJoined>]
    void AddPlayer(Events.PlayerJoined joined)
    {
        var turret = Instantiate(turretPrefab);
        turret.GiveOwnership(joined.player);         // their input turns it
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="spawner.gd" %}
```gdscript
class_name Spawner
extends SimulatedIdentity

@export var player_scene: PackedScene


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _join)


func _join(player: int) -> void:
	var body := player_scene.instantiate() as Mover
	body.give_ownership(player)                      # their input moves it
	add_sibling(body)
```
{% endcode %}

`player_scene` is a scene whose root node has `mover.gd` on it. Set it on the spawner in the Inspector.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Spawner.cs" %}
```csharp
public partial class Spawner : SimulatedIdentity
{
    [Export] public PackedScene PlayerScene;

    [On<Events.PlayerJoined>]
    void AddPlayer(Events.PlayerJoined joined)
    {
        var body = PlayerScene.Instantiate<Mover>();
        body.GiveOwnership(joined.Player);           // their input moves it
        AddSibling(body);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="spawner.ts" %}
```ts
import { Events, on, Simulated, Vec3 } from "@purrnet/cheetah";
import { Mover } from "./mover.js";

export class Spawner extends Simulated {
    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        Mover.spawn({ position: Vec3.zero, owner: e.player });      // their input moves it
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

Owners and spawning are covered in [Spawning, owners and finding objects](../../simulated-code/spawning.md).

### Input in a view

A view method, code that only shows things on this machine, reads **this machine's** input, as it is this frame. It
never changes the match, so it doesn't need anyone else's. See [What only this machine shows](../../simulated-code/views.md).

{% tabs %}
{% tab title="Unity" %}
A view method is a `[View]` method.

In simulated code, give a method that reads input `[With(typeof(Owner))]` so it runs for owned objects. Where a method
reads input and nothing says whose, the compiler gives a hint (PCS0935).
{% endtab %}
{% tab title="Godot" %}
A view method is `_process`.
{% endtab %}
{% tab title="Godot C#" %}
A view method is a `[View]` method, or an unmarked `_Process`.

In simulated code, give a method that reads input `[With(typeof(Owner))]` so it runs for owned objects. Where a method
reads input and nothing says whose, the compiler gives a hint (PCS0935).
{% endtab %}
{% tab title="Three.js" %}
A view method is a `@view` method.
{% endtab %}
{% endtabs %}

## Input or a command

Input is sampled every tick and is meant for things that happen at a particular instant or that last while a button is
held. A menu button that changes the match sends a [command](../../simulated-code/commands.md) instead.

Between the two, ask whether the action only makes sense at one exact tick:

- **A kick** only makes sense at the instant the foot meets the ball. Keep it in input.
- **A survey ping** can wait a little. Send one reliable command per press from your local controls, as in the cheer
  example on the commands page, and check ownership, range and cooldown when the command runs. A delayed ping then
  simply uses the player's position at that later tick.

Input can arrive late, and a very short tap can even be lost. [Taps, holds and late input](presses-and-holds.md)
explains when that happens and how to write code that copes.

## Where the simulation differs

Reading input in simulated code looks like reading it anywhere else in your engine, with two differences:

- **A tick, not a frame.** A key going down is true for one tick. A tap that starts and ends between two ticks reaches
  the next local sample.
- **Whose input.** Elsewhere in your engine, input is this machine's. In simulated code it is the owner's, on every
  machine.

{% tabs %}
{% tab title="Unity" %}
A few more differences in Unity:

- **No easing on `GetAxis`.** It reads as `GetAxisRaw`.
- **A joystick's axes use Unity's Windows Xbox pad numbering** on every machine when you read them through the legacy
  Input Manager: X and Y for the left stick, the 3rd axis for both triggers, the 4th and 5th for the right stick, the
  6th and 7th for the d-pad, and the 9th and 10th for each trigger on its own. Off Windows, Unity numbers some axes
  differently per driver (on macOS the right stick is typically the 3rd and 4th; on Linux the triggers are the 3rd and
  6th). Use the Input System package for gamepads that work the same on every platform.
- **The camera's answers belong to a tick**: they are what the owner's machine worked out in the frame its input was
  taken.
- **A finger lifts the way a key does**: it is seen going up on the tick after it lifted. On that tick it comes after
  the fingers still on the screen, so when the first finger lifts while a second one holds, `GetTouch(0)` is the
  second. Canceled reads as Ended. A tap within one tick reads Began, then Ended on the tick after.
- **A key field holds only the keys it was given by name.** One set on an object that purr's build never saw (from an
  asset bundle, for example) is never held.
{% endtab %}
{% tab title="Godot / Godot C#" %}
One more difference in Godot:

- **One pad per machine.** A second gamepad on the same machine isn't read.
{% endtab %}
{% endtabs %}

## In this section

1. [Keys, buttons and actions](keys-and-buttons.md): what simulated code reads straight from the keyboard, mouse and
   gamepad, and what it refuses.
2. [The camera, the pointer and touch](camera-and-pointer.md): aiming through the owner's camera, and fingers on a
   touch screen.
3. [Your own input type](your-own-input.md): an input struct or class filled once a tick, or set from your own script.
4. [Taps, holds and late input](presses-and-holds.md): what can happen to a press on its way to the server, and how to
   count presses and holds reliably.
