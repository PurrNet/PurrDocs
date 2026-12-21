---
description: Send a command from a button, a menu or a test to change the match, and decide which players may send it.
---

# Commands and ownership

Your buttons, menus, chat boxes and tests are this machine's code. They can read the match, but they can't change it on their own, because every machine has to agree on what happens in it. To change the match from them, you send a **command**.

A command is a method of a simulated class that this machine's code calls. The call doesn't run right away: it goes to the server, which chooses the tick it runs on and fills in the player who sent it. In a full-world match, the clients run the same command on that same tick. When the match [hides state from players](../multiplayer/hiding-state.md), only the server runs it, and each client receives the results it is allowed to see.

## Who may send a command

Every command says who may send it. There are two choices:

- **Only the owner** of the object it is called on (see [owners](spawning.md#owners)). Use this for what a player does to their own things, such as renaming their racer.
- **Any player**, with the sender handed to the command. Use this when someone may act on something that isn't theirs yet, such as claiming a free racer. Check the sender yourself before acting: a cheater can send any command, with any values.

A command that says neither is refused when you build.

{% tabs %}
{% tab title="Unity" %}
`[Sender]` comes from `PurrNet.Cheetah`. Import `PurrNet` too for `PlayerID`, even in a standalone project.
{% endtab %}
{% tab title="Unreal" %}
`COMMAND(WithOwnership)` is the first kind, and `COMMAND(WithSender)` the second: its first parameter is an
`FPlayerID`, the player who sent it. In a Blueprint, a command is a Custom Event followed by a **Match Command** node,
whose **With Ownership** box picks the first kind and whose **Sender** output is the player (see
[Blueprints](../unreal/blueprints.md)).
{% endtab %}
{% endtabs %}

Here a racer has one command of the first kind and two of the second:

{% tabs %}
{% tab title="Unity" %}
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


func _ready() -> void:
	Simulated.command(rename).with_ownership()    # Only the player who owns this racer may rename it
	Simulated.command(claim).with_sender()        # Any player, and the first parameter says who
	Simulated.command(cheer).with_sender()


func rename(new_name: String) -> void:
	if new_name.length() == 0 or new_name.length() > 16:
		return
	display_name = new_name


func claim(sender: int) -> void:
	if taken:
		return
	taken = true
	give_ownership(sender)


func cheer(sender: int) -> void:
	cheers += 1
	last_cheer = sender
```
{% endcode %}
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
{% endtab %}
{% endtabs %}

The racer starts as an unowned scene object. Because `Claim` takes the sender, any player can send it. It checks that the racer is still free before giving ownership to the sender, and from then on only that player can rename it. Note that `Rename` still checks the name it receives: the owner is allowed to send the command, but the values are whatever their machine put in.

{% tabs %}
{% tab title="Godot" %}
Keep the `taken` check even if you also check `owner_id`. When two claims run in one tick, both can read the previous owner. The first claim sets `taken` immediately, so the second one sees it and returns. For a repeatable swap, use a [revision](#two-players-changing-one-switch) instead.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
`[Sender] PlayerID sender = default` goes last, after the parameters the caller passes. With `= default`, plain code can leave it out, and C# puts a parameter with a default after the others. Whatever a caller passes there isn't sent: the match puts in the player who sent the command.
{% endtab %}
{% tab title="Three.js" %}
Write the sender as an optional last parameter, `sender?: Sender`, so the page calls the command with the values alone. Write it `sender: Sender` where only the match calls it.
{% endtab %}
{% tab title="Unreal" %}
The sender comes first in a `COMMAND(WithSender)`: `void Restart(FPlayerID Sender, int32 Health)`. Whoever sends the
command leaves it out, and the match puts in the player who sent it.
{% endtab %}
{% endtabs %}

## Sending a command from this machine's code

Call the command from plain code and leave the sender out. The call only queues a request: read the result in the match once it has been applied. A send that succeeds can still reach a handler whose game rules refuse it, like a claim that arrives after someone else took the racer.

{% tabs %}
{% tab title="Unity / Godot C#" %}
Call the command as a method of the object.
{% endtab %}
{% tab title="Godot" %}
From plain GDScript, pass the method and an array of arguments to `Simulated.send_command`. For example, use `Simulated.send_command(racer.claim, [])`. Pass `racer.claim` without parentheses and leave the sender out of the array. The match supplies it when it runs the command.

A successful send means the request was queued. Check the match state to see whether the racer was still free when the request arrived.
{% endtab %}
{% tab title="Three.js" %}
The page calls a command on an object it gets from `sim.entities(Racer)`, as a method of that object.
{% endtab %}
{% tab title="Unreal" %}
C++ can't turn a direct call into a command, so this machine's code sends one with `SendCommand`, naming the method
and giving its values: `Racer->SendCommand<&ARacer::Rename>(Text)`. The compiler checks the method and each value
against what it takes. Calling the method itself, `Racer->Rename(Text)`, runs it here and changes nothing in the match;
from `Tick` or a local handler, that call is refused (PUE0006).

A command of a simulated component is sent the same way: `Hero->Health->SendCommand<&UHealth::Refill>(5)`.

In a Blueprint, calling a Custom Event that has a **Match Command** node sends it, from any graph or a widget. So does
calling a C++ `COMMAND(WithSender) UFUNCTION(BlueprintCallable)`.
{% endtab %}
{% endtabs %}

A HUD for the racer:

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
{% endtab %}
{% tab title="Unreal" %}
{% code title="RacerHud.cpp" %}
```cpp
void URacerHud::OnRenameClicked(const FString& Text) { Racer->SendCommand<&ARacer::Rename>(Text); }
void URacerHud::OnClaimClicked() { Racer->SendCommand<&ARacer::Claim>(); }   // who sent it, the match knows
void URacerHud::OnCheerClicked() { Racer->SendCommand<&ARacer::Cheer>(); }
```
{% endcode %}

The Unreal sample's HUD sends its arena's `Restart` the same way:

```cpp
void AArenaHud::Restart()
{
	for (AArena* Arena : TActorRange<AArena>(GetWorld())) Arena->SendCommand<&AArena::Restart>();
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
A `[View]` method can call a command too, and so can a PlayMode test. On an object that has no entity in the match, or with no game running, the call sends nothing and the Console says why, once for each command.
{% endtab %}
{% tab title="Godot" %}
You can send from any plain script, including `_process`. Simulated code can't send a command: calling one there is refused with PGD0072. Call a shared helper instead.

For a planning phase, let ticks continue and skip combat in your tick handler while a simulated `planning` flag is set. Players can still issue orders and undo them. Setting [`Match.time_scale`](time-scale.md) to zero also lets commands through, but tick handlers still run with zero scaled delta. Use `Purr.pause()` for local time travel when inspecting recorded ticks.
{% endtab %}
{% tab title="Godot C#" %}
A command that plain code calls is `public` (or `internal`), and so are its class and the types it takes. A private or protected one is refused where it is called (PGC0008).
{% endtab %}
{% tab title="Three.js" %}
The match also supplies physics components and `PurrAnimator` as command parameters. Mark those optional, before the sender. A `Simulated` parameter such as `ballot: Ballot` is a reference the caller sends, so validate it in the match. If the command always acts on the same entity's ballot, put `cast(choice: i32)` on `Ballot` with `@command @withOwnership` and call `entity.ballot.cast(choice)` on the page.
{% endtab %}
{% tab title="Unreal" %}
Sending a command where no match runs, or to an Actor that has left it, is an error. One `WithOwnership` from a player
who isn't the owner is dropped by the server. A command can't be `virtual`: have it call a virtual method.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
### What the command sees of its own object

A command works on a copy of its own object until it returns. If the command sets `ready = true` and then calls a helper with `this`, the helper sees the new value through that reference. A `FindAll<T>()` loop still sees the stored value for that player. To count ready players, count the caller directly and skip its slot in the loop, or count everyone in the next tick.

### Two commands in the same tick

Two commands can run in the same tick. If the first calls `AddComponent(new Note { ... })`, the addition takes effect at the end of that tick. A second command can run after it and still find no note with `TryGetComponent`. For an immediate purchase, calculate the remaining balance before adding the note. For a separate purchase, wait until the note exists and check it again in the purchase handler.
{% endtab %}
{% endtabs %}

## What a command can carry

{% tabs %}
{% tab title="Unity" %}
Numbers, bools, enums, text, vectors, an entity, and your game's `ScriptableObject` assets. From plain C# you can also send a struct, a list or an array. For example, send several orders as a `List<Order>` with a public item ID and quantity per order. Keep the elements plain: they can't contain text or another list. Maps and sets can't be sent.
{% endtab %}
{% tab title="Godot" %}
Numbers, bools, `String`, vectors, a node of a simulated script (its entity), and typed arrays of plain values (`Array[int]`, `PackedInt32Array`). An `Array[String]`, a `PackedStringArray`, and arrays or dictionaries inside each other are refused (PGD0055).
{% endtab %}
{% tab title="Godot C#" %}
Numbers, bools, enums, text, `Vector2`, `Vector3`, `Quaternion`, `Color`, a `PlayerID`, an `Entity`, and a node of a simulated class (its entity). You can send a struct with fields and auto-properties, or an ordered list or array of plain values such as `List<int>` or `List<BuildOrder>`. Keep text and collections out of list elements. A map or set can't be sent.
{% endtab %}
{% tab title="Three.js" %}
Numbers, `i32`, numeric enums (including `const enum`), booleans, `string`, `Vec2`, `Vec3`, `Quat`, a player, an entity, and lists of those (not `string[]`). You can send a struct of those values or a list of structs. A struct inside a list can't contain text or another list.

Use the enum type throughout. For example, pass `CellKind.Mirror` to a parameter of type `CellKind` and store it in a `CellKind` field or a `CellKind[]`. An `i32` and an enum are distinct even when their numbers match. A `Map` or a `Set` can't be sent.
{% endtab %}
{% tab title="Unreal" %}
Numbers, `bool`, enums, `FString`, `FVector`, `FVector2D`, `FRotator`, `FQuat`, an `FPlayerID`, a simulated Actor, and
a `TArray` of any of those but `FString`. You can also send a `USTRUCT` of your game's whose fields are numbers,
`bool`, enums, vectors, Actors or such structs, and a `TArray` of those structs.

Not available yet: a `TArray<FString>` (send one `FString`, or a command for each), a struct that derives from another
or holds text or an array, a `TSubclassOf` (send an enum), and a map or a set. Each is an error that names it.
{% endtab %}
{% endtabs %}

## Commands or input

Use [input](../world/input/README.md) for a control the player holds, such as a throttle: the match samples it every tick. For a single action, such as switching tracks, send one command when the player presses the button.

Each player can queue up to 32 unsent commands per channel. Sending a command every frame can fill that queue before the match advances, and a headless test can run hundreds of frames between ticks. Have the test send the request once and wait for its result in the match, with a timeout.

## Acting on a predicted turn

What a player sees is predicted ahead of what the server has confirmed. A client can show tick 90, when the stone stops, while the server is still on tick 87. A launch sent now can run on tick 88 and fail the server's "still moving" check. The request carries no instruction to wait for tick 90. It can also run later if delivery takes time or an earlier ordered command is missing.

For a one-shot action, enable the button on a [verified event](events.md) announcing the turn. Still check the sender, turn and phase in the handler: two players can act on the same confirmed state.

The same timing matters after a scene change. A guest can already see a new object while the server is still in the previous scene, so a command addressed to that object can arrive before it exists. Wait for confirmation of the new scene and its target before enabling the action.

For example, give a shared machine each job's round, ticket and step, and send all three with a request. Reject a stale ticket or step, report a busy arm separately, and advance the step on success. A second request for the same step then can't operate the arm twice. Retry a busy request only while that same step is current, with a deadline. A fixed delay alone can't tell you whether the first request succeeded.

To diagnose a refusal, record the requested step and the client's predicted and verified ticks at send time. Compare them with the server's execution tick, sender, current step and reason for refusal. A rejection count alone can't distinguish a busy arm from a step another player already took.

A command may also change who sees what: a hand of cards shown to everyone when its player folds, or the table's cards for the players who sat down. [Hiding state from players](../multiplayer/hiding-state.md#audiences-of-several-players) has a turn-based card table built of commands and audiences.

## Two players changing one switch

Either player can flip this switch. The button sends the revision the player saw when they clicked. The match accepts the first request it processes for that revision and remembers who flipped the switch. Later requests for the same revision leave the switch where it is.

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


func _ready() -> void:
	Simulated.command(flip).with_sender()


func flip(sender: int, expected: int) -> void:
	if expected != revision:
		stale_requests += 1
		return
	diverted = not diverted
	last_operator = sender
	revision += 1
```
{% endcode %}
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
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
From a button, call `route.Flip(displayedRevision)`.
{% endtab %}
{% tab title="Three.js" %}
From a button, call `route.flip(displayedRevision)`.
{% endtab %}
{% tab title="Unreal" %}
Declare it `COMMAND(WithSender) void Flip(FPlayerID Sender, int32 Expected);`, and from a button send
`Route->SendCommand<&ARouteSwitch::Flip>(DisplayedRevision)`.
{% endtab %}
{% tab title="Godot" %}
Put one unowned `RouteSwitch` on the board. Attach this plain script to a `Button` and assign the switch to `route`. Both operators use the same button on their own screen.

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

`true` means the request was sent; the match decides whether to accept it. If both operators send revision 0 and player 2's request runs first, the board shows the diverted route, revision 1 and last operator 2. Once player 1's request runs, only `stale_requests` changes, to 1. This counter is shared across the board: it counts refusals for either operator.
{% endtab %}
{% endtabs %}

To test it with two players, have both send revision 0. Wait for revision 1 on both machines, with a deadline, and check that both show the diverted route and the same operator. Send revision 0 again, then send revision 1 from the same player. The ordered requests should leave both machines at revision 2 with the original route restored. Keep the revision increasing across round resets, so a delayed click from a previous round can't match a new one.

## Refused

These are refused when you build, at the line, with what to write instead.

{% tabs %}
{% tab title="Unity" %}
- A `[Command]` with neither `[Sender]` nor `[WithOwnership]` (PCS0036). The quick fix adds `[Sender] PlayerID sender = default`.
- Plain C# that writes a match field (PCS0506): make the write a `[Command]` and call it there, or make the field `[Local]` if only this machine needs it.
{% endtab %}
{% tab title="Godot" %}
- `Simulated.command(fn)` with neither `.with_sender()` nor `.with_ownership()`, or written anywhere but at the top of `_ready()` (PGD0097).
- `@rpc` on a simulated script (PGD0096): register the function with `Simulated.command` instead.
- Calling a command from simulated code (PGD0072): call a shared helper.
{% endtab %}
{% tab title="Godot C#" %}
- A `[Command]` with neither `[Sender]` nor `[WithOwnership]` (PCS0036). The quick fix adds `[Sender] PlayerID sender = default`.
- Godot's `[Rpc]` on a simulated class (PGC0005): write a `[Command]`.
- `SetMultiplayerAuthority(...)` in simulated code (PGC0004): use `GiveOwnership(player)` and `RemoveOwnership()`.
- A command plain code calls that is private or protected, or whose class or parameter types are (PGC0008).
{% endtab %}
{% tab title="Three.js" %}
- A `@command` with neither a last `sender: Sender` nor `@withOwnership` (PTS0004).
- At runtime, setting a simulated instance or static field on the page, or calling `spawn`, `findAll` or `destroy` there, throws PWB0015 when the line runs. The page and the match share TypeScript declarations, so these lines can pass both Vite and `tsc`. Read with `sim.entities(Racer)` and send a command to change the match.
{% endtab %}
{% tab title="Unreal" %}
- A `COMMAND()` with neither `WithOwnership` nor `WithSender` (PUE0003): write `COMMAND(WithOwnership)`, or
  `COMMAND(WithSender)` with an `FPlayerID Sender` first, and check it before acting.
- A command called directly from `Tick` or a local handler (PUE0006): send it with `SendCommand`.
- A `virtual` command (PUE0002).
{% endtab %}
{% endtabs %}

## Next

- [Spawning, owners and finding objects](spawning.md#owners): who owns what, and handing objects over.
- [Events](events.md): telling other objects, and this machine, what happened.
- [What only this machine shows](views.md): the views that read the match and send commands.
- [Input](../world/input/README.md): controls the match samples every tick.
