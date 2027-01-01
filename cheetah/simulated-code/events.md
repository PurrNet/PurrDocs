---
description: Tell other objects that something happened, such as a hit or the end of a round, and play sounds and effects for it.
---

# Events

An event tells other objects that something happened, such as a hit or the end of a round. One object sends it, and the others decide what to do.

## Create an event

Each hit takes some of this player's health. At zero, they go back to where they spawned:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Hit : IEvent
{
    public int damage;
}

public class Player : SimulatedIdentity
{
    public int hp = 3;
    public Vector3 home;

    [On<Events.Spawned>]
    void Placed() => home = transform.position;

    [On<Hit>]
    void Hurt(Hit hit)
    {
        hp -= hit.damage;
        if (hp > 0) return;
        hp = 3;
        transform.position = home;
    }
}
```

* `struct Hit : IEvent` is the event. Its fields are the values it carries.
* `[On<Hit>]` runs the method when this player gets a `Hit`.
* `[On<Events.Spawned>]` does the same for a [built-in event](#built-in-events).
{% endtab %}
{% tab title="Godot" %}
{% code title="player.gd" %}
```gdscript
class_name Player
extends SimulatedIdentity

signal hit(damage: int)

var hp := 3
var home := Vector3.ZERO


#@on(spawned)
func _placed() -> void:
	home = position


#@on(hit)
func _hurt(damage: int) -> void:
	hp -= damage
	if hp > 0:
		return
	hp = 3
	position = home
```
{% endcode %}

* `signal hit(damage: int)` is the event. Its parameters are the values it carries.
* `#@on(hit)` runs the function when this player gets a `hit`.
* `#@on(spawned)` does the same for a [built-in event](#built-in-events).
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Player.cs" %}
```csharp
public struct Hit : IEvent
{
    public int Damage;
}

public partial class Player : SimulatedIdentity
{
    public int Hp = 3;
    public Vector3 Home;

    [On<Events.Spawned>]
    void Placed() => Home = Position;

    [On<Hit>]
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

* `struct Hit : IEvent` is the event. Its fields are the values it carries.
* `[On<Hit>]` runs the method when this player gets a `Hit`.
* `[On<Events.Spawned>]` does the same for a [built-in event](#built-in-events).
{% endtab %}
{% tab title="Three.js" %}
{% code title="player.ts" %}
```ts
import { Events, MatchEvent, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";

export class Hit extends MatchEvent {
    damage: i32 = 1;
}

export class Player extends Simulated {
    hp: i32 = 3;
    home = Vec3.zero;

    @on(Events.Spawned) placed() {
        this.home = this.position;
    }

    @on(Hit) hurt(hit: Hit) {
        this.hp -= hit.damage;
        if (this.hp > 0) return;
        this.hp = 3;
        this.position = this.home;
    }
}
```
{% endcode %}

* `class Hit extends MatchEvent` is the event. Its fields are the values it carries.
* `@on(Hit)` runs the method when this player gets a `Hit`.
* `@on(Events.Spawned)` does the same for a [built-in event](#built-in-events).
{% endtab %}
{% tab title="Unreal" %}
{% code title="Hero.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Hero.generated.h"

USTRUCT()
struct FStruck : public FMatchEvent
{
	GENERATED_BODY()

	UPROPERTY() int32 Damage = 1;
};

UCLASS()
class AHero : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Hp = 3;
	UPROPERTY() FVector Home = FVector::ZeroVector;

	ON(Spawned) void Placed() { Home = GetActorLocation(); }

	ON(Struck) void Hurt(const FStruck& Struck)
	{
		Hp -= Struck.Damage;
		if (Hp > 0) return;
		Hp = 3;
		SetActorLocation(Home);
	}
};
```
{% endcode %}

* `struct FStruck : public FMatchEvent` is the event. Its `UPROPERTY`s are the values it carries.
* `ON(Struck)` runs the method when this hero gets an `FStruck`. Leave out the `F`.
* `ON(Spawned)` does the same for a [built-in event](#built-in-events).

In a Blueprint, use a node such as **On Struck (Simulated)**. See [Blueprints](../unreal/blueprints.md).
{% endtab %}
{% endtabs %}

## Send it to an object

These spikes hit every player who comes too close:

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
        {
            var offset = player.transform.position - transform.position;
            if (offset.magnitude < reach)
                player.Send(new Hit { damage = 1 });
        }
    }
}
```

`player.Send(...)` sends the event to that player only.
{% endtab %}
{% tab title="Godot" %}
{% code title="spikes.gd" %}
```gdscript
class_name Spikes
extends SimulatedIdentity

var reach := 1.0


#@simulate
func _prick(_delta: float) -> void:
	for player: Player in Simulated.find_all(Player):
		if player.position.distance_to(position) < reach:
			player.hit.emit(1)
```
{% endcode %}

`player.hit.emit(...)` sends the event to that player only.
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
                player.Send(new Hit { Damage = 1 });
    }
}
```
{% endcode %}

`player.Send(...)` sends the event to that player only.
{% endtab %}
{% tab title="Three.js" %}
{% code title="spikes.ts" %}
```ts
import { simulate, Simulated } from "@purrnet/cheetah";
import { Hit, Player } from "./player.js";

export class Spikes extends Simulated {
    reach = 1;

    @simulate prick() {
        for (const player of Player.findAll())
            if (player.position.distance(this.position) < this.reach)
                player.send(Hit, { damage: 1 });
    }
}
```
{% endcode %}

`player.send(...)` sends the event to that player only.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Spikes.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Hero.h"
#include "Simulated.h"
#include "Spikes.generated.h"

UCLASS()
class ASpikes : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Reach = 100;

	SIMULATE() void Prick()
	{
		for (AHero* Hero : Match::FindAll<AHero>())
			if (FVector::Dist(Hero->GetActorLocation(), GetActorLocation()) < Reach)
				Hero->Send(FStruck{.Damage = 1});
	}
};
```
{% endcode %}

`Hero->Send(...)` sends the event to that hero only. In a Blueprint, use **Match Send To**.
{% endtab %}
{% endtabs %}

The event doesn't arrive on that line. It arrives at the end of the *tick*, a fixed step of the match's time.

## Send it to everyone

Some events are for the whole match, such as the end of a round. Every object that reacts to the event gets it.

This arena starts a new round every 60 seconds:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct RoundOver : IEvent
{
    public int number;
}

public class Arena : SimulatedIdentity
{
    public int round = 1;
    public float timeLeft = 60;

    [Simulate]
    void Count()
    {
        timeLeft -= Match.deltaTime;
        if (timeLeft > 0) return;
        Match.Send(new RoundOver { number = round });
        timeLeft = 60;
        round++;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
First, create a script for the signals of the whole match, and add it as an autoload named `Events`:

{% code title="events.gd" %}
```gdscript
extends SimulatedEvents

@warning_ignore("unused_signal")
signal round_over(number: int)
```
{% endcode %}

Then emit the signal:

{% code title="arena.gd" %}
```gdscript
class_name Arena
extends SimulatedIdentity

var round_number := 1
var time_left := 60.0


#@simulate
func _count(delta: float) -> void:
	time_left -= delta
	if time_left > 0.0:
		return
	Events.round_over.emit(round_number)
	time_left = 60.0
	round_number += 1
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
    public int Round = 1;
    public float TimeLeft = 60f;

    [Simulate]
    void Count()
    {
        TimeLeft -= Match.DeltaTime;
        if (TimeLeft > 0f) return;
        Match.Send(new RoundOver { Number = Round });
        TimeLeft = 60f;
        Round++;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="arena.ts" %}
```ts
import { Match, MatchEvent, simulate, Simulated, type i32 } from "@purrnet/cheetah";

export class RoundOver extends MatchEvent {
    number: i32 = 0;
}

export class Arena extends Simulated {
    round: i32 = 1;
    timeLeft = 60;

    @simulate count() {
        this.timeLeft -= Match.deltaTime;
        if (this.timeLeft > 0) return;
        Match.send(RoundOver, { number: this.round });
        this.timeLeft = 60;
        this.round += 1;
    }
}
```
{% endcode %}

To react to it, use a `static` method. It runs once for the whole match.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Arena.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Arena.generated.h"

USTRUCT()
struct FRoundOver : public FMatchEvent
{
	GENERATED_BODY()

	UPROPERTY() int32 Number = 0;
};

UCLASS()
class AArena : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Round = 1;
	UPROPERTY() float TimeLeft = 60;

	SIMULATE() void Count()
	{
		TimeLeft -= Match::DeltaTime();
		if (TimeLeft > 0) return;
		Match::Send(FRoundOver{.Number = Round});
		TimeLeft = 60;
		Round++;
	}
};
```
{% endcode %}

In a Blueprint, use **Match Send**.
{% endtab %}
{% endtabs %}

## Play a sound or an effect

The methods above change the match, so they run on every machine. For a sound or an effect, add a method that runs only on this screen.

{% tabs %}
{% tab title="Unity" %}
Add this to `Player`:

```csharp
public AudioSource hitSound;

[On<Hit>, Local]
void PlayHit() => hitSound.Play();
```

| Write | When it runs | Use it for |
|---|---|---|
| `[On<Hit>]` | On every machine, as part of the match | Health, score, spawning |
| `[On<Hit>, Local]` | Only on this screen, instantly | Sounds and effects |
| `[On<Hit>, Local, Verified]` | Only on this screen, once the server confirms it | What must never be wrong, such as "You won!" |
{% endtab %}
{% tab title="Godot" %}
Add this to `player.gd`:

```gdscript
#@on(hit) @local
func _play_hit(_damage: int) -> void:
	($HitSound as AudioStreamPlayer3D).play()
```

| Write | When it runs | Use it for |
|---|---|---|
| `#@on(hit)` | On every machine, as part of the match | Health, score, spawning |
| `#@on(hit) @local` | Only on this screen, instantly | Sounds and effects |
| `#@on(hit) @local @verified` | Only on this screen, once the server confirms it | What must never be wrong, such as "You won!" |
{% endtab %}
{% tab title="Godot C#" %}
Add this to `Player`:

```csharp
[Export] public AudioStreamPlayer3D HitSound;

[On<Hit>, Local]
void PlayHit() => HitSound.Play();
```

| Write | When it runs | Use it for |
|---|---|---|
| `[On<Hit>]` | On every machine, as part of the match | Health, score, spawning |
| `[On<Hit>, Local]` | Only on this screen, instantly | Sounds and effects |
| `[On<Hit>, Local, Verified]` | Only on this screen, once the server confirms it | What must never be wrong, such as "You won!" |
{% endtab %}
{% tab title="Three.js" %}
Add this to `Player`. `playHitSound` is your own function:

```ts
@on(Hit) @local playHit() {
    playHitSound();
}
```

| Write | When it runs | Use it for |
|---|---|---|
| `@on(Hit)` | On every machine, as part of the match | Health, score, spawning |
| `@on(Hit) @local` | Only on this screen, instantly | Sounds and effects |
| `@on(Hit) @local @verified` | Only on this screen, once the server confirms it | What must never be wrong, such as "You won!" |
{% endtab %}
{% tab title="Unreal" %}
Add this to `AHero`:

```cpp
UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> HitSound;

ON(Struck, Local) UFUNCTION() void PlayHit(const FStruck& Struck)
{
	UGameplayStatics::PlaySoundAtLocation(this, HitSound, GetActorLocation());
}
```

| Write | When it runs | Use it for |
|---|---|---|
| `ON(Struck)` | On every machine, as part of the match | Health, score, spawning |
| `ON(Struck, Local) UFUNCTION()` | Only on this screen, instantly | Sounds and effects |
| `ON(Struck, Local, Verified) UFUNCTION()` | Only on this screen, once the server confirms it | What must never be wrong, such as "You won!" |
{% endtab %}
{% endtabs %}

To play it instantly, your machine guesses that the hit happens. Now and then it guesses wrong, as [How Cheetah works](../how-it-works.md#3-your-moves-show-instantly) shows.

For a HUD, see [Listen from a HUD](events/details.md#listen-from-a-hud).

## Built-in events

Cheetah sends these for you:

{% tabs %}
{% tab title="Unity" %}
| Event | When |
|---|---|
| `Events.Spawned` | The object spawned |
| `Events.Destroyed` | The object was destroyed |
| `Events.PlayerJoined`, `Events.PlayerLeft` | A player joined or left the match |
| `Events.Touched`, `Events.Parted` | Two 3D objects started or stopped touching |
{% endtab %}
{% tab title="Godot" %}
| Event | When |
|---|---|
| `spawned` | The node spawned |
| `destroyed` | The node was destroyed |
| `Simulated.player_joined`, `Simulated.player_left` | A player joined or left the match |
| `body_entered`, `body_exited` | A body entered or left an area |
{% endtab %}
{% tab title="Godot C#" %}
| Event | When |
|---|---|
| `Events.Spawned` | The node spawned |
| `Events.Destroyed` | The node was destroyed |
| `Events.PlayerJoined`, `Events.PlayerLeft` | A player joined or left the match |
| `Events.Touched`, `Events.Parted` | Two 3D bodies started or stopped touching |
{% endtab %}
{% tab title="Three.js" %}
| Event | When |
|---|---|
| `Events.Spawned` | The object spawned |
| `Events.Destroyed` | The object was destroyed |
| `Events.PlayerJoined`, `Events.PlayerLeft` | A player joined or left the match. Use a `static` method |
| `Physics3D.Touched`, `Physics3D.Parted` | Two 3D bodies started or stopped touching |
{% endtab %}
{% tab title="Unreal" %}
| Event | When |
|---|---|
| `ON(Spawned)` | The Actor spawned |
| `ON(Destroyed)` | The Actor was destroyed |
| `ON(PlayerJoined)`, `ON(PlayerLeft)` | A player joined or left the match |
| `ON(Touched)`, `ON(Parted)` | Two Actors started or stopped touching |
{% endtab %}
{% endtabs %}

See [all built-in events](events/built-in-events.md).

## Next

* [Commands](commands.md): change the match from a button.
* [Showing the match on screen](views.md): update your UI, animations and effects.
* [Built-in events](events/built-in-events.md): the full list, and players who come back after losing their connection.
* [More about events](events/details.md): listen from a HUD, and the rules for events.

{% tabs %}
{% tab title="Unity" %}
* [C# events, UnityEvents and delegates](../unity/csharp-events.md): use them between simulated scripts.
{% endtab %}
{% tab title="Godot C#" %}
* [C# events](../godot-csharp/csharp-events.md): use them between simulated scripts.
{% endtab %}
{% endtabs %}
