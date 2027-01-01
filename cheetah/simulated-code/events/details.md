---
description: Listen to events from a HUD, what an event can carry, and the rules for events.
---

# More about events

Start with [Events](../events.md), which shows how to create and send one. This page is for looking things up.

## Listen from a HUD

{% tabs %}
{% tab title="Unity" %}
An ordinary script, such as a HUD, can subscribe to events too:

```csharp
public class Hud : MonoBehaviour
{
    public Player target;

    void OnEnable()
    {
        PurrEvents.Subscribe<RoundOver>(ShowBanner, verified: true);         // events for everyone
        target.Subscribe<Hit>(Flash);                                        // events for this player
    }

    void OnDisable()
    {
        PurrEvents.Unsubscribe<RoundOver>(ShowBanner, verified: true);
        target.Unsubscribe<Hit>(Flash);
    }

    void ShowBanner(RoundOver round) { }
    void Flash(Hit hit) { }
}
```

* `PurrEvents.Subscribe` listens to events sent to everyone.
* `target.Subscribe` listens to events sent to that player.
* `verified: true` waits until the server confirms the event.
{% endtab %}

{% tab title="Godot" %}
An ordinary script, such as a HUD, can listen to events too:

{% code title="hud.gd" %}
```gdscript
extends Control

@export var target: Player


func _ready() -> void:
	Simulated.local(target.hit, _flash)                         # events for this player
	Simulated.verified(Events.round_over, _banner)              # events for everyone, once the server confirms them
	Simulated.local(Simulated.player_joined, _welcome)


func _flash(_damage: int) -> void:
	pass


func _banner(_number: int) -> void:
	pass


func _welcome(_player: int) -> void:
	pass
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
An ordinary script, such as a HUD, can subscribe to events too:

{% code title="Hud.cs" %}
```csharp
public partial class Hud : Control
{
    [Export] public Player Target;

    public override void _EnterTree()
    {
        PurrEvents.Subscribe<RoundOver>(ShowBanner, verified: true);         // events for everyone
        Target.Subscribe<Hit>(Flash);                                        // events for this player
    }

    public override void _ExitTree()
    {
        PurrEvents.Unsubscribe<RoundOver>(ShowBanner, verified: true);
        Target.Unsubscribe<Hit>(Flash);
    }

    void ShowBanner(RoundOver round) { }
    void Flash(Hit hit) { }
}
```
{% endcode %}

* `PurrEvents.Subscribe` listens to events sent to everyone.
* `Target.Subscribe` listens to events sent to that player.
* `verified: true` waits until the server confirms the event.
{% endtab %}

{% tab title="Three.js" %}
Use an `@on(T) @local` method of the simulated class. It runs on your page, so it can call your HUD's code.
{% endtab %}

{% tab title="Unreal" %}
Use an `ON(T, Local)` method of the simulated Actor. It can call your HUD or widget.
{% endtab %}
{% endtabs %}

To show who joins and leaves, use `Session`. See [Session: all calls and events](../../multiplayer/where-a-match-is-played/session.md#events).

## What an event can carry

An event can carry anything a simulated field can: numbers, bools, enums, vectors, text and references to simulated objects. See [Field types](../simulated-scripts/field-types.md).

If you don't need the values, leave out the parameter:

{% tabs %}
{% tab title="Unity / Godot C#" %}
```csharp
[On<Hit>]
void Flinch() => stunned = true;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
#@on(hit)
func _flinch() -> void:
	stunned = true
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@on(Hit) flinch() {
    this.stunned = true;
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
ON(Struck) void Flinch() { bStunned = true; }
```
{% endtab %}
{% endtabs %}

## Who gets an event sent to everyone

{% tabs %}
{% tab title="Unity / Godot C#" %}
* An `[On<RoundOver>]` method runs once for each object that has it. With three arenas, it runs three times.
* A `static` method runs once, even if there are no arenas.
* To show one banner, use `PurrEvents.Subscribe<RoundOver>` in your HUD. An `[On<RoundOver>, Local]` method runs once for each arena on the screen.

Don't send the same event type both to everyone and to one object. Create two types instead.
{% endtab %}
{% tab title="Three.js" %}
An event sent to everyone runs each `static` `@on(...)` method once.
{% endtab %}
{% tab title="Unreal" %}
* An `ON(RoundOver)` method runs once for each Actor that has it. With three arenas, it runs three times.
* An `ON(RoundOver, Local)` method runs once for each of those Actors on this screen.

You can't send the same event type both to everyone and to one Actor (`PUE0003`). Create two types instead.
{% endtab %}
{% tab title="Godot" %}
The function runs once for each node that has it. With three arenas, it runs three times. It can change its own node and other nodes, spawn nodes and free its own node.

It can also wait. Here, every ball goes back home one second after a round ends:

{% code title="ball.gd" %}
```gdscript
class_name Ball
extends SimulatedIdentity

var home := Vector3.ZERO


#@on(Events.round_over)
func _on_round_over(_number: int) -> void:
	await get_tree().create_timer(1.0).timeout
	position = home
	Simulated.snap(self)
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Sounds of other players

Your machine can't guess everything. For example, it doesn't know that another player is about to play a note, so the local event for that note never runs. Only the verified one does, once the server confirms it.

To play each note once, put the player in the event:

1. Play your own notes in the local method, so they sound instantly.
2. Play the notes of other players in the verified method.

{% tabs %}
{% tab title="Unity / Godot" %}
## Web builds in the background

When a player switches to another browser tab, your scripts stop until they come back. The match goes on. When the player returns, the events they missed all run in one frame, and only the last 1,024 are kept.

So don't rely on events for the score or whose turn it is. Store it in a field, and show it from there.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Three.js" %}
## Events while you look at an earlier tick

`sim.showTick(tick)` shows an earlier tick, for example in a replay. Its events can run again, so your page would play their sounds again. To skip them:

```ts
const travel = sim.travel;
if (travel.paused || travel.replaying) return;
```

For a permanent reward, such as a trophy, give each award a unique ID, for example from the match, the race and the winner. Then your backend can ignore the second one. [Testing](../../testing/README.md) shows a test that continues from an earlier tick.
{% endtab %}
{% endtabs %}

## Rules

{% tabs %}
{% tab title="Unity / Godot C#" %}
* Events arrive at the end of the tick, after every `[Simulate]` method.
* What an `[On<T>]` method changes is part of the match, so it is the same on every machine.
{% endtab %}
{% tab title="Three.js" %}
* Events arrive at the end of the tick, after every `@simulate` method.
* Declare the event class above the classes that use it in `@on(...)`.
* `sim.modelOf(this)` gives you the object's model in a local method.
{% endtab %}
{% tab title="Unreal" %}
* Events arrive at the end of the tick, after every `SIMULATE()` method.
* Name each value: `FStruck{.Damage = 1}`. `FStruck{1}` gives an error.
* `UFUNCTION()` is required on a local method, and `ON(...)` comes before it.
* For a local method of `Spawned` or `Destroyed`, use Unreal's own `BeginPlay` and `EndPlay` instead.
* Add `WithOwner` to skip Actors that nobody owns: `ON(RoundOver, Local, WithOwner)`.
{% endtab %}
{% tab title="Godot" %}
* Events arrive at the end of the tick, after every `#@simulate` function.
* Give each parameter a type.
* Two scripts can't declare a signal with the same name and different parameters.
* Simulated code can only use the signals of the `Events` autoload, not its fields or functions.
* Godot warns you if only other scripts emit a signal. Put `@warning_ignore("unused_signal")` above the signal to hide the warning.
{% endtab %}
{% endtabs %}
