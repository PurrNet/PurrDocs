---
description: Send events between simulated objects or to the whole match, hear the built-in ones, and react to them on this machine.
---

# Events

An event is something that happens in the match: a player gets hit, a round ends, an object is spawned. Simulated code
sends it, either to one entity or to the whole match, together with the values it carries. Its handlers hear it in the
match, on every machine, at the end of the tick it was sent in.

Events are how simulated objects talk to each other without reaching into each other's fields. Spikes don't need to
know how a player loses health: they tell the player "you were hit for 1", and the player decides what that means.
Because handlers run inside the match, whatever they change is the match's state, and every machine agrees on it.

The same events can also start things on this machine alone, like a sound or a screen shake. That's covered in
[On this machine](#on-this-machine) below.

## Declaring an event and hearing it

Here a player has 3 health. When it is hit, it loses health, and when that runs out it goes back home with full health.
The handler runs in the match, so every machine agrees on the health.

{% tabs %}
{% tab title="Unity" %}
An event is a struct that implements `IEvent`. A method marked `[On<T>]` is its handler.

```csharp
public struct Hit : IEvent
{
    public int damage;
    public Vector3 from;
}

public class Player : SimulatedIdentity
{
    public int hp = 3;
    public Vector3 home;

    [On<Events.Spawned>]
    void Placed() => home = transform.position;

    [On<Hit>]                                        // in the match: every machine agrees on the health
    void Hurt(Hit hit)
    {
        hp -= hit.damage;
        if (hp > 0) return;
        hp = 3;
        transform.position = home;
    }
}
```
{% endtab %}

{% tab title="Godot" %}
An event is a signal declared on a simulated script. Connect its handler with `Simulated.on` in `_ready()`.

{% code title="player.gd" %}
```gdscript
class_name Player
extends SimulatedIdentity

signal hit(damage: int, from: Vector3)

var hp := 3
var home := Vector3.ZERO


func _ready() -> void:
	Simulated.on(spawned, _placed)
	Simulated.on(hit, _hurt)                       # in the match: every machine agrees on the health


func _placed() -> void:
	home = position


func _hurt(damage: int, _from: Vector3) -> void:
	hp -= damage
	if hp > 0:
		return
	hp = 3
	position = home
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
An event is a struct that implements `IEvent`. A method marked `[On<T>]` is its handler.

{% code title="Player.cs" %}
```csharp
public struct Hit : IEvent
{
    public int Damage;
    public Vector3 From;
}

public partial class Player : SimulatedIdentity
{
    public int Hp = 3;
    public Vector3 Home;

    [On<Events.Spawned>]
    void Placed() => Home = Position;

    [On<Hit>]                                        // in the match: every machine agrees on the health
    void Hurt(Hit hit)
    {
        Hp -= hit.Damage;
        if (Hp > 0) return;
        Hp = 3;
        Position = Home;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
An event is a class that extends `MatchEvent`. A method marked `@on(T)` is its handler.

{% code title="player.ts" %}
```ts
import { Events, MatchEvent, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";

export class Hit extends MatchEvent {
    damage: i32 = 1;
    from = Vec3.zero;
}

export class Player extends Simulated {
    hp: i32 = 3;
    home = Vec3.zero;

    @on(Events.Spawned) placed() {
        this.home = this.position;
    }

    @on(Hit) hurt(hit: Hit) {                        // in the match: every machine agrees on the health
        this.hp -= hit.damage;
        if (this.hp > 0) return;
        this.hp = 3;
        this.position = this.home;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
An event is a `USTRUCT` that derives from `FMatchEvent`, with its values as `UPROPERTY`s. A method marked `ON(T)` is its
handler, where `T` is the struct's name without its `F`. This is the hero of the Unreal sample:

{% code title="ArenaEvents.h" %}
```cpp
/** A bullet hit this Actor. */
USTRUCT()
struct FDamaged : public FMatchEvent
{
	GENERATED_BODY()
	UPROPERTY() int32 Amount = 1;
	UPROPERTY() TObjectPtr<AHero> From;
};
```
{% endcode %}

{% code title="Hero.h (part)" %}
```cpp
	UPROPERTY() int32 Hp = 3;
	UPROPERTY() FVector Home = FVector::ZeroVector;

	ON(Damaged) void Hurt(const FDamaged& D);           // in the match: every machine agrees on the health
```
{% endcode %}

{% code title="Hero.cpp (part)" %}
```cpp
void AHero::Hurt(const FDamaged& D)
{
	Hp -= D.Amount;
	if (Hp > 0) return;
	if (D.From) D.From->Send(FScored{.Points = 1});
	Hp = 3;
	SetActorLocation(Home);
}
```
{% endcode %}

In a Blueprint, each C++ `USTRUCT(BlueprintType)` that derives from `FMatchEvent` has an event node, such as
**On Damaged (Simulated)** (see [Blueprints](../unreal/blueprints.md)).
{% endtab %}
{% endtabs %}

## Sending it to an entity

Whatever causes the event sends it to the entity it happens to. These spikes check every player each tick and send a
`Hit` to each one that is close enough:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Spikes : SimulatedIdentity
{
    public float reach = 1;

    [Simulate]
    void Prick()
    {
        foreach (var player in FindAll<Player>())
            if (Vector3.Distance(player.transform.position, transform.position) < reach)
                player.Send(new Hit { damage = 1, from = transform.position });     // to that player
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="spikes.gd" %}
```gdscript
class_name Spikes
extends SimulatedIdentity

var reach := 1.0


func _ready() -> void:
	Simulated.on(tick, _prick)


func _prick(_delta: float) -> void:
	for player: Player in Simulated.find_all(Player):
		if player.position.distance_to(position) < reach:
			player.hit.emit(1, position)               # to that player
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Spikes.cs" %}
```csharp
public partial class Spikes : SimulatedIdentity
{
    public float Reach = 1f;

    [Simulate]
    void Prick()
    {
        foreach (var player in FindAll<Player>())
            if (player.Position.DistanceTo(Position) < Reach)
                player.Send(new Hit { Damage = 1, From = Position });       // to that player
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
```ts
import { simulate, Simulated } from "@purrnet/cheetah";
import { Hit, Player } from "./player.js";

export class Spikes extends Simulated {
    reach = 1;

    @simulate prick() {
        for (const player of Player.findAll()) {
            if (player.position.distance(this.position) < this.reach)
                player.send(Hit, { damage: 1, from: this.position });       // to that player
        }
    }
}
```
{% endtab %}

{% tab title="Unreal" %}
In the Unreal sample, a bullet sends `FDamaged` to whatever hero or target it touches:

{% code title="Bullet.cpp" %}
```cpp
void ABullet::Hit(const FTouched& Touch)
{
	AHero* Hero = Cast<AHero>(Touch.Other);
	if (bSpent || (Hero && Hero == Shooter)) return;
	if (Cast<ABullet>(Touch.Other)) return;
	if (Hero) Hero->Send(FDamaged{.Amount = 1, .From = Shooter});                    // to that hero
	if (ATarget* Target = Cast<ATarget>(Touch.Other)) Target->Send(FDamaged{.Amount = 1, .From = Shooter});
	if (ACrate* Crate = Cast<ACrate>(Touch.Other)) Crate->Body->AddImpulse(GetActorForwardVector() * Push, true);
	bSpent = true;
	Destroy();
}
```
{% endcode %}

In a Blueprint, **Match Send To** sends an event to one Actor, with a Make node of the event.
{% endtab %}
{% endtabs %}

A few things to know about how this works:

- **What an event can carry**: anything a simulated field can hold. Numbers, bools, enums, vectors, text, and a
  reference to an entity.
- **Who hears it**: an event sent to an entity is heard by the handlers of that entity's scripts.
- **When it is heard**: at the end of the tick, after every per-tick method has run, on every machine alike. Whatever a
  handler changes is the match's state, rolled back and checked like any other field.

{% tabs %}
{% tab title="Unity / Godot C#" %}
A handler takes the event as its parameter, or nothing at all when it doesn't read any of the event's values
(`[On<Events.Spawned>] void Placed()`).
{% endtab %}

{% tab title="Three.js" %}
Declare an event class before the classes whose `@on(...)` names it. A handler takes the event as its parameter, or
nothing at all when it doesn't read any of the event's values (`@on(Events.Spawned) placed()`).
{% endtab %}

{% tab title="Unreal" %}
A handler takes the event as `const FDamaged&`, or nothing at all when it doesn't read any of its values
(`ON(Spawned) void Setup();`). Name an event's values where you make it, `FDamaged{.Amount = 1, .From = Shooter}`:
`FDamaged{1}` is refused, since C++ would give that first value to `FMatchEvent`.
{% endtab %}

{% tab title="Godot" %}
A signal declared on a simulated script is one of the match's events. Connect its handlers at the very top of
`_ready()`. The handler function takes the signal's values, each one typed. Emit the signal on the node you are sending
it to: `player.hit.emit(1, position)`.

A signal name stands for one event of the match. That means two unrelated scripts can't both declare a signal with the
same name and different parameters: give them different names.

If a signal is only ever emitted by another script, Godot warns about it while the game plays. Put
`@warning_ignore("unused_signal")` above it to silence that.
{% endtab %}
{% endtabs %}

## To the whole match

Some events don't happen to one entity: a round ending, the match restarting. An event sent to the whole match reaches
every script that has a handler for it.

{% tabs %}
{% tab title="Godot" %}
The whole match's signals live in a script that extends `SimulatedEvents`, added as an autoload in **Project Settings >
Globals > Autoload**. In these examples the autoload is named `Events`. Simulated code can reach its signals and
nothing else: the autoload's fields and functions stay this machine's.

{% code title="events.gd" %}
```gdscript
extends SimulatedEvents

@warning_ignore("unused_signal")
signal round_over(number: int)
@warning_ignore("unused_signal")
signal match_restarted
```
{% endcode %}
{% endtab %}
{% endtabs %}

This arena counts down a 60-second round, then tells the whole match that the next round begins:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct RoundOver : IEvent
{
    public int number;
}

public class Arena : SimulatedIdentity
{
    public int rounds;
    public float timeLeft = 60;

    [Simulate]
    void Count()
    {
        timeLeft -= Match.deltaTime;
        if (timeLeft > 0) return;
        timeLeft = 60;
        Match.Send(new RoundOver { number = rounds + 1 });                  // to the whole match
    }

    [On<RoundOver>]
    void Begin(RoundOver round) => rounds = round.number;
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="arena.gd" %}
```gdscript
class_name Arena
extends SimulatedIdentity

var rounds := 0
var time_left := 60.0


func _ready() -> void:
	Simulated.on(tick, _count)
	Simulated.on(Events.round_over, _begin)


func _count(delta: float) -> void:
	time_left -= delta
	if time_left > 0.0:
		return
	time_left = 60.0
	Events.round_over.emit(rounds + 1)                # to the whole match


func _begin(number: int) -> void:
	rounds = number
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Arena.cs" %}
```csharp
public struct RoundOver : IEvent
{
    public int Number;
}

public partial class Arena : SimulatedIdentity
{
    public int Rounds;
    public float TimeLeft = 60f;

    [Simulate]
    void Count()
    {
        TimeLeft -= Match.DeltaTime;
        if (TimeLeft > 0f) return;
        TimeLeft = 60f;
        Match.Send(new RoundOver { Number = Rounds + 1 });                  // to the whole match
    }

    [On<RoundOver>]
    void Begin(RoundOver round) => Rounds = round.Number;
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
```ts
import { Match, MatchEvent, on, simulate, Simulated, type i32 } from "@purrnet/cheetah";

export class RoundOver extends MatchEvent {
    number: i32 = 0;
}

export class Arena extends Simulated {
    static rounds: i32 = 0;
    timeLeft = 60;

    @simulate count() {
        this.timeLeft -= Match.deltaTime;
        if (this.timeLeft > 0) return;
        this.timeLeft = 60;
        Match.send(RoundOver, { number: Arena.rounds + 1 });              // to the whole match
    }

    @on(RoundOver) static begin(round: RoundOver) {
        Arena.rounds = round.number;
    }
}
```
{% endtab %}

{% tab title="Unreal" %}
`Match::Send` tells the whole match. In the Unreal sample, the arena's `Restart` command sends `FRestarted`, and each
hero, target and crate puts itself back in its `ON(Restarted)` handler:

{% code title="Arena.cpp" %}
```cpp
void AArena::Restart(FPlayerID Sender)
{
	Match::Send(FRestarted{});                           // to the whole match
}
```
{% endcode %}

{% code title="Crate.cpp" %}
```cpp
void ACrate::Reset()                                     // ON(Restarted) void Reset();
{
	SetActorLocationAndRotation(Home, Facing);
	Body->SetPhysicsLinearVelocity(FVector::ZeroVector);
	Body->SetPhysicsAngularVelocityInRadians(FVector::ZeroVector);
}
```
{% endcode %}

`FRestarted` carries nothing: `USTRUCT() struct FRestarted : public FMatchEvent { GENERATED_BODY() };`. In a Blueprint,
the node is **Match Send**.
{% endtab %}
{% endtabs %}

### Who hears a broadcast

{% tabs %}
{% tab title="Unity / Godot C#" %}
Each `Match.Send` queues one event. At the end of the tick, `Begin` runs once for every matching `Arena` entity. A
`static` handler whose only parameters are the event or singletons runs once per send, even if there are no arenas at
all.

On this machine, each matching instance currently shown hears the broadcast in its `[On<RoundOver>, Local]` method.
Add `Verified` to wait until the server has confirmed it. If you want one banner per broadcast, no matter how many
arenas are shown, subscribe once with `PurrEvents.Subscribe<RoundOver>` (see [Plain code hears events
too](#plain-code-hears-events-too)). An individual object's `Subscribe<RoundOver>` only hears events sent directly to
that object.

When a handler needs a specific entity, use separate event types for broadcasts and for targeted sends. For example,
send `RoundOver` to the match and `Hit` to one player. To wait inside a handler, send a separate event to that entity.
{% endtab %}

{% tab title="Three.js" %}
An event sent to the whole match is heard by `static` `@on(...)` methods, once.
{% endtab %}

{% tab title="Unreal" %}
An event given to `Match::Send` is heard by every Actor of each class that has a handler for it, once for each Actor.
A local handler of it runs on every Actor of the class that this machine shows.
{% endtab %}

{% tab title="Godot" %}
A handler of `Simulated.player_joined`, `Simulated.player_left` or one of the whole match's signals doesn't belong to
one node. It runs once for every node of the script that connected it. Each time, it reads and changes that node the
same way the node's own handlers do: its fields (its own and the ones it inherits), its position and rotation, its
body, its parent. It may also read and change other nodes, spawn nodes and give them owners, and free itself.

One thing is refused: a handler that `await`s and then changes its node. The build points at the line that does it
(`PGD0054`). Do that part in the node's own handler instead: emit one of the node's signals from the whole-match
handler, or set a field and act on it in the node's tick.

In this example every ball hears the restart, waits a second, and then tells itself to go home. Its own `sent_home`
handler is the one that moves it:

{% code title="ball.gd" %}
```gdscript
class_name Ball
extends SimulatedIdentity

signal sent_home

var home := Vector3.ZERO


func _ready() -> void:
	Simulated.on(Events.match_restarted, _on_match_restarted)
	Simulated.on(sent_home, _on_sent_home)


# For every ball. It may move itself here, but it waits first, so it tells itself
func _on_match_restarted() -> void:
	await get_tree().create_timer(1.0).timeout
	sent_home.emit()


# One ball's own handler, a second later
func _on_sent_home() -> void:
	position = home
	Simulated.snap(self)
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Built-in events

The match sends some events of its own: an entity being made and destroyed, being shown and hidden on this machine, a
player joining and leaving, bodies touching. You hear them the same way as your own events.

{% tabs %}
{% tab title="Unity" %}
| Event | When |
|---|---|
| `Events.EarlySpawned` | The entity is made, before its first tick |
| `Events.Spawned` | Then, once every `EarlySpawned` of what was made with it has run |
| `Events.Destroyed` | The entity is destroyed |
| `Events.Shown`, `Events.Hidden` | This machine starts showing it (it was made, or it was there as this machine joined) / stops showing it without it being destroyed (a rollback took it back). `[On<T>, Local]` only |
| `Events.PlayerJoined`, `Events.PlayerLeft` | A player (`e.player`) joined or left |
| `Events.Enabled`, `Events.Disabled` | The object is turned on or off (see [Turning objects off](../unity/turning-objects-off.md)) |
| `Events.Touched`, `Events.Parted`, `Events.Hit`; `Events.Touched2D`, `Events.Parted2D`, `Events.Hit2D` | Bodies start touching, stop touching, meet fast (see [Physics](../world/physics/README.md), [2D physics](../world/physics-2d/README.md)) |
| `Events.JointBroke` | A joint broke |
| `Events.Disconnected` | This machine left a match or couldn't join it. `[On<T>, Local]` only (see [When a join is refused](../multiplayer/refused-joins.md)) |

Unity's own `Awake`, `Start`, `OnEnable`, `OnDisable` and `OnDestroy` stay Unity's and run on this machine. The match's
versions are `[On<Events.EarlySpawned>]`, `Spawned`, `Enabled`, `Disabled` and `Destroyed`, on a method with a name of
your own. `PCS0584` tells you so if you mix them up, and offers a quick fix.
{% endtab %}

{% tab title="Godot" %}
| Signal | When |
|---|---|
| `tick(delta)` | Every tick of the match |
| `early_spawned` | The entity is made, before its first tick |
| `spawned` | Then, once every `early_spawned` of what was made with it has run |
| `destroyed` | The entity is destroyed |
| `shown`, `hidden` | This machine starts showing it (it was made, or it was there as this machine joined) / stops showing it without it being destroyed (a rollback took it back). `Simulated.local` and `Simulated.verified` only |
| `Simulated.player_joined`, `Simulated.player_left` | A player (the handler's `int`) joined or left |
| `body_entered`, `body_exited` | On an area: a body comes in or goes out (see [Physics](../world/physics/README.md)) |

`tick` and `early_spawned` belong to the match alone: `Simulated.local` or `Simulated.verified` of them is refused
(`PGD0097`), and so is `Simulated.on` of `shown` or `hidden`.
{% endtab %}

{% tab title="Godot C#" %}
| Event | When |
|---|---|
| `Events.EarlySpawned` | The entity is made, before its first tick |
| `Events.Spawned` | Then, once every `EarlySpawned` of what was made with it has run |
| `Events.Destroyed` | The entity is destroyed |
| `Events.Shown`, `Events.Hidden` | This machine starts showing it (it was made, or it was there as this machine joined) / stops showing it without it being destroyed (a rollback took it back). `[On<T>, Local]` only |
| `Events.PlayerJoined`, `Events.PlayerLeft` | A player (`e.Player`) joined or left |
| `Events.Touched`, `Events.Parted`; `Events.Touched2D`, `Events.Parted2D` | Bodies start touching or stop (`t.Other`, see [Physics](../world/physics/README.md)) |
| `Events.JointBroke` | A joint broke |
| `Events.Disconnected` | This machine left a match or couldn't join it. `[On<T>, Local]` only (see [When a join is refused](../multiplayer/refused-joins.md)) |

Godot's own `_Ready`, `_Process` and `_ExitTree` stay Godot's and run on this machine. Marking one of them `[Simulate]`
or `[On<T>]` is refused (`PGC0001`).
{% endtab %}

{% tab title="Three.js" %}
| Event | When |
|---|---|
| `Events.Started` | The match began, before any player joined. On a `static` method |
| `Events.EarlySpawned` | The entity is made, before its first tick |
| `Events.Spawned` | Then, once every `EarlySpawned` of what was made with it has run |
| `Events.Destroyed` | The entity is destroyed |
| `Events.Shown`, `Events.Hidden` | This machine starts showing it (it was made, or it was there as this machine joined) / stops showing it without it being destroyed (a rollback took it back). `@local` only |
| `Events.PlayerJoined`, `Events.PlayerLeft` | A player (`e.player`) joined or left. On a `static` method |
| `Physics3D.Touched`, `Physics3D.Parted`, `Physics3D.Hit`; `Physics2D.Touched`, `Physics2D.Parted`, `Physics2D.Hit` | Bodies start touching, stop touching, meet fast (see [Physics](../world/physics/README.md)) |
{% endtab %}

{% tab title="Unreal" %}
| Event | When |
|---|---|
| `ON(EarlySpawned)` | The Actor is made, before its first tick |
| `ON(Spawned)` | Then, once every `EarlySpawned` of what was made with it has run |
| `ON(Destroyed)` | The Actor is destroyed |
| `ON(PlayerJoined)`, `ON(PlayerLeft)` | A player joined or left. The handler takes an `FPlayerID` |
| `ON(Touched)`, `ON(Parted)` | This Actor's collision starts or stops touching another's, or one that overlaps is entered or left. `FTouched` and `FParted` have `Other` (nothing for scenery) and `bSensor` (one of the two only overlaps) |
| `ON(Hit)` | This Actor's body meets another's faster than 1 m a second, each tick they go on meeting that fast. `FHit` has `Other`, `ImpactPoint`, `ImpactNormal` and `Speed` |
| `ON(Landed)` | Its Purr Character Movement comes to stand after a fall. `FLanded` has `Speed` (see [Physics](../unreal/physics.md)) |

On this machine, Unreal's own `BeginPlay` and `EndPlay` play the part of `Spawned` and `Destroyed`: a local handler of
`Spawned`, `EarlySpawned` or `Destroyed` is refused, and says which to override. A Blueprint has **On Spawned
(Simulated)**, **On Destroyed (Simulated)**, **On Player Joined (Simulated)** and **On Player Left (Simulated)**.
{% endtab %}
{% endtabs %}

## On this machine

Handlers in the match decide the rules. But the same event can also start an effect on this machine, such as a sound,
a flash or a banner. For that there are two more kinds of handler, both of which run on this machine only and change
nothing in the match:

- A **local handler** hears the event as soon as this machine predicts the tick. Use it for effects that should feel
  instant.
- A **verified handler** hears it only once the server has confirmed the tick. Use it for what must never be wrong.

| Handler | Runs | For |
|---|---|---|
| In the match | On every machine, in the match | Rules: health, score, spawning |
| Local handler | On this machine, at once | Effects that should feel instant |
| Verified handler | On this machine, once the server confirmed it | What must never be wrong: a "you won" screen, an achievement |

{% tabs %}
{% tab title="Unity / Godot C#" %}
A local handler is a method marked `[On<T>, Local]`. A verified handler is marked `[On<T>, Local, Verified]`.
{% endtab %}

{% tab title="Godot" %}
A local handler is a function connected with `Simulated.local(<signal>, fn)` in `_ready`. A verified handler is
connected with `Simulated.verified(<signal>, fn)`.
{% endtab %}

{% tab title="Three.js" %}
A local handler is a method marked `@on(T) @local`. A verified handler is marked `@on(T) @local @verified`.
{% endtab %}

{% tab title="Unreal" %}
A local handler is a method marked `ON(T, Local) UFUNCTION()`. A verified handler is marked
`ON(T, Local, Verified) UFUNCTION()`. Add `WithOwner` to leave out Actors no player owns:

```cpp
ON(Damage, Local) UFUNCTION() void ShowHit(const FDamage& D);
ON(Damage, Local, Verified) UFUNCTION() void Score(const FDamage& D);
ON(PlayerJoined, Local) UFUNCTION() void Greet(FPlayerID Player);
ON(RoundOver, Local, Verified, WithOwner) UFUNCTION() void EndRound();
```

It needs the `UFUNCTION()`, since Unreal finds it by its name, and the `ON` mark comes before it. A local handler is
ordinary Unreal C++: it may do all an Unreal method may, and reads the match's fields as this frame shows them. A
frame's handlers run after every Actor has its fields and after a new Actor's `BeginPlay`, in the order the match sent
the events. In a Blueprint, the nodes are **On Damage (Local)**, with **Verified** and **With Owner** as boxes in the
node's Details.
{% endtab %}
{% endtabs %}

Both kinds, and handlers for a field that changes, are covered in full in [What only this machine
shows](views.md), including its section on [reacting when a field changes](views.md#reacting-when-a-field-changes).

{% hint style="info" %}
A confirmed event can arrive without a predicted one. For example, your machine may predict that a remote musician
pressed no keys, and then hear their chord only when the server confirms the tick. If you want instant feedback for
your own notes and one sound for each remote chord, play your own notes in the local handler and other players' chords
in the verified one. Include the player in the event so each handler can tell which sounds to play.
{% endhint %}

{% tabs %}
{% tab title="Three.js" %}
### Inspecting a tick can play its effects again

Verification protects you against prediction errors, but not against looking at the same tick twice. When
`sim.frame()` displays an earlier tick selected with `sim.showTick(tick)`, the page can hear that tick's local and
verified events again. Entities can trigger `Events.Shown` again too. Holding the same tick for another frame doesn't
repeat its events.

To skip a sound or notification while paused or replaying, read `const travel = sim.travel;` in the page code that
plays it and return early with `if (travel.paused || travel.replaying) return;`. This also mutes manual steps while
paused.

For a permanent reward, have the service that grants it remember a unique award ID and ignore duplicates. For example,
if each winner can earn one trophy per race, key the award by match, race and winner. When the same winner finishes
again after a history cut, both verified deliveries use the same key. Keep the trophy in match state too, so a late
joiner can display it without having heard the original event. See [Testing](../testing/README.md) for a two-page
check that continues from an earlier tick.
{% endtab %}

{% tab title="Godot" %}
A `static var` watched in the match with `Simulated.changed` belongs to the whole match: its function runs once for
every node of the script, and may do what a handler of a whole match's signal does (see [To the whole
match](#to-the-whole-match) above).
{% endtab %}
{% endtabs %}

### Plain code hears events too

{% tabs %}
{% tab title="Unity" %}
Plain code, such as a HUD or a sound player, can hear the match's events too, either as predicted or once confirmed.
`PurrEvents.Subscribe` hears events sent to the whole match, and an object's `Subscribe` hears what is sent to that
object. Unsubscribe the same way when the script turns off:

```csharp
public class Hud : MonoBehaviour
{
    public Player target;

    void OnEnable()
    {
        PurrEvents.Subscribe<RoundOver>(ShowBanner, verified: true);         // the whole match's
        target.Subscribe<Hit>(Flash);                                        // what is sent to target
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
{% endtab %}

{% tab title="Godot" %}
Plain code, such as a HUD or a sound player, can hear the match's events too, either as predicted
(`Simulated.local`) or once confirmed (`Simulated.verified`):

{% code title="hud.gd" %}
```gdscript
extends Control

@export var target: Player


func _ready() -> void:
	Simulated.local(target.hit, _flash)                         # what is sent to target, at once
	Simulated.verified(Events.round_over, _banner)              # the whole match's, once confirmed
	Simulated.local(Simulated.player_joined, _welcome)


func _flash(_damage: int, _from: Vector3) -> void:
	pass


func _banner(_number: int) -> void:
	pass


func _welcome(_player: int) -> void:
	pass
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
Plain code, such as a HUD or a sound player, can hear the match's events too, either as predicted or once confirmed.
`PurrEvents.Subscribe` hears events sent to the whole match, and a node's `Subscribe` hears what is sent to that node.
Unsubscribe the same way when the node leaves the tree:

{% code title="Hud.cs" %}
```csharp
public partial class Hud : Control
{
    [Export] public Player Target;

    public override void _EnterTree()
    {
        PurrEvents.Subscribe<RoundOver>(ShowBanner, verified: true);         // the whole match's
        Target.Subscribe<Hit>(Flash);                                        // what is sent to Target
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
{% endtab %}

{% tab title="Three.js" %}
The page hears the match's events through the class's `@on(T) @local` methods, which run on the page.
{% endtab %}

{% tab title="Unreal" %}
Plain code doesn't subscribe to the match's events. A local handler on the simulated Actor is plain Unreal code
already, so it can tell a HUD, a widget or a sound player what happened.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## More ways for scripts to talk

Unity projects often connect scripts with C# events, `UnityEvent`s and `SendMessage`. Simulated scripts can keep
using them:

- [C# events, UnityEvents and delegates](events/csharp-events.md): `event`, `UnityEvent`, listeners set in the
  Inspector, lambdas, and `Action` and `Func` kept in fields.
- [Messages by name](events/send-message.md): `SendMessage`, `BroadcastMessage` and `SendMessageUpwards`.
{% endtab %}
{% endtabs %}

## What to read next

- [What only this machine shows](views.md): views, local and verified handlers, and reacting when a field changes.
- [Effects](effects.md): particles and sounds made on each machine once the tick has run.
- [Commands and ownership](commands.md): how a player's button press reaches the match.
