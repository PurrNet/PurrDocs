---
description: What you need to use PurrNet Cheetah in Unreal Engine 5.8, what works so far, and how Cheetah maps onto Actors, UPROPERTYs and Blueprints.
---

# Cheetah for Unreal

In Unreal, your game's C++ and Blueprints run as the match. You write ordinary Actors, and you mark the parts the match runs: an Actor is part of the match when its class derives from `ASimulatedActor`, and its methods are the match's when they carry a mark such as `SIMULATE` or `ON`. Everything else is the Unreal you know: levels, Blueprints, the Details panel, meshes and your own HUD.

## What you need

* Unreal Engine 5.8 and its C++ build tools. On Windows, install **Game development with C++** in Visual Studio.
* A Windows, Linux or Mac editor: the plugin is made for those three. Unreal compiles it from source when you open the project, so you need the build tools even if you write only Blueprints.

## Cheetah for Unreal is early

Cheetah for Unreal works: a match runs when you press Play, other players join it through PurrNet's relay, and the Arena sample is a small game you can play with friends. But it is younger than Cheetah for Unity and Godot. The names you write (the marks, `Match::`, the Blueprint nodes) may still change before they are final, and some features of the other engines aren't built for Unreal yet.

**What works**

* C++ classes, simulated components and Blueprints, with their fields and simulated graphs, run on Play. They hear and send events, and have commands.
* The player's keyboard, mouse, gamepad, touch and Enhanced Input actions reach the match, and so does input your own code works out.
* Actors move smoothly between ticks, parented ones too.
* Methods that wait with `co_await`, and a Blueprint's Delay nodes.
* Physics: bodies, simple collision, the level's scenery and Landscapes, Physics Constraints, touches, traces and overlaps, and a character movement component with Unreal's names.
* Hosting, joining by a room code and leaving through PurrNet's relay, joining by address, a dedicated server built from the editor, and a check of who may join.
* Saving C++ or compiling a Blueprint while Play runs: the match that plays goes on in the new code.
* The **Cheetah Time Travel** window, the desync check, and the developer console in Unreal's own console.
* Packaged Windows games, with a match for each level.

**What isn't built yet**

* One match that goes on from level to level: opening another level ends the match and starts that level's.
* 2D physics, animation the match depends on, behavior trees, procedural geometry and endless worlds.
* A View lambda, which C++ can't run, and a view call made from a Blueprint alone. Local handlers and `VIEW_CALL()` methods do that job.
* Timers and Timelines. Wait with `co_await Match::Wait` in C++, or with Delay in a Blueprint.
* A Blueprint graph that overrides a C++ virtual method.
* Complex collision on simulated Actors, a Landscape's holes, and a character that pushes bodies.
* Linking a PurrNet project from the editor, inspectors and file templates.
* Other players' machines taking in code you change while you play.
* Packaged games for Android, iOS and consoles. Mac and Linux packages are written for but not yet tried.
* A Blueprint version of the Arena sample.

Each page of these docs says, for Unreal, what is and isn't there yet.

## How Cheetah maps onto Unreal

Cheetah's ideas are the same in every engine ([How Cheetah works](../how-it-works.md)). In Unreal they look like this:

* **A simulated Actor** derives from `ASimulatedActor`, or is a Blueprint of one. A part several Actors share (health, an inventory) derives from `USimulatedComponent`.
* **A field with `UPROPERTY` is the match's**: the same on every machine, rolled back with the match and checked every tick. A member without `UPROPERTY` is this machine's alone. It isn't sent and isn't checked.
* **`SIMULATE`, `ON` and `COMMAND` methods change the match.** A `SIMULATE()` method runs once a tick on every machine, `SIMULATE(WithOwner)` with the input of the player who owns the Actor. An `ON(...)` method runs when the match says an event, and a `COMMAND(...)` method when a player asks for one.
* **`Tick`, `BeginPlay` and `EndPlay` only show the match.** They are Unreal's own, run on this machine every frame. They read the match's fields as this frame shows them, and play sounds, flash materials and update labels. Writing a field of the match there is an error, at its line.
* **A button changes the match with a command**: `COMMAND(WithOwnership) void Jump();` in the class, sent by `Runner->SendCommand<&ARunner::Jump>();` from this machine's code.
* **What only this machine shows** goes in `Tick`, in an `ON(Event, Local) UFUNCTION()` handler, or in a `VIEW_CALL() UFUNCTION()` method that simulated code calls ([What only this machine shows](../simulated-code/views.md)).
* **Spawning** is `Match::Spawn`, never `SpawnActor`, so every machine has the Actor.
* **Physics** is a **Purr Body** component in place of Simulate Physics, because Unreal's own physics doesn't give the same result on two machines ([Physics](physics.md)).
* **Blueprints** are simulated too. A graph that begins at **Simulated Tick** or another simulated event is the match's; Event Tick, Begin Play and every other event are this machine's ([Blueprints](blueprints.md)).

Here is an Actor from the Arena sample with each part marked:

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

`Hp`, `bDown` and the rest are the match's. `Slide` moves the target every tick, and `Hurt` takes a hit, on every machine. `Tick` and `ShowHit` color the target and flash it when it's hit, on this machine only, and `Flash`, with no `UPROPERTY`, is this machine's own timer for that flash. `Mesh` is a `UPROPERTY` too, but it holds a type the match can't hold, so it stays Unreal's.

## Errors at your line

`purr`, the program that builds your match, reads your C++ when you press Play. When a line can't run in the match (a call to `GetWorld()`, Unreal's own random, a write to a match field from `Tick`), Play stops and the **Output Log** says what's wrong, at the file and line of your C++, with what to write instead. A node a simulated Blueprint graph can't have shows the error on the node itself.

## The Arena sample

[Download Arena for Unreal](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-arena.zip): run, shoot crates and hit targets, alone or with others. It is a separate Unreal 5.8 project that includes Cheetah, and its C++ is short and commented, so it's a good first game to read ([Installation](installation.md#the-arena-sample)).

## In this chapter

* [Installation](installation.md): the plugin from a ZIP or git, your module's `Build.cs`, the first Play, the Arena sample, your project key and packaging.
* [Blueprints](blueprints.md): simulated graphs, their event nodes, the **Match Command** node, and what a simulated graph can and can't have.
* [Input](input.md): keys, axes and Enhanced Input actions in simulated code, and input of your own with `Session::SetInput`.
* [Physics](physics.md): the **Purr Body** and **Purr Character Movement** components, collision, touches, traces and overlaps.
* [Hosting and joining](playing-together.md): `UPurrMatch`, room codes, joining by address, a dedicated server and who may join.
* [The console and dev commands](console.md): `cheetah help`, development commands, local commands and shortcuts.

## Start

1. [Install Cheetah](installation.md).
2. Make [your first game](../getting-started/your-first-game.md).
3. Read [the Arena shooter](../getting-started/arena-shooter.md), which walks through the Arena sample.
