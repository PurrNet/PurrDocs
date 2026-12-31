---
title: "Rollback netcode for Unreal Engine 5: PurrNet Cheetah"
description: Free rollback netcode for Unreal Engine 5 in C++ and Blueprints. What works, what it doesn't do yet, and how Cheetah maps onto Actors, UPROPERTYs and Blueprints.
---

# About Cheetah for Unreal

PurrNet Cheetah is a free, MIT-licensed plugin that adds rollback netcode to Unreal Engine 5 ([versions](installation.md#what-you-need)). It is early: see [what works](#what-works) and [what it doesn't do yet](#what-it-doesnt-do-yet). Every machine runs the same deterministic match. Your own input is predicted, and a wrong prediction is rolled back and replayed for you.

Your game's C++ and Blueprints run as a multiplayer match. You write ordinary Actors and mark the parts that belong to the match. Levels, Blueprints, the Details panel, meshes and your HUD stay the Unreal you know.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

## How Cheetah maps onto Unreal

*Simulated* means part of the match: the same on every machine. *Local* means only on this machine.

| You want | You write |
|---|---|
| A simulated Actor | A class that derives from `ASimulatedActor`, or a Blueprint of one |
| A part several Actors share, such as health | A class that derives from `USimulatedComponent` |
| A field shared by every machine | A member with `UPROPERTY` |
| A local field | A member without `UPROPERTY` |
| Code that runs every tick (a fixed step of the match's time) | `SIMULATE()` |
| The same, with the input of the player who owns the Actor | `SIMULATE(WithOwner)` |
| Code that runs on an event of the match | `ON(...)` |
| A button that changes the match | A `COMMAND(...)` method |
| Sounds, materials, labels | `Tick`, `BeginPlay` and `EndPlay` |
| A new Actor in the match | `Match::Spawn`, never `SpawnActor` |
| Physics | A **Purr Body** component in place of Simulate Physics ([Physics in Unreal](physics.md)) |

This is an Actor from the Arena sample:

{% code title="Target.h" %}
```cpp
UCLASS()
class PURRARENA_API ATarget : public ASimulatedActor
{
	GENERATED_BODY()

public:
	ATarget();

	UPROPERTY(EditAnywhere, Category = "Target") float Sway = 200;
	UPROPERTY(EditAnywhere, Category = "Target") float Pace = 1;
	UPROPERTY() int32 Hp = 3;
	UPROPERTY() bool bDown = false;
	UPROPERTY() FVector Home = FVector::ZeroVector;
	UPROPERTY() float Clock = 0;
	UPROPERTY() FMatchTask Rising;

	ON(Spawned) void Setup();
	SIMULATE() void Slide();
	ON(Damaged) void Hurt(const FDamaged& D);
	ON(Restarted) void Reset();

	// This machine's: what the player sees
	virtual void Tick(float DeltaSeconds) override;
	ON(Damaged, Local) UFUNCTION() void ShowHit(const FDamaged& D);

	UPROPERTY(VisibleAnywhere, Category = "Target") TObjectPtr<UStaticMeshComponent> Mesh;

private:
	FMatchTask RiseLater();
	void Rise();

	float Flash = 0;
};
```
{% endcode %}

* **Shared by every machine:** `Hp`, `bDown` and the other `UPROPERTY` fields. `Slide` moves the target every tick, and `Hurt` takes a hit.
* **Local:** `Tick` and `ShowHit` color the target and flash it when it's hit. `Flash` has no `UPROPERTY`, so it is a local timer for that flash.
* **The exception:** `Mesh` is a `UPROPERTY`, but the match can't hold its type, so it stays Unreal's.

### Fields

A `UPROPERTY` field is rolled back with the match and checked every tick. A field without it isn't sent and isn't checked.

### Local code

`Tick`, `BeginPlay` and `EndPlay` run on this machine, as always in Unreal. They read the match's fields as this frame shows them. If they write to one, you get an error at that line.

Two more kinds of method are local: an `ON(Event, Local) UFUNCTION()` handler, and a `VIEW_CALL() UFUNCTION()` method that simulated code calls. See [Showing the match on screen](../simulated-code/views.md).

### Commands

Declare `COMMAND(WithOwnership) void Jump();` in the class. Send it from local code with `Runner->SendCommand<&ARunner::Jump>();`.

### Blueprints

A graph that begins at **Simulated Tick** or another simulated event is part of the match. Event Tick, Begin Play and every other event are local. See [Blueprints](blueprints.md).

## Errors point at your line

`purr`, the program that builds your match, reads your C++ when you press Play. Some lines can't run in the match: a call to `GetWorld()`, Unreal's own random, or a write to a match field from `Tick`.

When it finds one, Play stops. The **Output Log** shows the file, the line and what to write instead. In a simulated Blueprint graph, the error shows on the node.

## What works

Cheetah for Unreal is early. It is younger than Cheetah for Unity and Godot, and the names you write (the marks, `Match::`, the Blueprint nodes) may still change.

* **Code:** C++ classes, simulated components and Blueprints, with their fields, events, commands and interfaces.
* **Input:** keyboard, mouse, gamepad, touch, Enhanced Input actions, and input your own code works out.
* **Movement:** Actors move smoothly between ticks, attached ones too.
* **Waiting:** methods that wait with `co_await`, timers, and a Blueprint's Delay nodes and Timelines.
* **Physics:** bodies, collision, the level's scenery and Landscapes, Physics Constraints and their motors, touches, traces and overlaps. There is a character movement component with Unreal's names, and it pushes what it walks into.
* **World:** animation that affects the match, behavior trees, navigation, procedural geometry and endless worlds.
* **Levels:** one match goes on from level to level.
* **Time:** pause and slow motion for everyone.
* **Playing together:** rooms on PurrNet's relay, joining by address, dedicated servers, and a check of who may join.
* **Saving:** save a match to disk and load it back.
* **Editing during Play:** save C++ or compile a Blueprint, and the match goes on in the new code. With [Shared Play](../multiplayer/shared-play.md), other players' editors can take the change too.
* **Tools:** the **Cheetah Time Travel** window, the desync check, and the developer console in Unreal's own console.
* **Packaging:** games for Windows and Linux, x64.

## What it doesn't do yet

* **2D physics.** Hold 3D bodies in a plane instead, with **Project Settings > Physics > Default Degrees of Freedom** or a Purr Body's **Plane**, and a character with [Constrain to Plane](physics.md#make-a-side-scroller).
* **`ACharacter`.** Put its mesh and Animation Blueprint on a simulated Actor with a Purr Character Movement. That one walks, jumps, falls and crouches. It doesn't swim or fly.
* **Split screen.** There is one local player per machine.
* **Joining from another gameplay level.** A player joins from the level the match plays, or from a menu level.
* **World Partition streaming.** The whole level is in the match.
* **Some C++ in simulated code:** pointers to values, `TOptional`, `TFunction`, and templates of your own.
* **Motion Matching and Linked Anim Layers** in the match.
* **Packages for Android, iOS and consoles.** Mac is written for but not yet tried.
* **A Blueprint version of the Arena sample.**

Each page of these docs says what differs in Unreal.

## Next

* [How Cheetah works](../how-it-works.md): the ideas, the same in every engine.
* [The Arena sample](installation.md#play-the-arena-sample): a small game with short, commented C++. A good first one to read.
* [Blueprints](blueprints.md): simulated graphs and their nodes.
