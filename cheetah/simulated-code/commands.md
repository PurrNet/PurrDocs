---
description: Send a command from a button, a menu or a test to change the match, and decide which players may send it.
---

# Commands: changing the match from UI

Your buttons, menus and chat boxes run only on one player's machine. They can read the match, but they can't change it directly. To change it, they send a **command**.

A command is a method of a simulated class (a class that is part of the match). You call it from your UI, and it runs in the match.

## Write a command

This racer can be claimed, renamed and cheered for:

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/5C3n--WSLAM" when="available" %}

```csharp
using PurrNet;
using PurrNet.Cheetah;

public partial class Racer : SimulatedIdentity
{
    public string displayName = "Player";
    public bool taken;
    public int cheers;
    public PlayerID lastCheer;

    // Only the player who owns this racer may rename it
    [Command, WithOwnership]
    public void Rename(string newName)
    {
        if (newName.Length == 0 || newName.Length > 16) return;
        displayName = newName;
    }

    // Any player may take a racer nobody has taken
    [Command]
    public void Claim([Sender] PlayerID sender = default)
    {
        if (taken) return;
        taken = true;
        GiveOwnership(sender);
    }

    // Any player may cheer, and the racer keeps who did last
    [Command]
    public void Cheer([Sender] PlayerID sender = default)
    {
        cheers++;
        lastCheer = sender;
    }
}
```

- `[Command]` makes the method a command.
- `[WithOwnership]` lets only the racer's owner send it. The *owner* is the player whose input moves the object.
- `[Sender] PlayerID sender = default` lets any player send it, and tells you who did.

`[Sender]` comes from `PurrNet.Cheetah`. `PlayerID` needs `using PurrNet;`, even in a standalone project.
{% endtab %}
{% tab title="Godot" %}
{% code title="racer.gd" %}
```gdscript
class_name Racer
extends SimulatedIdentity

var display_name := "Player"
var taken := false
var cheers := 0
var last_cheer := 0


#@command @with_ownership   # Only the player who owns this racer may rename it
func rename(new_name: String) -> void:
	if new_name.length() == 0 or new_name.length() > 16:
		return
	display_name = new_name


#@command @sender   # Any player, and the first parameter says who
func claim(sender: int) -> void:
	if taken:
		return
	taken = true
	give_ownership(sender)


#@command @sender
func cheer(sender: int) -> void:
	cheers += 1
	last_cheer = sender
```
{% endcode %}

- `#@command` makes the function below it a command.
- `@with_ownership` lets only the racer's owner send it. The *owner* is the player whose input moves the node.
- `@sender` lets any player send it. The function's first parameter tells you who did.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Racer.cs" %}
```csharp
public partial class Racer : SimulatedIdentity
{
    public string DisplayName = "Player";
    public bool Taken;
    public int Cheers;
    public PlayerID LastCheer;

    // Only the player who owns this racer may rename it
    [Command, WithOwnership]
    public void Rename(string newName)
    {
        if (newName.Length == 0 || newName.Length > 16) return;
        DisplayName = newName;
    }

    // Any player may take a racer nobody has taken
    [Command]
    public void Claim([Sender] PlayerID sender = default)
    {
        if (Taken) return;
        Taken = true;
        GiveOwnership(sender);
    }

    // Any player may cheer, and the racer keeps who did last
    [Command]
    public void Cheer([Sender] PlayerID sender = default)
    {
        Cheers++;
        LastCheer = sender;
    }
}
```
{% endcode %}

- `[Command]` makes the method a command.
- `[WithOwnership]` lets only the racer's owner send it. The *owner* is the player whose input moves the node.
- `[Sender] PlayerID sender = default` lets any player send it, and tells you who did.
{% endtab %}
{% tab title="Three.js" %}
{% code title="racer.ts" %}
```ts
import { command, noPlayer, Simulated, withOwnership, type i32, type PlayerID, type Sender } from "@purrnet/cheetah";

export class Racer extends Simulated {
    displayName = "Player";
    taken = false;
    cheers: i32 = 0;
    lastCheer: PlayerID = noPlayer;

    // Only the player who owns this racer may rename it
    @command @withOwnership rename(newName: string) {
        if (newName.length === 0 || newName.length > 16) return;
        this.displayName = newName;
    }

    // Any player may take a racer nobody has taken
    @command claim(sender?: Sender) {
        if (this.taken) return;
        this.taken = true;
        this.giveOwnership(sender!);
    }

    // Any player may cheer, and the racer keeps who did last
    @command cheer(sender?: Sender) {
        this.cheers += 1;
        this.lastCheer = sender!;
    }
}
```
{% endcode %}

- `@command` makes the method a command.
- `@withOwnership` lets only the racer's owner send it. The *owner* is the player whose input moves the object.
- `sender?: Sender` lets any player send it, and tells you who did.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Racer.h" %}
```cpp
UCLASS()
class ARacer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() FString DisplayName = TEXT("Player");
	UPROPERTY() bool bTaken = false;
	UPROPERTY() int32 Cheers = 0;
	UPROPERTY() FPlayerID LastCheer;

	COMMAND(WithOwnership) void Rename(const FString& NewName);  // Only the player who owns this racer
	COMMAND(WithSender) void Claim(FPlayerID Sender);             // Any player may take a racer nobody has taken
	COMMAND(WithSender) void Cheer(FPlayerID Sender);             // Any player, and the racer keeps who did last
};
```
{% endcode %}

{% code title="Racer.cpp" %}
```cpp
void ARacer::Rename(const FString& NewName)
{
	if (NewName.Len() == 0 || NewName.Len() > 16) return;
	DisplayName = NewName;
}

void ARacer::Claim(FPlayerID Sender)
{
	if (bTaken) return;
	bTaken = true;
	GiveOwnership(Sender);
}

void ARacer::Cheer(FPlayerID Sender)
{
	Cheers++;
	LastCheer = Sender;
}
```
{% endcode %}

- `COMMAND(WithOwnership)` lets only the racer's owner send it. The *owner* is the player whose input moves the Actor.
- `COMMAND(WithSender)` lets any player send it. Its first parameter is an `FPlayerID`, the player who sent it.

In a Blueprint, a command is a Custom Event followed by a **Match Command** node. Its **With Ownership** box lets only the owner send it, and its **Sender** output is the player. See [Blueprints](../unreal/blueprints.md).
{% endtab %}
{% endtabs %}

The racer starts in the scene with no owner. The first player to claim it becomes its owner, and from then on only they can rename it.

## Send it from a button

Call the command from your HUD, and leave the sender out. The match fills it in.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Hud : MonoBehaviour
{
    public Racer racer;

    public void OnRenameClicked(string text) => racer.Rename(text);
    public void OnClaimClicked() => racer.Claim();
    public void OnCheerClicked() => racer.Cheer();
}
```

Call the command as a method of the object.
{% endtab %}
{% tab title="Godot" %}
{% code title="hud.gd" %}
```gdscript
extends CanvasLayer

@export var racer: Racer


func _on_rename_pressed(text: String) -> void:
	Simulated.send_command(racer.rename, [text])


func _on_claim_pressed() -> void:
	Simulated.send_command(racer.claim, [])


func _on_cheer_pressed() -> void:
	Simulated.send_command(racer.cheer, [])
```
{% endcode %}

`Simulated.send_command` takes the function without parentheses (`racer.claim`), then an array of its values.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Hud.cs" %}
```csharp
public partial class Hud : CanvasLayer
{
    [Export] public Racer Racer;

    public void OnRenameClicked(string text) => Racer.Rename(text);
    public void OnClaimClicked() => Racer.Claim();
    public void OnCheerClicked() => Racer.Cheer();
}
```
{% endcode %}

Call the command as a method of the object. The command, its class and the types it takes must be `public` or `internal`.
{% endtab %}
{% tab title="Three.js" %}
{% code title="hud.ts" %}
```ts
import type { Simulation } from "@purrnet/cheetah";
import { Racer } from "./racer.js";

export function onRenameClicked(sim: Simulation, text: string) {
    const mine = sim.entities(Racer).find((racer) => racer.isOwner);
    mine?.rename(text);
}

export function onCheerClicked(sim: Simulation) {
    for (const racer of sim.entities(Racer)) racer.cheer();
}
```
{% endcode %}

The page gets the object from `sim.entities(Racer)`, and calls the command as a method of it.
{% endtab %}
{% tab title="Unreal" %}
{% code title="RacerHud.cpp" %}
```cpp
void URacerHud::OnRenameClicked(const FString& Text) { Racer->SendCommand<&ARacer::Rename>(Text); }
void URacerHud::OnClaimClicked() { Racer->SendCommand<&ARacer::Claim>(); }   // who sent it, the match knows
void URacerHud::OnCheerClicked() { Racer->SendCommand<&ARacer::Cheer>(); }
```
{% endcode %}

`SendCommand` names the method and takes its values. The compiler checks both. Don't call `Racer->Rename(Text)` directly: that runs it only on this machine and changes nothing in the match.

In a Blueprint, call the Custom Event that has the **Match Command** node, from any graph or a widget.
{% endtab %}
{% endtabs %}

The change doesn't happen on that line. The call goes to the server, which picks the *tick* it runs on. A tick is a fixed step of the match's time. Read the result from the match later, for example in your HUD each frame.

## Choose who may send it

Every command must say who may send it. One that doesn't gives an error when you build.

| Who | Use it for | Example |
|---|---|---|
| Only the owner of the object (see [Ownership](ownership.md)) | What a player does to their own things | Rename their racer |
| Any player, and you get the sender | Acting on something that isn't theirs yet | Claim a free racer |

**Always check what you receive.** A cheater can send any command, with any values. That's why `Claim` checks that the racer is free, and `Rename` checks the length of the name.

A command can be sent and still change nothing, because your own check stopped it. For example, a claim can arrive after someone else took the racer.

## Commands or input

- **For a control the player holds**, such as a throttle, use [input](../world/input/README.md). The match reads it every tick.
- **For a single action**, such as switching tracks, send one command when the player presses the button.
- **For voice chat or a cursor**, which no rule of the game depends on, send a [packet](../multiplayer/packets.md). It needs a version newer than 0.58.0.

Don't send a command every frame (see [Limits](#limits)).

## What a command can carry

{% tabs %}
{% tab title="Unity" %}
| You can send | You can't send |
|---|---|
| Numbers, bools, enums, text, vectors | Maps and sets |
| An entity | A list whose elements hold text or another list |
| Your game's `ScriptableObject` assets | |
| From plain C#: a struct, a list or an array | |

For example, send several orders as a `List<Order>`, where each order has a public item ID and quantity.
{% endtab %}
{% tab title="Godot" %}
| You can send | You can't send (PGD0055) |
|---|---|
| Numbers, bools, `String`, vectors | `Array[String]`, `PackedStringArray` |
| A node of a simulated script (its entity) | Arrays or dictionaries inside each other |
| Typed arrays of plain values: `Array[int]`, `PackedInt32Array` | |
{% endtab %}
{% tab title="Godot C#" %}
| You can send | You can't send |
|---|---|
| Numbers, bools, enums, text | A map or a set |
| `Vector2`, `Vector3`, `Quaternion`, `Color` | A list whose elements hold text or collections |
| A `PlayerID`, an `Entity`, a node of a simulated class (its entity) | |
| A struct with fields and auto-properties | |
| A list or array of plain values: `List<int>`, `List<BuildOrder>` | |
{% endtab %}
{% tab title="Three.js" %}
| You can send | You can't send |
|---|---|
| Numbers, `i32`, booleans, `string`, `Vec2`, `Vec3`, `Quat` | A `Map` or a `Set` |
| Numeric enums, including `const enum` | `string[]` |
| A player, an entity | A list of structs that hold text or another list |
| A struct of those values | |
| A list of those values or structs | |

Use the enum type everywhere. For example, pass `CellKind.Mirror` to a parameter of type `CellKind`, and store it in a `CellKind` field or a `CellKind[]`. An `i32` and an enum are different types, even when their numbers match.
{% endtab %}
{% tab title="Unreal" %}
You can send:

- Numbers, `bool`, enums, `FString`, `FVector`, `FVector2D`, `FRotator`, `FQuat`
- An `FPlayerID` or a simulated Actor
- A `TArray` of any of those, except `FString`
- A `USTRUCT` of your game whose fields are numbers, `bool`, enums, vectors, Actors or such structs
- A `TArray` of those structs

Not available yet, and each gives an error that names it:

- A `TArray<FString>`: send one `FString`, or a command for each
- A struct that derives from another, or holds text or an array
- A `TSubclassOf`: send an enum
- A map or a set
{% endtab %}
{% endtabs %}

## When two players press the same button

Two players can click a shared switch at nearly the same moment. Without a check, the second click undoes the first.

Give the switch a revision number that goes up with each change. The button sends the revision the player saw. The match accepts the first request for that revision and ignores later ones:

{% tabs %}
{% tab title="Unity" %}
{% code title="RouteSwitch.cs" %}
```csharp
using PurrNet;
using PurrNet.Cheetah;

public partial class RouteSwitch : SimulatedIdentity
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
var stale_requests := 0


#@command @sender
func flip(sender: int, expected: int) -> void:
	if expected != revision:
		stale_requests += 1
		return
	diverted = not diverted
	last_operator = sender
	revision += 1
```
{% endcode %}

Put one `RouteSwitch` with no owner on the board. Attach this plain script to a `Button` and assign the switch to `route`. Both players use the same button, each on their own screen:

{% code title="route_button.gd" %}
```gdscript
extends Button

@export var route: RouteSwitch
var displayed_revision := 0


func _process(_delta: float) -> void:
	displayed_revision = route.revision
	text = "Flip %s | revision %d | last operator %d | stale requests %d" % [
		"diverted" if route.diverted else "straight",
		displayed_revision, route.last_operator, route.stale_requests]


func _pressed() -> void:
	if not Simulated.send_command(route.flip, [displayed_revision]):
		push_error("Could not send the switch request")
```
{% endcode %}

`true` means the request was sent. The match decides whether to accept it.

For example, both players send revision 0, and player 2's request runs first. The board shows the diverted route, revision 1 and last operator 2. When player 1's request runs, only `stale_requests` changes, to 1. That counter is shared by the whole board: it counts ignored requests from either player.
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
Declare the command `COMMAND(WithSender) void Flip(FPlayerID Sender, int32 Expected);`. Compare `Expected` with the switch's revision, and add 1 to the revision when you accept.

From a button, send `Route->SendCommand<&ARouteSwitch::Flip>(DisplayedRevision)`.
{% endtab %}
{% endtabs %}

Keep the revision going up when a round resets. A late click from the previous round then can't match a new one.

To test it with two players:

1. Have both send revision 0.
2. Wait for revision 1 on both machines, with a deadline.
3. Check that both show the diverted route and the same operator.
4. Send revision 0 again, then revision 1, from the same player.
5. Check that both machines are at revision 2, with the original route back.

## Details

### How a command runs

The server chooses the tick and fills in the player who sent the command. In a match where every client has the full world, the clients run the same command on that same tick.

When the match [hides state from players](../multiplayer/hiding-state.md), only the server runs the command. Each client receives the results it is allowed to see.

A command can also change who sees what. For example, a player's hand of cards can be shown to everyone when they fold. See the card table in [Hiding state from players](../multiplayer/hiding-state.md#audiences-of-several-players).

### When a button works on screen but the server says no

A player's screen shows a prediction, a little ahead of what the server has confirmed. For example, a client shows tick 90, when a stone stops. The server is still on tick 87. A launch sent now can run on tick 88 and fail the "is it still moving?" check. The request doesn't wait for tick 90. It can also run later, if delivery takes time or an earlier ordered command is missing.

- **Turns.** Enable the button on a [verified event](events.md#play-a-sound-or-an-effect) that announces the turn. Still check the sender, turn and phase in the command: two players can act on the same confirmed state.
- **Scene changes.** A guest can see a new object while the server is still in the previous scene. A command to that object can arrive before the object exists. Wait until the new scene and the object are confirmed.
- **Steps of a shared job.** Send the job's round, ticket and step with each request. Ignore an old ticket or step, report a busy machine separately, and advance the step on success. A second request for the same step then does nothing.
- **Retries.** Retry a busy request only while that same step is current, with a deadline. A fixed delay alone can't tell you whether the first request succeeded.

To find out why a request was turned down, record the requested step and the client's predicted and verified ticks when it sends. Compare them with the server's tick, sender, current step and reason. A count of rejections alone can't tell a busy machine from a step another player already took.

### More about sending

{% tabs %}
{% tab title="Unity" %}
- A `[View]` method and a PlayMode test can also send commands.
- If the object has no entity in the match, or no game is running, the call sends nothing. The Console says why, once for each command.
{% endtab %}
{% tab title="Godot" %}
- You can send from any plain script, including `_process`.
- Simulated code can't send a command (PGD0072). Call a shared helper instead.
- **A planning phase.** Let ticks continue, and skip combat in your tick handler while a simulated `planning` flag is set. Players can still give orders and undo them.
- **A stopped clock.** Commands also run when [`Match.time_scale`](time-scale.md) is zero. Tick handlers still run too, with a scaled delta of zero.
- **Looking at recorded ticks.** Use `Purr.pause()` for local time travel.
{% endtab %}
{% tab title="Godot C#" %}
A private or protected command gives an error where plain code calls it (PGC0008).
{% endtab %}
{% tab title="Three.js" %}
- The match can also supply physics components and `PurrAnimator` as command parameters. Make those optional, and put them before the sender.
- A `Simulated` parameter such as `ballot: Ballot` is a reference that the caller sends, so check it in the match.
- If the command always acts on the same entity's ballot, put `cast(choice: i32)` on `Ballot` with `@command @withOwnership`. Then call `entity.ballot.cast(choice)` on the page.
{% endtab %}
{% tab title="Unreal" %}
- A command of a simulated component is sent the same way: `Hero->Health->SendCommand<&UHealth::Refill>(5)`.
- In a Blueprint, you can also call a C++ `COMMAND(WithSender) UFUNCTION(BlueprintCallable)`. The call sends it.
- Sending a command when no match runs, or to an Actor that has left it, is an error.
- If a player who isn't the owner sends a `WithOwnership` command, the server drops it.

The Unreal sample's HUD sends its arena's `Restart` this way:

```cpp
void AArenaHud::Restart()
{
	for (AArena* Arena : TActorRange<AArena>(GetWorld())) Arena->SendCommand<&AArena::Restart>();
}
```
{% endtab %}
{% endtabs %}

### More about the sender

To change something of the sender's own, such as their coins, [get their object](player-objects.md).

{% tabs %}
{% tab title="Unity" %}
- Put `[Sender]` last, after the values the caller passes. C# wants a parameter with a default after the others.
- The `= default` lets plain code leave it out. If a caller passes something there, it isn't sent: the match always fills in the real sender.
{% endtab %}
{% tab title="Godot" %}
Keep the `taken` check, even if you also check `owner_id`. When two claims run in one tick, both can read the previous owner. The first claim sets `taken` at once, so the second one sees it and returns. For a swap you can repeat, use a [revision](#when-two-players-press-the-same-button) instead.
{% endtab %}
{% tab title="Godot C#" %}
- Put `[Sender]` last, after the values the caller passes. C# wants a parameter with a default after the others.
- The `= default` lets plain code leave it out. If a caller passes something there, it isn't sent: the match always fills in the real sender.
{% endtab %}
{% tab title="Three.js" %}
Put the sender last and make it optional, `sender?: Sender`. The page then calls the command with the values alone. Write `sender: Sender` when only the match calls it.
{% endtab %}
{% tab title="Unreal" %}
The sender comes first: `void Restart(FPlayerID Sender, int32 Health)`. Whoever sends the command leaves it out, and the match fills it in.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
### What a command sees of its own object

A command works on a copy of its own object until it returns. If it sets `ready = true` and passes `this` to a helper, the helper sees the new value. A `FindAll<T>()` loop still sees the old value for that player.

To count ready players, count the caller yourself and skip it in the loop. Or count everyone in the next tick.

### Two commands in the same tick

Two commands can run in one tick. If the first calls `AddComponent(new Note { ... })`, the note is added at the end of that tick. The second command still finds no note with `TryGetComponent`.

For a purchase that counts at once, calculate the remaining balance before you add the note. For a separate purchase, wait until the note exists and check it again in the purchase handler.
{% endtab %}
{% endtabs %}

### Limits

Each player can have up to 32 unsent commands waiting per channel. Sending one every frame can fill that queue before the match advances.

A headless test can run hundreds of frames between ticks. Send the request once, then wait for its result in the match, with a timeout.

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
| PGD0072 | Simulated code calls a command | Call a shared helper |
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

## Next

- [Get a player's object](player-objects.md): take the coins of who clicked **Buy**.
- [Ownership](ownership.md): who owns what, and how to hand objects over.
- [Events](events.md): tell other objects what happened.
- [Showing the match on screen](views.md): read the match in a HUD.
