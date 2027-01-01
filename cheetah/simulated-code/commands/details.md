---
description: What a command can carry, two players pressing the same button, commands that arrive too late, and errors.
---

# More about commands

Start with [Commands](../commands.md), which shows how to write one and send it from a button. This page is for looking things up.

## What a command can carry

{% tabs %}
{% tab title="Unity" %}
| You can send | You can't send |
|---|---|
| Numbers, bools, enums, text, vectors | Maps and sets |
| Another simulated object, or its `PurrRigidbody` | A list whose elements hold text or another list |
| Your game's `ScriptableObject` assets | |
| From an ordinary script: a struct, a list or an array | |

For example, send several orders as a `List<Order>`, where each order has an item ID and a quantity.

To limit a number, give its parameter a range: `[Clamp(1, 10)] int count`.
{% endtab %}
{% tab title="Godot" %}
| You can send | You can't send (PGD0055) |
|---|---|
| Numbers, bools, `String`, vectors | `Array[String]`, `PackedStringArray` |
| Another simulated node | Arrays or dictionaries inside each other |
| Typed arrays of plain values: `Array[int]`, `PackedInt32Array` | |
{% endtab %}
{% tab title="Godot C#" %}
| You can send | You can't send |
|---|---|
| Numbers, bools, enums, text | A map or a set |
| `Vector2`, `Vector3`, `Quaternion`, `Color` | A list whose elements hold text or collections |
| A `PlayerID`, or another simulated node | |
| A struct with fields and auto-properties | |
| A list or array of plain values: `List<int>`, `List<BuildOrder>` | |

To limit a number, give its parameter a range: `[Clamp(1, 10)] int count`.
{% endtab %}
{% tab title="Three.js" %}
| You can send | You can't send |
|---|---|
| Numbers, `i32`, booleans, `string`, `Vec2`, `Vec3`, `Quat` | A `Map` or a `Set` |
| Numeric enums, including `const enum` | `string[]` |
| A player, or another simulated object | A list of structs that hold text or another list |
| A struct of those values | |
| A list of those values or structs | |

Use the enum type everywhere. For example, pass `CellKind.Mirror` to a parameter of type `CellKind`, and store it in a `CellKind` field or a `CellKind[]`.
{% endtab %}
{% tab title="Unreal" %}
| You can send | You can't send |
|---|---|
| Numbers, `bool`, enums, `FString`, vectors, rotations, colors | A `TMap` or a `TSet` |
| An `FPlayerID` or a simulated Actor | A `TArray` whose elements hold text or another `TArray` |
| Your own `USTRUCT` with those | |
| A `TArray` of those, also inside a `USTRUCT` | |

For example, send several orders as a `TArray<FOrder>`, where each order has an item and a quantity.
{% endtab %}
{% endtabs %}

## When two players press the same button

Two players can click a shared switch at nearly the same moment. Without a check, the second click undoes the first.

To prevent that, count the changes in a `revision` number. The button sends the revision that the player sees. The first click changes the switch and the revision, so the second click no longer matches and does nothing:

{% tabs %}
{% tab title="Unity" %}
{% code title="RouteSwitch.cs" %}
```csharp
public class RouteSwitch : SimulatedIdentity
{
    public int revision;
    public bool diverted;
    public PlayerID lastOperator;

    [Command]
    public void Flip(int expected, [Sender] PlayerID sender = default)
    {
        if (expected != revision) return;
        diverted = !diverted;
        lastOperator = sender;
        revision++;
    }
}
```
{% endcode %}

From a button, call `route.Flip(displayedRevision)`.
{% endtab %}
{% tab title="Godot" %}
{% code title="route_switch.gd" %}
```gdscript
class_name RouteSwitch
extends SimulatedIdentity

var revision := 0
var diverted := false
var last_operator := 0


#@command @sender
func flip(sender: int, expected: int) -> void:
	if expected != revision:
		return
	diverted = not diverted
	last_operator = sender
	revision += 1
```
{% endcode %}

Put this ordinary script on a `Button`, and assign the switch to `route`:

{% code title="route_button.gd" %}
```gdscript
extends Button

@export var route: RouteSwitch
var displayed_revision := 0


func _process(_delta: float) -> void:
	displayed_revision = route.revision
	text = "Diverted" if route.diverted else "Straight"


func _pressed() -> void:
	if not Simulated.send_command(route.flip, [displayed_revision]):
		push_error("Could not send the switch request")
```
{% endcode %}

`send_command` returns `true` when the command was sent. The match can still ignore it.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="RouteSwitch.cs" %}
```csharp
public partial class RouteSwitch : SimulatedIdentity
{
    public int Revision;
    public bool Diverted;
    public PlayerID LastOperator;

    [Command]
    public void Flip(int expected, [Sender] PlayerID sender = default)
    {
        if (expected != Revision) return;
        Diverted = !Diverted;
        LastOperator = sender;
        Revision++;
    }
}
```
{% endcode %}

From a button, call `route.Flip(displayedRevision)`.
{% endtab %}
{% tab title="Three.js" %}
{% code title="route-switch.ts" %}
```ts
import { command, noPlayer, Simulated, type i32, type PlayerID, type Sender } from "@purrnet/cheetah";

export class RouteSwitch extends Simulated {
    revision: i32 = 0;
    diverted = false;
    lastOperator: PlayerID = noPlayer;

    @command flip(expected: i32, sender?: Sender) {
        if (expected !== this.revision) return;
        this.diverted = !this.diverted;
        this.lastOperator = sender!;
        this.revision += 1;
    }
}
```
{% endcode %}

From a button, call `route.flip(displayedRevision)`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="RouteSwitch.h" %}
```cpp
UCLASS()
class ARouteSwitch : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Revision = 0;
	UPROPERTY() bool bDiverted = false;
	UPROPERTY() FPlayerID LastOperator;

	COMMAND(WithSender) void Flip(FPlayerID Sender, int32 Expected)
	{
		if (Expected != Revision) return;
		bDiverted = !bDiverted;
		LastOperator = Sender;
		Revision++;
	}
};
```
{% endcode %}

From a button, call `Route->SendCommand<&ARouteSwitch::Flip>(DisplayedRevision)`.
{% endtab %}
{% endtabs %}

Don't reset the revision when a new round starts. Otherwise, a late click from the last round could match again.

## When a command arrives too late

A player's screen is a little ahead of the server. For example, a player sees a stone stop and launches it right away, but on the server the stone is still moving. The command fails the "is it still moving?" check, and nothing happens.

* **For turns,** wait until the server confirms the new turn before you turn on the button. Use a [verified event](../events.md#play-a-sound-or-an-effect). Still check the sender and the turn in the command.
* **For scene changes,** wait until the server confirms the new scene. A command to an object that doesn't exist yet on the server does nothing.
* **For a job with several steps,** send the step number with the command, and move to the next step when it succeeds. A second command for the same step then does nothing.

## Who runs a command

The server runs every command. A player's machine runs it too, unless the command uses something [hidden from that player](../../multiplayer/hiding-state.md). That player only receives the results they are allowed to see.

In a game that hides information, a command's values can be private too, such as who reported whom. Mark the command as secret, and the other players never receive them:

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
[Command, Secret]
public void Report(PlayerID player, [Sender] PlayerID sender = default)
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
#@command @sender @secret
func report(sender: int, player: int) -> void:
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@command @secret report(player: PlayerID, sender?: Sender) { }
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
COMMAND(WithSender, Secret) void Report(FPlayerID Sender, FPlayerID Player);
```
{% endtab %}
{% endtabs %}

## Many commands

You can send many commands in a row, for example one for each wall of a blueprint. They all arrive, in the order you sent them. The match runs up to 16 of a player's commands each tick, and the others wait for the next ticks.

A command that you send when this machine isn't in a match is lost, and you get an error.

{% tabs %}
{% tab title="Unity / Godot C#" %}
If two commands run in the same tick, the second one can't find a component that the first one added with `AddComponent`. Store what the second one needs to check in a field instead.
{% endtab %}
{% tab title="Three.js" %}
A command can also take physics components and `PurrAnimator` as parameters. The match fills them in, so make them optional and put them before the sender.
{% endtab %}
{% tab title="Unreal" %}
Send a command of a simulated component through the component: `Hero->Health->SendCommand<&UHealth::Refill>(5)`.
{% endtab %}
{% endtabs %}

## If you get an error

{% tabs %}
{% tab title="Unity" %}
| Error | What happened | Fix |
|---|---|---|
| PCS0036 | A `[Command]` has neither `[Sender]` nor `[WithOwnership]` | Add one. The quick fix adds `[Sender] PlayerID sender = default` |
| PCS0506 | Plain C# writes a field that is part of the match | Move the write into a `[Command]` and call it there. If only this machine needs the field, make it `[Local]` |
{% endtab %}
{% tab title="Godot" %}
| Error | What happened | Fix |
|---|---|---|
| PGD0097 | `#@command` has neither `@sender` nor `@with_ownership` | Add one of them |
| PGD0096 | `@rpc` on a simulated script | Write `#@command` above the function instead |
| PGD0072 | Simulated code calls a command | Move the code into a function that both can call |
{% endtab %}
{% tab title="Godot C#" %}
| Error | What happened | Fix |
|---|---|---|
| PCS0036 | A `[Command]` has neither `[Sender]` nor `[WithOwnership]` | Add one. The quick fix adds `[Sender] PlayerID sender = default` |
| PGC0005 | Godot's `[Rpc]` on a simulated class | Write a `[Command]` |
| PGC0004 | `SetMultiplayerAuthority(...)` in simulated code | Use `GiveOwnership(player)` and `RemoveOwnership()` |
| PGC0008 | Plain code calls a command that is private or protected, or whose class or parameter types are | Make them `public` or `internal` |
{% endtab %}
{% tab title="Three.js" %}
| Error | What happened | Fix |
|---|---|---|
| PTS0004 | A `@command` has neither a last `sender: Sender` nor `@withOwnership` | Add one |
| PWB0015, when the line runs | The page sets a field of a simulated class, or calls `spawn`, `findAll` or `destroy` | Read with `sim.entities(Racer)`, and send a command to change the match |

The page and the match share TypeScript declarations. That's why lines that give PWB0015 can pass both Vite and `tsc`.
{% endtab %}
{% tab title="Unreal" %}
| Error | What happened | Fix |
|---|---|---|
| PUE0003 | A `COMMAND()` has neither `WithOwnership` nor `WithSender` | Write `COMMAND(WithOwnership)`, or `COMMAND(WithSender)` with an `FPlayerID Sender` first, and check it before acting |
| PUE0006 | `Tick` or a local handler calls a command directly | Send it with `SendCommand` |
| PUE0002 | A command is `virtual` | Have it call a virtual method |
{% endtab %}
{% endtabs %}
