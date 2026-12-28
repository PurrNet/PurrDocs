---
description: Send events between simulated objects or to the whole match, hear the built-in ones, and play sounds and effects from them.
---

# Events

An event tells other objects that something happened: a player gets hit, a round ends, an object is spawned. One object sends the event, and the objects that care about it react.

For example, spikes don't need to know how a player loses health. They tell the player "you were hit for 1", and the player decides what that means.

## React to an event

Here a player has 3 health. A hit takes some away. At zero, the player goes back home with full health.

{% tabs %}
{% tab title="Unity" %}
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

- `Hit` is the event: a struct that implements `IEvent`. Its fields are the values it carries.
- `[On<Hit>]` marks the *handler*, the method that runs when the event arrives.
- `Events.Spawned` is a [built-in event](#built-in-events).
{% endtab %}

{% tab title="Godot" %}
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

- `hit` is the event: a signal declared on a simulated script. Its parameters are the values it carries.
- `Simulated.on(hit, _hurt)` connects the *handler*, the function that runs when the event arrives. Write it at the very top of `_ready()`.
- `spawned` is a [built-in event](#built-in-events).
{% endtab %}

{% tab title="Godot C#" %}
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

- `Hit` is the event: a struct that implements `IEvent`. Its fields are the values it carries.
- `[On<Hit>]` marks the *handler*, the method that runs when the event arrives.
- `Events.Spawned` is a [built-in event](#built-in-events).
{% endtab %}

{% tab title="Three.js" %}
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

- `Hit` is the event: a class that extends `MatchEvent`. Its fields are the values it carries.
- `@on(Hit)` marks the *handler*, the method that runs when the event arrives.
- `Events.Spawned` is a [built-in event](#built-in-events).
{% endtab %}

{% tab title="Unreal" %}
This is the hero of the Unreal sample:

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

- `FDamaged` is the event: a `USTRUCT` that derives from `FMatchEvent`. Its `UPROPERTY`s are the values it carries.
- `ON(Damaged)` marks the *handler*, the method that runs when the event arrives. It uses the struct's name without its `F`.

In a Blueprint, each C++ `USTRUCT(BlueprintType)` that derives from `FMatchEvent` has an event node, such as **On Damaged (Simulated)** (see [Blueprints](../unreal/blueprints.md)).
{% endtab %}
{% endtabs %}

The handler is simulated code: it runs in the match, on every machine. So every machine agrees on the player's health.

## Send an event to one object

{% tabs %}
{% tab title="Unreal" %}
In the Unreal sample, a bullet sends `FDamaged` to the hero or target it touches:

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

Name each value where you make the event: `FDamaged{.Amount = 1, .From = Shooter}`.

In a Blueprint, **Match Send To** sends an event to one Actor, with a Make node of the event.
{% endtab %}

{% tab title="Unity" %}
These spikes send a `Hit` to each player who is close enough:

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

`player.Send(...)` sends the event to that player. Only the scripts on that object hear it.
{% endtab %}

{% tab title="Godot" %}
These spikes send a `hit` to each player who is close enough:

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

`player.hit.emit(...)` sends the event to that player. Emit the signal on the node you are sending it to.
{% endtab %}

{% tab title="Godot C#" %}
These spikes send a `Hit` to each player who is close enough:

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

`player.Send(...)` sends the event to that player. Only the scripts on that node hear it.
{% endtab %}

{% tab title="Three.js" %}
These spikes send a `Hit` to each player who is close enough:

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

`player.send(...)` sends the event to that player.
{% endtab %}
{% endtabs %}

Handlers don't run on the line that sends the event. They run at the end of the *tick*, a fixed step of the match's time.

## Send an event to the whole match

Some events don't belong to one object: a round ends, or the match restarts. Send those to the whole match, and every script with a handler for the event hears them.

{% tabs %}
{% tab title="Unity" %}
This arena counts down a 60-second round, then announces that it is over:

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

`Match.Send(...)` sends the event to the whole match.
{% endtab %}

{% tab title="Godot" %}
First, declare the match's signals in one script that extends `SimulatedEvents`:

{% code title="events.gd" %}
```gdscript
extends SimulatedEvents

@warning_ignore("unused_signal")
signal round_over(number: int)
@warning_ignore("unused_signal")
signal match_restarted
```
{% endcode %}

Add it as an autoload in **Project Settings > Globals > Autoload**. In these examples, the autoload is named `Events`.

This arena counts down a 60-second round, then announces that it is over:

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

`Events.round_over.emit(...)` sends the event to the whole match.
{% endtab %}

{% tab title="Godot C#" %}
This arena counts down a 60-second round, then announces that it is over:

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

`Match.Send(...)` sends the event to the whole match.
{% endtab %}

{% tab title="Three.js" %}
This arena counts down a 60-second round, then announces that it is over:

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

`Match.send(...)` sends the event to the whole match. Its handler is a `static` method, which runs once.
{% endtab %}

{% tab title="Unreal" %}
In the Unreal sample, the arena's `Restart` command sends `FRestarted` to the whole match:

{% code title="Arena.cpp" %}
```cpp
void AArena::Restart(FPlayerID Sender)
{
	Match::Send(FRestarted{});                           // to the whole match
}
```
{% endcode %}

Each hero, target and crate then puts itself back in its `ON(Restarted)` handler:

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

`FRestarted` carries nothing: `USTRUCT() struct FRestarted : public FMatchEvent { GENERATED_BODY() };`.

In a Blueprint, the node is **Match Send**.
{% endtab %}
{% endtabs %}

## Built-in events

The match sends some events for you. You hear them the same way as your own.

{% tabs %}
{% tab title="Unity" %}
| Event | When |
|---|---|
| `Events.EarlySpawned` | The object is made, before its first tick |
| `Events.Spawned` | After every `EarlySpawned` of what was made with it has run |
| `Events.Destroyed` | The object is destroyed |
| `Events.PlayerJoined`, `Events.PlayerLeft` | A player (`e.player`) joined or left. A join says whether they [were here before](#players-who-come-back) (`e.rejoined`) |
| `Events.Enabled`, `Events.Disabled` | The object is turned on or off (see [Turning objects off](../unity/turning-objects-off.md)) |
| `Events.Touched`, `Events.Parted`, `Events.Hit` | 3D bodies start touching, stop touching, or meet fast (see [Physics](../world/physics/README.md)) |
| `Events.Touched2D`, `Events.Parted2D`, `Events.Hit2D` | The same for [2D physics](../world/physics-2d/README.md) |
| `Events.JointBroke` | A joint broke |
| `Events.Shown`, `Events.Hidden` | Only in `[On<T>, Local]`. This machine starts or stops showing the object (see [Shown and hidden](#shown-and-hidden)) |
| `Events.Disconnected` | Only in `[On<T>, Local]`. This machine left a match or couldn't join it (see [When a join is refused](../multiplayer/refused-joins.md)) |

Unity's own `Awake`, `Start`, `OnEnable`, `OnDisable` and `OnDestroy` still run, but only on this machine and outside the match. For the match, use the events above on a method with a name of your own. If you mix them up, you get `PCS0584` and a quick fix.
{% endtab %}

{% tab title="Godot" %}
| Signal | When |
|---|---|
| `tick(delta)` | Every tick of the match |
| `early_spawned` | The node is made, before its first tick |
| `spawned` | After every `early_spawned` of what was made with it has run |
| `destroyed` | The node is destroyed |
| `Simulated.player_joined`, `Simulated.player_left` | A player (the handler's `int`) joined or left. A join's handler can take a second parameter, `rejoined: bool`: whether they [were here before](#players-who-come-back) |
| `body_entered`, `body_exited` | On an area: a body comes in or goes out (see [Physics](../world/physics/README.md)) |
| `shown`, `hidden` | Only with `Simulated.local` and `Simulated.verified`. This machine starts or stops showing the node (see [Shown and hidden](#shown-and-hidden)) |
{% endtab %}

{% tab title="Godot C#" %}
| Event | When |
|---|---|
| `Events.EarlySpawned` | The node is made, before its first tick |
| `Events.Spawned` | After every `EarlySpawned` of what was made with it has run |
| `Events.Destroyed` | The node is destroyed |
| `Events.PlayerJoined`, `Events.PlayerLeft` | A player (`e.Player`) joined or left. A join says whether they [were here before](#players-who-come-back) (`e.Rejoined`) |
| `Events.Touched`, `Events.Parted` | Bodies start or stop touching (`t.Other`, see [Physics](../world/physics/README.md)) |
| `Events.Touched2D`, `Events.Parted2D` | The same for 2D bodies |
| `Events.JointBroke` | A joint broke |
| `Events.Shown`, `Events.Hidden` | Only in `[On<T>, Local]`. This machine starts or stops showing the node (see [Shown and hidden](#shown-and-hidden)) |
| `Events.Disconnected` | Only in `[On<T>, Local]`. This machine left a match or couldn't join it (see [When a join is refused](../multiplayer/refused-joins.md)) |

Godot's own `_Ready`, `_Process` and `_ExitTree` still run, but only on this machine and outside the match. Marking one of them `[Simulate]` or `[On<T>]` gives an error (`PGC0001`): use a method with a name of your own.
{% endtab %}

{% tab title="Three.js" %}
| Event | When |
|---|---|
| `Events.Started` | On a `static` method. The match began, before any player joined |
| `Events.PlayerJoined`, `Events.PlayerLeft` | On a `static` method. A player (`e.player`) joined or left. A join says whether they [were here before](#players-who-come-back) (`e.rejoined`) |
| `Events.EarlySpawned` | The object is made, before its first tick |
| `Events.Spawned` | After every `EarlySpawned` of what was made with it has run |
| `Events.Destroyed` | The object is destroyed |
| `Physics3D.Touched`, `Physics3D.Parted`, `Physics3D.Hit` | 3D bodies start touching, stop touching, or meet fast (see [Physics](../world/physics/README.md)) |
| `Physics2D.Touched`, `Physics2D.Parted`, `Physics2D.Hit` | The same for 2D bodies |
| `Events.Shown`, `Events.Hidden` | Only with `@local`. This machine starts or stops showing the object (see [Shown and hidden](#shown-and-hidden)) |
{% endtab %}

{% tab title="Unreal" %}
| Event | When |
|---|---|
| `ON(EarlySpawned)` | The Actor is made, before its first tick |
| `ON(Spawned)` | After every `EarlySpawned` of what was made with it has run |
| `ON(Destroyed)` | The Actor is destroyed |
| `ON(PlayerJoined)`, `ON(PlayerLeft)` | A player joined or left. The handler takes an `FPlayerID`. A join's handler can take a second parameter, `bool bRejoined`: whether they [were here before](#players-who-come-back) |
| `ON(Touched)`, `ON(Parted)` | This Actor's collision starts or stops touching another's, or one that overlaps is entered or left. `FTouched` and `FParted` have `Other` (nothing for scenery) and `bSensor` (one of the two only overlaps) |
| `ON(Hit)` | This Actor's body meets another's faster than 1 m a second, on each tick they go on meeting that fast. `FHit` has `Other`, `ImpactPoint`, `ImpactNormal` and `Speed` |
| `ON(Landed)` | Its Purr Character Movement comes to stand after a fall. `FLanded` has `Speed` (see [Physics](../unreal/physics.md)) |

A Blueprint has **On Spawned (Simulated)**, **On Destroyed (Simulated)**, **On Player Joined (Simulated)** and **On Player Left (Simulated)**.
{% endtab %}
{% endtabs %}

## Players who come back

A player who left or lost their connection joins again when they come back. The join event says so:

* **True**: this player was in this match before. After you load a [saved match](saved-data.md), it is true for every player number the saved match had seen.
* **False**: someone new. In a full match, they can have the number of a player who left long ago. So start over what you keep for each player, such as a score.
* **False** as a scene opens and its objects hear about the players already in the match. Nobody left.

Whether they still have a body is another question, because your game may have removed it when they left. So look for it before you spawn another:

{% tabs %}
{% tab title="Unity" %}
{% code title="Lobby.cs" %}
```csharp
using System.Collections.Generic;
using PurrNet;
using PurrNet.Cheetah;

public class Lobby : SimulatedIdentity
{
    public Player player;                                                       // a prefab
    public Dictionary<PlayerID, int> scores = new Dictionary<PlayerID, int>();
    public Dictionary<PlayerID, Player> bodies = new Dictionary<PlayerID, Player>();

    [On<Events.PlayerJoined>]
    void Joined(Events.PlayerJoined e)
    {
        if (!e.rejoined) scores[e.player] = 0;                                  // someone new
        if (bodies.TryGetValue(e.player, out var body) && body != null) return; // they still have their body

        var made = Instantiate(player);
        made.GiveOwnership(e.player);
        bodies[e.player] = made;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Godot" %}
{% code title="lobby.gd" %}
```gdscript
class_name Lobby
extends SimulatedIdentity

@export var player_scene: PackedScene
var scores: Dictionary[int, int] = {}


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _joined)


func _joined(player: int, rejoined: bool) -> void:
	if not rejoined:
		scores[player] = 0                     # someone new
	for body: Runner in Simulated.find_all(Runner):
		if body.owner_id == player:
			return                             # they still have their body

	var made := player_scene.instantiate() as Runner
	made.give_ownership(player)
	add_sibling(made)
```
{% endcode %}

`Runner` is the script on the player scene's root.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Lobby.cs" %}
```csharp
using System.Collections.Generic;
using Godot;
using PurrNet;
using PurrNet.Cheetah;
using static PurrNet.Cheetah.Match;

public partial class Lobby : SimulatedIdentity
{
    [Export] public PackedScene PlayerScene;
    public Dictionary<PlayerID, int> Scores = new Dictionary<PlayerID, int>();

    [On<Events.PlayerJoined>]
    void Joined(Events.PlayerJoined e)
    {
        if (!e.Rejoined) Scores[e.Player] = 0;         // someone new
        foreach (var body in FindAll<Player>())
            if (body.OwnerId == e.Player) return;      // they still have their body

        var made = PlayerScene.Instantiate<Player>();
        made.GiveOwnership(e.Player);
        AddSibling(made);
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="lobby.ts" %}
```ts
import { Events, on, Simulated, type i32, type PlayerID } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Lobby extends Simulated {
    static scores = new Map<PlayerID, i32>();

    @on(Events.PlayerJoined) static joined(e: Events.PlayerJoined) {
        if (!e.rejoined) Lobby.scores.set(e.player, 0);      // someone new
        for (const body of Player.findAll())
            if (body.owner === e.player) return;             // they still have their body

        Player.spawn({ owner: e.player });
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="Lobby.h" %}
```cpp
UCLASS()
class ALobby : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) TSubclassOf<AHero> HeroClass;
	UPROPERTY() TMap<FPlayerID, int32> Scores;

	ON(PlayerJoined) void Join(FPlayerID Player, bool bRejoined)
	{
		if (!bRejoined) Scores.Add(Player, 0);                   // someone new
		for (AHero* Body : Match::FindAll<AHero>())
		{
			if (Body->OwnerId == Player) return;                 // they still have their body
		}

		AHero* Made = Match::Spawn(HeroClass, GetActorLocation());
		Made->GiveOwnership(Player);
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

A player is known by the run of the game they joined with. If they close the game and start it again, they come back as someone new. To know them then too, [check who joins](../multiplayer/who-may-join.md): the same account is the same player.

## Play a sound or an effect

The handlers above decide the rules of the game. For a sound, a flash or a banner, use a handler that is *local*: it runs only on this machine and changes nothing in the match.

There are two kinds of local handler. The difference is when they run, because your machine *predicts* each tick before the server confirms it.

| Handler | Runs | Use it for |
|---|---|---|
| In the match | On every machine, in the match | Rules: health, score, spawning |
| Local | On this machine, as soon as it predicts the tick | Effects that should feel instant |
| Verified | On this machine, once the server has confirmed the tick | What must never be wrong: a "you won" screen, an achievement |

{% tabs %}
{% tab title="Unity / Godot C#" %}
- Local handler: mark the method `[On<T>, Local]`.
- Verified handler: mark the method `[On<T>, Local, Verified]`.
{% endtab %}

{% tab title="Godot" %}
Connect both in `_ready`:

- Local handler: `Simulated.local(<signal>, fn)`.
- Verified handler: `Simulated.verified(<signal>, fn)`.
{% endtab %}

{% tab title="Three.js" %}
- Local handler: mark the method `@on(T) @local`.
- Verified handler: mark the method `@on(T) @local @verified`.
{% endtab %}

{% tab title="Unreal" %}
- Local handler: mark the method `ON(T, Local) UFUNCTION()`.
- Verified handler: mark the method `ON(T, Local, Verified) UFUNCTION()`.
- Add `WithOwner` to leave out Actors that no player owns.

```cpp
ON(Damage, Local) UFUNCTION() void ShowHit(const FDamage& D);
ON(Damage, Local, Verified) UFUNCTION() void Score(const FDamage& D);
ON(PlayerJoined, Local) UFUNCTION() void Greet(FPlayerID Player);
ON(RoundOver, Local, Verified, WithOwner) UFUNCTION() void EndRound();
```

The `ON` mark comes first, and the `UFUNCTION()` is required because Unreal finds the method by its name.

In a Blueprint, the nodes are **On Damage (Local)** and so on. **Verified** and **With Owner** are boxes in the node's Details.
{% endtab %}
{% endtabs %}

[Showing the match on screen](views.md) has more on both kinds. To react to a value instead, see [When a field changes](views/field-changes.md).

### From a HUD or other plain code

To hear who joins and leaves from a menu or a HUD, use `Session`: [Show who is in the match](../multiplayer/where-a-match-is-played.md#show-who-is-in-the-match).

{% tabs %}
{% tab title="Unity" %}
A plain script, such as a HUD or a sound player, can subscribe to events too:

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

- `PurrEvents.Subscribe` hears events sent to the whole match.
- An object's `Subscribe` hears only events sent to that object.
- `verified: true` waits until the server has confirmed the event.
- Unsubscribe the same way when the script turns off.
{% endtab %}

{% tab title="Godot" %}
A plain script, such as a HUD or a sound player, can hear events too:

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
A plain script, such as a HUD or a sound player, can subscribe to events too:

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

- `PurrEvents.Subscribe` hears events sent to the whole match.
- A node's `Subscribe` hears only events sent to that node.
- `verified: true` waits until the server has confirmed the event.
- Unsubscribe the same way when the node leaves the tree.
{% endtab %}

{% tab title="Three.js" %}
The page hears events through a class's `@on(T) @local` methods. They run on the page.
{% endtab %}

{% tab title="Unreal" %}
Plain code can't subscribe to the match's events. Use a local handler on the simulated Actor. It is ordinary Unreal code, so it can tell a HUD, a widget or a sound player what happened.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Use C# events, UnityEvents or SendMessage

Simulated scripts can also talk in the ways you know from other Unity projects:

- [C# events, UnityEvents and delegates](events/csharp-events.md)
- [Messages by name](events/send-message.md): `SendMessage`, `BroadcastMessage` and `SendMessageUpwards`
{% endtab %}
{% endtabs %}

## Details

### What an event can carry, and when it is heard

- An event can carry anything a simulated field can hold: numbers, bools, enums, vectors, text and a reference to an entity.
- An event sent to an object is heard by the handlers of that object's scripts.
- Handlers run after every per-tick method of that tick, on every machine.
- What a handler changes is part of the match. It is rolled back and checked like any other field.

### Rules for handlers

{% tabs %}
{% tab title="Unity / Godot C#" %}
A handler takes the event as its parameter. Leave the parameter out if you don't read the event's values: `[On<Events.Spawned>] void Placed()`.
{% endtab %}

{% tab title="Three.js" %}
- A handler takes the event as its parameter. Leave the parameter out if you don't read the event's values: `@on(Events.Spawned) placed()`.
- Declare an event class before the classes whose `@on(...)` names it.
{% endtab %}

{% tab title="Unreal" %}
- A handler takes the event as `const FDamaged&`. Leave the parameter out if you don't read the event's values: `ON(Spawned) void Setup();`.
- `FDamaged{1}` gives an error, because C++ would give that first value to `FMatchEvent`. Name the value: `FDamaged{.Amount = 1}`.
- A local handler can do all that an Unreal method can. It reads the match's fields as the current frame shows them.
- A frame's local handlers run after every Actor has its fields, and after a new Actor's `BeginPlay`. They run in the order the match sent the events.
- A local handler of `Spawned`, `EarlySpawned` or `Destroyed` gives an error that names what to override instead. Use Unreal's own `BeginPlay` and `EndPlay` for those.
{% endtab %}

{% tab title="Godot" %}
- A handler takes the signal's values as its parameters. Give each one a type.
- A signal name stands for one event of the match. Two unrelated scripts can't declare a signal with the same name and different parameters: give them different names.
- Godot warns while the game plays if only another script emits a signal. To silence that, put `@warning_ignore("unused_signal")` above the signal.
- `tick` and `early_spawned` exist only in the match. Using `Simulated.local` or `Simulated.verified` with them gives an error (`PGD0097`).
- `shown` and `hidden` exist only on this machine. Using `Simulated.on` with them gives an error too.
- Simulated code can use the signals of the `Events` autoload and nothing else in it. The autoload's fields and functions are local to this machine.
{% endtab %}
{% endtabs %}

### Who hears an event sent to the whole match

{% tabs %}
{% tab title="Unity / Godot C#" %}
In the match, at the end of the tick:

- An ordinary handler runs once for every object that has it. `Begin` runs once for each `Arena`.
- A `static` handler whose only parameters are the event or singletons runs once per send, even if there are no arenas.

On this machine:

- An `[On<RoundOver>, Local]` method runs once for each object that is shown. Add `Verified` to wait until the server has confirmed the event.
- For one banner per event, no matter how many arenas are shown, subscribe once with `PurrEvents.Subscribe<RoundOver>`.
- An object's own `Subscribe<RoundOver>` doesn't hear events sent to the whole match.

Use different event types for the whole match and for one object. For example, send `RoundOver` to the match and `Hit` to one player. To wait inside a handler, send a separate event to that object.
{% endtab %}

{% tab title="Three.js" %}
An event sent to the whole match is heard by `static` `@on(...)` methods, once.
{% endtab %}

{% tab title="Unreal" %}
- In the match, the handler runs once for each Actor of every class that has one.
- A local handler runs on every Actor of the class that this machine shows.
{% endtab %}

{% tab title="Godot" %}
A handler of `Simulated.player_joined`, `Simulated.player_left` or one of your `Events` signals runs once for every node of the script that connected it. Each time, it can:

- read and change that node: its fields (also inherited ones), position, rotation, body and parent
- read and change other nodes
- spawn nodes and give them owners
- free its node

It can't use `await` and then change its node (`PGD0054`). Emit one of the node's own signals after the wait, and make the change in that signal's handler. Or set a field, and act on it in the node's tick.

Here every ball hears the restart, waits a second, then tells itself to go home:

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

A `static var` watched in the match with `Simulated.changed` also belongs to the whole match. Its function runs once for every node of the script, and the same rules apply.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
### Shown and hidden

- *Shown*: this machine starts showing the object. It was made, or it was already there when this machine joined.
- *Hidden*: this machine stops showing the object, but the object wasn't destroyed. For example, a rollback took back the tick that made it.
{% endtab %}
{% endtabs %}

### Sounds made by other players

A confirmed event can arrive without a predicted one. For example, your machine predicts that a remote musician pressed no keys. It hears their chord only when the server confirms the tick.

For instant feedback on your own notes, and one sound for each remote chord:

1. Put the player in the event.
2. Play your own notes in the local handler.
3. Play other players' notes in the verified handler.

{% tabs %}
{% tab title="Three.js" %}
### Looking at a tick again can repeat its effects

`sim.showTick(tick)` selects an earlier tick. When `sim.frame()` displays it, the page can hear that tick's local and verified events again, and `Events.Shown` too. Holding the same tick for another frame doesn't repeat its events.

To skip a sound or a notification while paused or replaying, read `const travel = sim.travel;` in the page code that plays it. Then return early with `if (travel.paused || travel.replaying) return;`. This also mutes manual steps while paused.

For a permanent reward, have the service that grants it remember a unique award ID and ignore duplicates. For example, if each winner can earn one trophy per race, build the ID from the match, race and winner. When the same winner finishes again after a history cut, both verified events then use the same ID.

Keep the trophy in the match's state too. A player who joins late can then see it without hearing the original event. [Testing](../testing/README.md) has a two-page check that continues from an earlier tick.
{% endtab %}
{% endtabs %}

## Next

- [Showing the match on screen](views.md): local and verified handlers.
- [Effects and sounds](effects.md): particles and sounds made on each machine.
- [Commands](commands.md): how a player's button press reaches the match.
