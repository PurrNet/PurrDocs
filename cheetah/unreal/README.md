---
description: What works in PurrNet Cheetah for Unreal Engine 5.8, what isn't built yet, and how Cheetah maps onto Actors, UPROPERTYs and Blueprints.
---

# About Cheetah for Unreal

With Cheetah, your game's C++ and Blueprints run as a multiplayer match. You write ordinary Actors and mark the parts that belong to the match. Levels, Blueprints, the Details panel, meshes and your HUD stay the Unreal you know.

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

* **Code:** C++ classes, simulated components and Blueprints, with their fields, events and commands.
* **Input:** keyboard, mouse, gamepad, touch, Enhanced Input actions, and input your own code works out.
* **Movement:** Actors move smoothly between ticks, parented ones too.
* **Waiting:** methods that wait with `co_await`, and a Blueprint's Delay nodes.
* **Physics:** bodies, simple collision, the level's scenery and Landscapes, Physics Constraints, touches, traces and overlaps. There is a character movement component with Unreal's names.
* **Playing together:** hosting, joining by a room code and leaving, through PurrNet's relay. Joining by address, a dedicated server built from the editor, and a check of who may join.
* **Editing during Play:** save C++ or compile a Blueprint, and the match goes on in the new code.
* **Tools:** the **Cheetah Time Travel** window, the desync check, and the developer console in Unreal's own console.
* **Packaging:** Windows games, with a match for each level.

The editor runs on Windows, Linux or Mac.

## What isn't built yet

* One match that goes on from level to level. Opening another level ends the match and starts that level's.
* 2D physics, animation that affects the match, behavior trees, procedural geometry and endless worlds.
* A View lambda, which C++ can't run, and a view call made from a Blueprint alone. Use local handlers and `VIEW_CALL()` methods.
* Timers and Timelines. Wait with `co_await Match::Wait` in C++, or with Delay in a Blueprint.
* A Blueprint graph that overrides a C++ virtual method.
* Complex collision on simulated Actors, a Landscape's holes, and a character that pushes bodies.
* Linking a PurrNet project from the editor, inspectors and file templates.
* Other players' machines taking in code you change while you play.
* Packaged games for Android, iOS and consoles. Mac and Linux packages are written for but not yet tried.
* A Blueprint version of the Arena sample.

Each page of these docs says what is and isn't there yet for Unreal.

## Next

* [How Cheetah works](../how-it-works.md): the ideas, the same in every engine.
* [The Arena sample](installation.md#play-the-arena-sample): a small game with short, commented C++. A good first one to read.
* [Blueprints](blueprints.md): simulated graphs and their nodes.
