---
description: Which class a simulated script extends, what belongs to the match and what to this machine, what runs each tick, and the types a field may have.
---

# Simulated scripts

Once your first game runs, this is the page to read next. It covers what you write every day with Cheetah: which class
a script extends, which of its fields belong to the match and which to this machine, what runs each tick, and which
types a field may have.

A script is part of the match when it is a simulated class. Every machine runs the match's code the same way, on the
same ticks, with the same values. That code is predicted, rolled back and checked every tick, so it has to give exactly
the same result everywhere. Every other script (a HUD, a camera, a sound) stays a plain script and runs on this machine
alone, as it always did.

{% tabs %}
{% tab title="Unity" %}
A simulated class is a class that derives from `SimulatedIdentity`.
{% endtab %}
{% tab title="Godot" %}
A simulated class is a script that extends `SimulatedIdentity`, or one of the simulated bodies.
{% endtab %}
{% tab title="Godot C#" %}
A simulated class is a class that derives from `SimulatedIdentity`, or from one of the simulated Godot body base
classes.
{% endtab %}
{% tab title="Three.js" %}
A simulated class is a class that extends `Simulated`.
{% endtab %}
{% tab title="Unreal" %}
A simulated class is an Actor class that derives from `ASimulatedActor`, or a component that derives from
`USimulatedComponent`. A Blueprint of either is simulated too (see [Blueprints](../unreal/blueprints.md)).
{% endtab %}
{% endtabs %}

## A first look

Here is one enemy with everything this page talks about. The comments say whose each line is: the match's, shared by
every machine, or this machine's alone.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Enemy : SimulatedIdentity                   // in place of MonoBehaviour, on a prefab or a scene's object
{
    public int hp = 3;                                   // the match's: the same on every machine
    public float speed = 2;                              // the match's, set in the Inspector
    public Enemy leader;                                 // another simulated object
    public static float rage = 1;                        // the match's, one for the whole match
    [Local] public float flash;                          // this machine's
    public Animator animator;                            // one of Unity's objects: this machine's

    [On<Events.Spawned>]                                 // once it, and what was made with it, is made
    void Ready()
    {
        if (leader != null) speed = leader.speed;
    }

    [Simulate]                                           // every tick, on every machine
    void Move() => transform.localPosition += transform.localRotation * Vector3.forward * speed * rage * Match.deltaTime;

    void Update() => flash = Mathf.Max(0, flash - Time.deltaTime);   // Unity's, every frame, this machine
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="enemy.gd" %}
```gdscript
class_name Enemy
extends SimulatedIdentity

@export var speed := 2.0                                 # the match's, set in the Inspector
var hp := 3                                              # the match's: the same on every machine
var leader: Enemy                                        # another simulated node
static var rage := 1.0                                   # the match's, one for the whole match
var _flash := 0.0                                        # this machine's


func _ready() -> void:
	Simulated.on(spawned, _on_spawned)                   # once it, and what was made with it, is made
	Simulated.on(tick, _move)                            # every tick, on every machine


func _on_spawned() -> void:
	if leader != null:
		speed = leader.speed


func _move(delta: float) -> void:
	position += -basis.z * speed * rage * delta


func _process(delta: float) -> void:                     # Godot's, every frame, this machine
	_flash = maxf(0.0, _flash - delta)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Enemy.cs" %}
```csharp
public partial class Enemy : SimulatedIdentity           // in place of Node3D
{
    public int Hp = 3;                                   // the match's: the same on every machine
    [Export] public float Speed = 2f;                    // the match's, set in the Inspector
    public Enemy Leader;                                 // another simulated node
    public static float Rage = 1f;                       // the match's, one for the whole match
    [Local] public float Flash;                          // this machine's
    [Export] public AnimationPlayer Animator;            // one of Godot's nodes: this machine's

    [On<Events.Spawned>]                                 // once it, and what was made with it, is made
    void Ready()
    {
        if (Leader != null) Speed = Leader.Speed;
    }

    [Simulate]                                           // every tick, on every machine
    void Move() => Position -= Basis.Z * Speed * Rage * Match.DeltaTime;

    public override void _Process(double delta)          // Godot's, every frame, this machine
    {
        Flash = Mathf.Max(Flash - (float)delta, 0f);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="enemy.ts" %}
```ts
import { Events, local, Match, on, simulate, Simulated, Vec3, view, type i32 } from "@purrnet/cheetah";
import type { Object3D } from "three";

export class Enemy extends Simulated {
    hp: i32 = 3;                                         // the match's: the same on every machine
    speed = 2;
    leader: Enemy | null = null;                         // another simulated object
    static rage = 1;                                     // the match's, one for the whole match
    @local flash = 0;                                    // this machine's

    @on(Events.Spawned) ready() {                        // once it, and what was made with it, is made
        if (this.leader !== null) this.speed = this.leader.speed;
    }

    @simulate move() {                                   // every tick, on every machine
        const step = this.speed * Enemy.rage * Match.deltaTime;
        this.position = this.position.add(this.rotation.rotate(Vec3.forward).scale(step));
    }

    @view show(model: Object3D) {                        // the page's, every frame, this machine
        this.flash = Math.max(0, this.flash - 0.016);
        model.visible = this.hp > 0;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Enemy.h" %}
```cpp
UCLASS()
class AEnemy : public ASimulatedActor                     // in place of AActor, in the level or spawned
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Hp = 3;                             // the match's: the same on every machine
	UPROPERTY(EditAnywhere) float Speed = 200;            // the match's, set in the Details panel
	UPROPERTY(EditAnywhere) TObjectPtr<AEnemy> Leader;    // another simulated Actor
	float Flash = 0;                                      // no UPROPERTY: this machine's

	ON(Spawned) void Ready();                             // once it, and what was made with it, is made
	SIMULATE() void Move();                               // every tick, on every machine

	virtual void Tick(float DeltaSeconds) override;       // Unreal's, every frame, this machine
};
```
{% endcode %}

{% code title="Enemy.cpp" %}
```cpp
void AEnemy::Ready()
{
	if (Leader) Speed = Leader->Speed;
}

void AEnemy::Move()
{
	AddActorWorldOffset(GetActorForwardVector() * Speed * Match::DeltaTime());
}

void AEnemy::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	Flash = FMath::Max(Flash - DeltaSeconds, 0.0f);
}
```
{% endcode %}

Simulated C++ keeps no `static`: a static isn't rolled back, so machines would differ, and it's refused with what to
write instead (a `UPROPERTY` of the class, or a `constexpr` outside it). Keep a value for the whole match in a
`UPROPERTY` of one Actor.
{% endtab %}
{% endtabs %}

Reading it from top to bottom:

- `hp`, `speed` and `leader` are the match's. Every machine has the same values, and only the match's code changes
  them.
- `rage` is static, so there is one value for the whole match.
- `flash` is this machine's. It fades a hit flash on screen and never needs to be the same anywhere else.
- The spawned handler runs once the enemy, and everything made with it, exists. That is the place to read another
  object such as `leader`.
- The tick method moves the enemy every tick, on every machine.
- The last method is your engine's own per-frame code. It runs on this machine only, and it can read the match but not
  change it.

The rest of the page goes through each of these in turn.

## Which class to extend

{% tabs %}
{% tab title="Unity" %}
Derive from `SimulatedIdentity` in place of `MonoBehaviour`, and put the script on a prefab or an object of a scene as
usual.

Your colliders are the match's as you made them. A body the match moves is a `PurrRigidbody` (in 2D, a
`PurrRigidbody2D`) beside your script, in place of Unity's `Rigidbody`. See [Physics](../world/physics/README.md) and
[2D physics](../world/physics-2d/README.md).

If you already have `MonoBehaviour` scripts, [Making your scripts simulated](../unity/making-scripts-simulated.md)
shows how to turn them into simulated ones.
{% endtab %}
{% tab title="Godot" %}
Pick the simulated class that matches the node you would have used:

| Extend | In place of | For |
|---|---|---|
| `SimulatedIdentity` | `Node3D` | Anything in 3D without physics |
| `SimulatedIdentity2D` | `Node2D` | Anything in 2D without physics, and 2D managers |
| `SimulatedRigidBody3D`, `SimulatedRigidBody2D` | `RigidBody3D`, `RigidBody2D` | A body that falls and collides |
| `SimulatedCharacterBody3D`, `SimulatedCharacterBody2D` | `CharacterBody3D`, `CharacterBody2D` | A character moved by its velocity and the slide (see [Physics](../world/physics/README.md)) |
| `SimulatedAnimatableBody3D`, `SimulatedAnimatableBody2D` | `AnimatableBody3D`, `AnimatableBody2D` | A moving platform or door |
| `SimulatedArea3D`, `SimulatedArea2D` | `Area3D`, `Area2D` | A zone that notices who enters and leaves |
| `SimulatedComponent` | `Node` | A child that adds data to the simulated node above it |

Walls and floors need no script: plain `StaticBody3D`, `StaticBody2D` and `TileMapLayer` nodes of your main scene are
in the match by themselves. A game is 3D or 2D, so its simulated bodies are all of one kind.

Two more have no node of their own:

- `SimulatedSystem`, in place of `RefCounted`, holds code that runs over many nodes (see
  [Code over many objects](#code-over-many-objects)).
- `SimulatedEvents` is an autoload of signals the whole match hears (see [Events](events.md)).
{% endtab %}
{% tab title="Godot C#" %}
Pick the simulated class that matches the node you would have used:

| Extend | In place of | For |
|---|---|---|
| `SimulatedIdentity` | `Node3D` | Anything in 3D without physics |
| `SimulatedIdentity2D` | `Node2D` | Anything in 2D without physics, and 2D managers |
| `SimulatedRigidBody3D`, `SimulatedRigidBody2D` | `RigidBody3D`, `RigidBody2D` | A body that falls and collides |
| `SimulatedCharacterBody3D`, `SimulatedCharacterBody2D` | `CharacterBody3D`, `CharacterBody2D` | A character moved by its velocity and the slide (see [Physics](../world/physics/README.md)) |
| `SimulatedAnimatableBody3D`, `SimulatedAnimatableBody2D` | `AnimatableBody3D`, `AnimatableBody2D` | A moving platform or door |
| `SimulatedArea3D`, `SimulatedArea2D` | `Area3D`, `Area2D` | A zone that notices who enters and leaves |
| `SimulatedComponent` | `Node` | A child that adds data to the simulated node above it |

Walls and floors need no script: plain `StaticBody3D`, `StaticBody2D` and `TileMapLayer` nodes of your main scene are
in the match by themselves. A game is 3D or 2D, so its simulated bodies are all of one kind.
{% endtab %}
{% tab title="Three.js" %}
Extend `Simulated`. Each class is an entity of the match, and the match makes it: you write `Enemy.spawn({ ... })`
(see [Spawning](spawning.md)), and `new Enemy()` is refused. A body or a collider is a part you give it (see
[Physics](../world/physics/README.md)).
{% endtab %}
{% tab title="Unreal" %}
Derive an Actor from `ASimulatedActor` in place of `AActor`. Place it in a level, or spawn it with `Match::Spawn` (see
[Spawning](spawning.md)). A Blueprint of the class is simulated too.

A part that several Actors have (health, an inventory) is a component that derives from `USimulatedComponent`, with
match fields and `SIMULATE`, `ON` and `COMMAND` methods of its own. An Actor has one of each class (see
[Code over many objects](#code-over-many-objects)).

The Actor's collision (a Box, Sphere or Capsule Component, or a Static Mesh's simple collision) is the match's. A body
the match moves has a **Purr Body** component in place of Simulate Physics (see [Physics](../unreal/physics.md)).
{% endtab %}
{% endtabs %}

## The match's and this machine's

Every field and every method of a simulated script is either the match's or this machine's. The difference decides
what is sent, what is rolled back and who may change it.

- **The match's fields** are sent, rolled back and checked every tick, and are the same on every machine. Only the
  match's code changes them.
- **Statics** of a simulated class are the match's too: one value for the whole match, which starts again at its first
  value when a match starts.
- **A local field** is this machine's. It is never sent, rolled back or checked, and this machine's code reads and
  writes it.
- **This machine's code reads the match.** A plain script, the page or a view method reads a simulated object's fields
  as this frame shows them, and changes nothing of the match. To change the match, send a [command](commands.md).

A floating-point field is read blended between the last tick and this one, the same way a moving object is shown
gliding. So a timer that goes from 0.1 back to 60 reads the values in between for one frame. Anything that must show
exactly goes in an integer field (whole seconds left, say), which isn't blended.

{% tabs %}
{% tab title="Unity" %}
In Unity, a local field is a `[Local]` field, and a view method is a `[View]` method (see
[What only this machine shows](views.md)).

- **A field of one of Unity's objects** (an `Animator`, a `Material`, an `AudioSource`, a `ParticleSystem`) is this
  machine's: the match never holds it. A field of a simulated script's type, a `GameObject` or a `Transform` set in the
  Inspector is the match's: it names that object.
- **A static only plain C# uses** stays plain C#'s, this machine's own.
- A plain script that writes a match field is refused (PCS0506): make the write a `[Command]`, or the field `[Local]`.
  One that calls a `[Simulate]`, `[On<T>]` or `[View]` method is refused (PCS0507): call a `[Command]` instead.
- `isOwner` is this machine's answer. Read it in a `[View]`, an `[On<T>, Local]` handler or plain C#. It is refused in
  the match's code (PCS0587): compare `owner` with a player there (see [Spawning](spawning.md#owners)).
{% endtab %}
{% tab title="Godot" %}
In GDScript, **a leading underscore says which is which**. `var _flash`, `static var _cache` and
`@onready var _visual` are this machine's. Every other field, typed, is the match's. A view method is `_process`.

- **A node dragged into a field in the Inspector** (`@export var goal: Goal`, `@export var doors: Array[Door]`) is the
  match's too. It has to be one the match has: a simulated script's node, or a physics body. For any other node (a
  camera, a label), start the field's name with `_`. Simulated code that names a field starting with `_` is refused
  (PGD0074).
- **Simulated functions** are the ones you connect with `Simulated.on` or `Simulated.command`, and the helpers they
  call. A helper's name doesn't start with `_`.
{% endtab %}
{% tab title="Godot C#" %}
In Godot C#, a local field is a `[Local]` field, and a view method is a `[View]` method or an unmarked `_Process` (see
[What only this machine shows](views.md)).

- **A field of one of Godot's nodes** that isn't simulated (an `AnimationPlayer`, a `Label3D`, a `Control`) is this
  machine's: the match never holds it. A field of a simulated script's type (`[Export] public Door Other;`, `Door[]`)
  is the match's: it names that node.
- `IsOwner` is this machine's answer, and it is refused in the match's code (PCS0587): compare `OwnerId` with a player
  there.
{% endtab %}
{% tab title="Three.js" %}
In Three.js, a local field is an `@local` field, and a view method is an `@view` method (see
[What only this machine shows](views.md)). The page's own code (the DOM, your Three.js scene) is this machine's too.
{% endtab %}
{% tab title="Unreal" %}
In Unreal, **a field with `UPROPERTY` is the match's**, and a member without one is this machine's. Unreal's own
`Tick`, `BeginPlay` and `EndPlay` are this machine's code (see [What only this machine shows](views.md)).

- **A field of a type the match can't hold** (a `UStaticMeshComponent`, a `UTextRenderComponent`) is this machine's,
  even with `UPROPERTY`: Unreal keeps it. A pointer to a simulated Actor is the match's: it names that Actor.
- Simulated code that reads a member without `UPROPERTY` is refused (PUE0006): it's this machine's alone. So a
  forgotten `UPROPERTY` isn't silent.
- What `Tick`, `BeginPlay` or a local handler writes to the match (a match field, the Actor's place, a direct call of a
  `SIMULATE`, `ON` or `COMMAND` method) is refused too (PUE0006), since the next frame would undo it. Send a
  [command](commands.md) instead.
- `IsOwner()` is this machine's answer. In the match's code, compare `OwnerId` with a player.
{% endtab %}
{% endtabs %}

## What every simulated object has

The simulated classes give your script a few members of their own: its owner, whether this machine owns it, and calls
to change the owner. [Owners](spawning.md#owners) explains them.

{% tabs %}
{% tab title="Unity" %}
`owner`, `isOwner`, `entity`, `GiveOwnership(player)` and `RemoveOwnership()` (see [Spawning](spawning.md)).
{% endtab %}
{% tab title="Godot" %}
Your own fields and functions need other names than these (Godot refuses a second `alive`, say):

| Name | What it is |
|---|---|
| `owner_id` | The player who owns the node, or 0 for nobody ([Owners](spawning.md#owners)) |
| `is_owner` | Whether this machine's player owns it. For plain code and views |
| `alive` | For plain code and views. A destroyed node is hidden first because a correction can bring it back. In simulated code, use `is_instance_valid(target)` to check for a nonempty reference |
| `entity` | Which of the match's entities the node shows. Empty until the match makes it |
| `give_ownership(player)`, `remove_ownership()` | Change the owner, in simulated code |
| `tick` | The signal of every tick: `Simulated.on(tick, _move)` |
| `early_spawned`, `spawned`, `destroyed` | Signals: the node is made (before its first tick), is in the match, is gone |
| `shown`, `hidden` | Signals: this machine starts or stops showing it ([Hiding state from players](../multiplayer/hiding-state.md)) |
| `joint_broke` | A signal of `SimulatedRigidBody3D` and `SimulatedAnimatableBody3D`: a joint on it broke ([Physics](../world/physics/README.md)) |

A `SimulatedComponent` has `owner_id`, `is_owner`, `alive` and `entity` too.
{% endtab %}
{% tab title="Godot C#" %}
Your own fields and methods need other names than these:

| Name | What it is |
|---|---|
| `OwnerId` | The player who owns the node, `default` for nobody ([Owners](spawning.md#owners)) |
| `IsOwner` | Whether this machine's player owns it. For plain code and views |
| `Alive` | Whether the node is still in the match |
| `Entity` | Which of the match's entities the node shows |
| `GiveOwnership(player)`, `RemoveOwnership()` | Change the owner, in simulated code |
| `Send(value)` | Sends an event to this node ([Events](events.md)) |
{% endtab %}
{% tab title="Three.js" %}
`owner`, `isOwner`, `giveOwnership(player)`, `removeOwnership()`, `snap()` and `destroy()` (see
[Spawning](spawning.md)).
{% endtab %}
{% tab title="Unreal" %}
`OwnerId`, `IsOwner()`, `GiveOwnership(Player)`, `RemoveOwnership()`, `Send(Event)` and `SendCommand<&AClass::Method>(...)`
(see [Spawning](spawning.md) and [Commands](commands.md)). `AActor` already has an `Owner`, so the player who owns the
Actor is `OwnerId`, an `FPlayerID` whose default is nobody.
{% endtab %}
{% endtabs %}

## Every tick

A tick method runs every tick, on every machine, for every object of its class. You can name it as you like.

When a tick method reads input, it reads **the input of the player who owns the object**, on every machine, so every
machine moves that object the same way. An object nobody owns reads **the host's** input. You don't mark whose input
it is: give the object an owner when you spawn it ([Spawning, owners and finding objects](spawning.md)), and its
tick methods follow that player. See [Input](../world/input/README.md) for the details.

{% tabs %}
{% tab title="Unity" %}
A tick method is a method marked `[Simulate]`.
{% endtab %}
{% tab title="Godot" %}
A tick function is one you connect with `Simulated.on(tick, fn)` in `_ready`. Connect what a script runs at the very
top of `_ready()`, one line after another, before anything else. A tick function takes the tick's length, `delta`.
{% endtab %}
{% tab title="Godot C#" %}
A tick method is a method marked `[Simulate]`.
{% endtab %}
{% tab title="Three.js" %}
A tick method is a method marked `@simulate`.
{% endtab %}
{% tab title="Unreal" %}
A tick method is a method marked `SIMULATE()`, or `SIMULATE(WithOwner)` for one that reads the input of the player who
owns the Actor. In a Blueprint, it's a graph that begins at **Simulated Tick** or **Simulated Tick (With Owner)**.
{% endtab %}
{% endtabs %}

Within a class, tick methods run in the order they're written. Where the order matters, say so: after another method
of the class, after another class's methods, before or after every other tick method, or after the physics step.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Wolf : SimulatedIdentity
{
    public float hunger;

    [Simulate] void Move() => hunger += Match.deltaTime;
    [Simulate, After(nameof(Move))] void Bite() { }      // after another method of this class
    [Simulate, After<Enemy>] void Chase() { }            // after Enemy's methods
    [Simulate, Before(Stages.Tick)] void Prep() { }      // before every other tick method
    [Simulate, After(Stages.Tick)] void Clamp() { }      // after every other tick method
    [Simulate, After(Stages.Physics)] void Land() { }    // after the physics step
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="wolf.gd" %}
```gdscript
class_name Wolf
extends SimulatedIdentity

var hunger := 0.0


func _ready() -> void:
	Simulated.on(tick, _move)
	Simulated.on(tick, _bite).after(_move)               # after another function of this script
	Simulated.on(tick, _chase).after(Enemy)              # after Enemy's
	Simulated.on(tick, _prep).before(Stages.TICK)        # before every other tick function
	Simulated.on(tick, _clamp).after(Stages.TICK)        # after every other tick function
	Simulated.on(tick, _land).after(Stages.PHYSICS)      # after the physics step


func _move(delta: float) -> void:
	hunger += delta


func _bite(_delta: float) -> void:
	pass


func _chase(_delta: float) -> void:
	pass


func _prep(_delta: float) -> void:
	pass


func _clamp(_delta: float) -> void:
	pass


func _land(_delta: float) -> void:
	pass
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Wolf.cs" %}
```csharp
public partial class Wolf : SimulatedIdentity
{
    public float Hunger;

    [Simulate] void Move() => Hunger += Match.DeltaTime;
    [Simulate, After(nameof(Move))] void Bite() { }      // after another method of this class
    [Simulate, After<Enemy>] void Chase() { }            // after Enemy's methods
    [Simulate, Before(Stages.Tick)] void Prep() { }      // before every other tick method
    [Simulate, After(Stages.Tick)] void Clamp() { }      // after every other tick method
    [Simulate, After(Stages.Physics)] void Land() { }    // after the physics step
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="wolf.ts" %}
```ts
import { after, before, Match, simulate, Simulated, Stages } from "@purrnet/cheetah";
import { Enemy } from "./enemy.js";

export class Wolf extends Simulated {
    hunger = 0;

    @simulate static plan() { }                             // once per tick, even with no wolves
    @simulate @after(() => Wolf.plan) move() { this.hunger += Match.deltaTime; }
    @simulate @after(() => Wolf.prototype.move) bite() { }   // after another method of this class
    @simulate @after(Enemy) chase() { }                      // after Enemy's methods
    @simulate @before(Stages.Tick) prep() { }                // before every other tick method
    @simulate @after(Stages.Tick) clamp() { }                // after every other tick method
    @simulate @after(Stages.Physics) land() { }              // after the physics step
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Wolf.h" %}
```cpp
UCLASS()
class AWolf : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() float Hunger = 0;

	SIMULATE() void Move();
	SIMULATE(After = Move) void Bite();                   // after another method of this class
	SIMULATE(After = AEnemy::Chase) void Chase();         // after every class's AEnemy::Chase
	SIMULATE(Before = Stages::Tick) void Prep();          // before every other tick method
	SIMULATE(After = Stages::Tick) void Clamp();          // after every other tick method
	SIMULATE(After = Stages::Physics) void Land();        // after the physics step
};
```
{% endcode %}

An `After` or `Before` names a method, not a class: `After = AEnemy::Chase` runs after that method, in every class
that has it.
{% endtab %}
{% endtabs %}

### Ticks and the physics and animator steps

You rarely need to place a tick against a step yourself, because Cheetah picks a sensible default:

- A tick that changes a body or queries physics runs before the physics step.
- A tick that sets its animator runs before the animator step.
- A tick that only reads its animator runs after it.

Ordering ticks against each other keeps those defaults, unless the order puts a tick on the other side of a step.

{% tabs %}
{% tab title="Unity" %}
`After(Stages.Tick)` runs after every ordinary tick, including `Land`. If the method needs to run before a step, it
skips ticks that run after that step.
{% endtab %}
{% tab title="Godot" %}
`.after(Stages.TICK)` runs after every ordinary tick, including `_land`. If the function needs to run before a step,
it skips ticks that run after that step.
{% endtab %}
{% tab title="Godot C#" %}
`After(Stages.Tick)` runs after every ordinary tick, including `Land`. If the method needs to run before a step, it
skips ticks that run after that step.
{% endtab %}
{% tab title="Three.js" %}
`@after(Stages.Tick)` runs after every ordinary tick, including `land`. If the method needs to run before a step, it
skips ticks that run after that step.
{% endtab %}
{% tab title="Unreal" %}
`SIMULATE(After = Stages::Tick)` runs after every ordinary tick, including `Land`. If the method needs to run before a
step, it skips ticks that run after that step. `Stages::Physics` is nothing in a match with no physics. A stage on an
`ON` method is refused.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
### Writing another object's fields

A simulated method can write another live simulated object's match fields through a reference. For example, a crane
can set `tool.Holder = this` and increment `tool.Grabs`. The compiler accounts for those writes when it schedules work,
so changing the worker count gives the same result.

If two cranes can reach one tool, check that it is still free before claiming it. If a particular crane should win,
encode that rule in the game: `After<Crane>` orders methods across classes, without choosing which instance of a class
goes first.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Three.js" %}
### Once per tick for the whole match

A parameterless `@simulate static` method runs once per tick even if you never spawn its class. Give it component
parameters to run once for each entity with those components. A static field can hold simulated values such as a
`Vec3`, a player ID, a counter or a list.

{% code title="weather.ts" %}
```ts
import { Match, simulate, Simulated, Vec3 } from "@purrnet/cheetah";

export class Weather extends Simulated {
    static wind = Vec3.zero;
    static phase = 0;

    @simulate static updateWind() {
        const tau = Math.PI * 2;
        Weather.phase += tau * Match.deltaTime / 30;
        if (Weather.phase >= tau) Weather.phase -= tau;
        Weather.wind = Vec3.right.scale(Math.sin(Weather.phase));
    }
}
```
{% endcode %}

Use `Math.PI` directly in simulated methods. To share a module-level constant with the page, write a literal such as
`const TAU = 6.2831853;`. A module-level `const TAU = Math.PI * 2;` is computed on the page, and reading it from the
match gives `PTS0003`.

Instance and static helpers called from simulated code can loop over `Enemy.findAll()`. Count in the loop if you need
the total, and keep `await` outside the loop.

A match-wide event can also have a static handler on this machine, such as `@on(Gust) @local static hear(e: Gust)`.
Add `@verified` to wait for confirmation. See [Events](events.md).
{% endtab %}
{% endtabs %}

The match's clock (its current tick, the tick's length, pausing) is on `Match`: see
[The match clock, pausing and slow motion](time-scale.md).

## When it is made, and destroyed

Two events start an object:

1. The first comes as the object is made. Use it to set up the object's own fields.
2. The second comes once everything made with it (the scene's objects, a prefab's parts) has had its first event, so
   another object it names is ready to read.

Then the object ticks until it is destroyed, and a third event says it is gone.

{% tabs %}
{% tab title="Unity" %}
| Moment | Mark |
|---|---|
| As it is made | `[On<Events.EarlySpawned>]` |
| Everything made with it is ready | `[On<Events.Spawned>]` |
| Destroyed | `[On<Events.Destroyed>]` |

Unity's `Awake`, `Start`, `OnEnable`, `Update`, `OnDisable` and `OnDestroy` stay Unity's. Unmarked, they are plain C#
on this machine: they read the match and change nothing of it. Marking one of them for the match is refused
(PCS0584), with the name to write instead, and your IDE's fix writes it for you:

```csharp
[Simulate] void Update() { }                    // error: write [Simulate] void OnTick()
[On<Events.EarlySpawned>] void Awake() { }      // error: write [On<Events.EarlySpawned>] void OnEarlySpawned()
[On<Events.Spawned>] void Start() { }           // error: write [On<Events.Spawned>] void OnSpawned()
```

A simulated script has no constructor (PCS0503): set starting values on the fields, or in an
`[On<Events.EarlySpawned>]` method.

Objects turned off and on also get `Events.Enabled` and `Events.Disabled` (see
[Turning objects off](../unity/turning-objects-off.md)).
{% endtab %}
{% tab title="Godot" %}
| Moment | Connect |
|---|---|
| As it is made | `Simulated.on(early_spawned, fn)` |
| Everything made with it is ready | `Simulated.on(spawned, fn)` |
| Destroyed | `Simulated.on(destroyed, fn)` |

Use `early_spawned` to initialize the node's own fields. Read exported links to other scene nodes in `spawned`, after
the scene has wired them. For example, a puzzle can compute its grid position in `early_spawned` and count the mirrors
in an exported array in `spawned`.

`_ready()` connects, and `_process` is this machine's code. Simulated functions run only once connected: an
unconnected `_tick` or `_on_<signal>` is refused (PGD0097).
{% endtab %}
{% tab title="Godot C#" %}
| Moment | Mark |
|---|---|
| As it is made | `[On<Events.EarlySpawned>]` |
| Everything made with it is ready | `[On<Events.Spawned>]` |
| Destroyed | `[On<Events.Destroyed>]` |

Godot's `_Ready`, `_Process` and `_PhysicsProcess` stay Godot's: this machine's code, which reads the match and
changes nothing of it. Marking one of them `[Simulate]` or `[On<T>]` is refused (PGC0001): give the method a name of
its own.
{% endtab %}
{% tab title="Three.js" %}
| Moment | Mark |
|---|---|
| As it is made | `@on(Events.EarlySpawned)` |
| Everything made with it is ready | `@on(Events.Spawned)` |
| Destroyed | `@on(Events.Destroyed)` |

The match itself starting, before any player joins, is `@on(Events.Started)` on a static method:
`@on(Events.Started) static start() { ... }`.
{% endtab %}
{% tab title="Unreal" %}
| Moment | Mark |
|---|---|
| As it is made | `ON(EarlySpawned)` |
| Everything made with it is ready | `ON(Spawned)` |
| Destroyed | `ON(Destroyed)` |

In a Blueprint, the events are **On Spawned (Simulated)** and **On Destroyed (Simulated)**.

Unreal's `BeginPlay`, `Tick` and `EndPlay` stay Unreal's: this machine's code, which reads the match and changes nothing
of it. `BeginPlay` runs once the Actor has the match's fields, and `EndPlay` as it goes. A local handler of `Spawned`,
`EarlySpawned` or `Destroyed` is refused: on this machine, override `BeginPlay` or `EndPlay`. A method the match calls
can't be `static`.

The constructor is Unreal's as always: what it sets (a component, a starting value) is what the Actor starts with in the
match.
{% endtab %}
{% endtabs %}

## Methods with no mark

A method with no mark is a helper. The match's code calls it, and it runs in the match wherever it is called from. It
can call another object's methods through a reference (see [Spawning](spawning.md)).

{% tabs %}
{% tab title="Unity" %}
A method nothing in the match calls is plain C#, this machine's.
{% endtab %}
{% tab title="Godot" %}
`Simulated.on(tick, _move)` registers a callback, so `_move` can run in the match. Inside it, call
`advance(direction, delta)` as in [Your first game](../getting-started/your-first-game.md). An unregistered `_advance`
is local. For PGD0021, rename both the helper and its calls if it does simulation work, and keep display work in a
view.

### Constants and grid cells

A simulation `const` holds one `int`, `float`, `bool`, `String`, `Vector2`, `Vector3`, `Vector4`, `Vector2i`,
`Vector3i`, `Quaternion` or `Color`. A constant array gives PGD0031, even with an element type. For a grid, keep the
cell size constant and fill a typed field when the board spawns:

{% code title="board.gd" %}
```gdscript
class_name Board
extends SimulatedIdentity2D

const CELL_SIZE := 32
var cells: Array[Vector2i] = []

func _ready() -> void:
	Simulated.on(spawned, _fill)

func _fill() -> void:
	cells.append(Vector2i(0, 0))
	cells.append(Vector2i(1, 0))
```
{% endcode %}

The field is mutable match state. A palette used only for drawing can stay a constant array in a plain script.
{% endtab %}
{% tab title="Godot C#" %}
A method nothing in the match calls is plain C#, this machine's.
{% endtab %}
{% tab title="Unreal" %}
A method nothing in the match calls is plain C++, this machine's. One the match calls may be `const`, take values and
return one, as in `bool IsOld() const { return Life < 10; }`.
{% endtab %}
{% endtabs %}

## The types a field may have

A match field has to be something every machine can hold, send and compare exactly. These are the types the
simulation can use:

{% tabs %}
{% tab title="Unity" %}
- Numbers (`int`, `float`, ...), `bool`, `string` (see [Text and numbers](text.md)) and enums, `[Flags]` ones too.
- `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Color` and Unity's other values, with their usual methods, and
  `Mathf`'s functions.
- `PlayerID`, a player of the match (see [Spawning](spawning.md#owners)). Add `using PurrNet;`, even in a standalone
  Unity project.
- Another simulated object: a field of a simulated script's type, a `GameObject` or a `Transform`; a prefab (see
  [Spawning](spawning.md)); a `ScriptableObject` asset (see [ScriptableObjects](../unity/scriptable-objects.md)).
- `List<T>`, arrays, `Dictionary<K, V>`, `HashSet<T>`, `Queue<T>` and `Stack<T>` of those (see
  [Lists, maps and sets](collections.md)), and LINQ over them ([LINQ](../unity/linq.md)).
- Your own structs and plain classes, kept as values.
- `Action` and `Func` (see [C# events, UnityEvents and delegates](events/csharp-events.md)).

Plain C# sees only an array field's starting value. For a HUD that needs live elements, see
[Reading collections from a HUD or a view](collections.md#reading-collections-from-a-hud-or-a-view).
{% endtab %}
{% tab title="Godot" %}
- `int`, `float`, `bool`, `String`, vectors (`Vector2`, `Vector3`, `Vector2i`, `Vector3i`), `Quaternion`, `Color`, and
  their usual methods.
- Enums: `enum ZoneKind { SAFE, REPAIR = 2, HAZARD }`, as field types, dictionary keys and `match` arms. Use `ZoneKind`
  for a helper that takes or returns a zone. Where the signature says `int`, pass or return `int(ZoneKind.REPAIR)` to
  use its number.
- Other simulated nodes.
- Typed arrays (`Array[Player]`), `Packed*Array`s and typed dictionaries (`Dictionary[String, int]`) of those (see
  [Lists, maps and sets](collections.md)). An untyped `Array` or `Dictionary` is refused (PGD0005, PGD0008).
{% endtab %}
{% tab title="Godot C#" %}
- Numbers (`int`, `float`, ...), `bool`, `string` and enums.
- Godot's `Vector2`, `Vector3`, `Vector4`, `Vector2I`, `Vector3I`, `Quaternion`, `Basis`, `Color` and `Rect2`, with
  their usual methods, and `Mathf`'s functions.
- `PlayerID` (see [Spawning](spawning.md#owners)), and another simulated node.
- `List<T>`, arrays, `Dictionary<K, V>` and `HashSet<T>` of those (see [Lists, maps and sets](collections.md)), and
  LINQ over them ([LINQ](../godot-csharp/linq.md)).

In a simulated method you can read an axis such as `Basis.Z`. To rotate a local offset on a 3D body, use
`Quaternion * new Vector3(0f, -0.45f, 0f)`. The quaternion applies rotation only. Multiplying the node's whole `Basis`
by that vector gives PCS0510.
{% endtab %}
{% tab title="Three.js" %}
- `number` (a 32-bit float), `i32` for whole numbers, `boolean`, `string` (see [Text and numbers](text.md)) and
  `const enum`s.
- `Vec2`, `Vec3` and `Quat`, which never change in place: each method gives a new one.
- `PlayerID`, and another simulated object (`Enemy | null`).
- `T[]`, `Map<K, V>` and `Set<T>` of those (see [Lists, maps and sets](collections.md)).

A literal whole number beside an `i32` is an `i32`. `/` of two `i32`s gives a float, and a float goes into an `i32`
through `Math.floor`, `Math.ceil`, `Math.round` or `Math.trunc`. For a remainder, give the local an integer type: for
example, `const gate: i32 = Math.floor(this.age / 120)` lets you use `gate % 2`.
{% endtab %}
{% tab title="Unreal" %}
- Numbers (`int32`, `int64`, `uint8`, `float`, `double`), `bool`, `FString` (see [Text and numbers](text.md)) and
  `UENUM`s.
- `FVector`, `FVector2D`, `FRotator` and `FQuat`, with their usual methods, and `FMath`'s functions. The match holds a
  vector's parts as `float`: a 64-bit `FVector` rounds to 32 bits as it enters.
- `FPlayerID`, a player of the match (see [Spawning](spawning.md#owners)).
- A pointer to another simulated Actor (`TObjectPtr<AHero>` or `AHero*`), and a `TSubclassOf` of a simulated class,
  which says what to spawn (see [Spawning](spawning.md)).
- `TArray`, `TMap` and `TSet` of those (see [Lists, maps and sets](collections.md)).
- Your own `USTRUCT`s of those, kept as values.

These come from the hero of Cheetah's own tests:

```cpp
UPROPERTY() int32 Hp = FullHealth;
UPROPERTY() double Walked = 0.0;
UPROPERTY() EStance Stance = EStance::Standing;
UPROPERTY() FPouch Pouch;
UPROPERTY() TArray<int32> Hits;
UPROPERTY() TArray<FVector> Trail;
UPROPERTY() FString Title = TEXT("Hero");
UPROPERTY() AHero* Rival = nullptr;
UPROPERTY() FQuat Aim;
UPROPERTY(VisibleAnywhere) TObjectPtr<class UStaticMeshComponent> Mesh; // This machine's: Unreal keeps it
```

Numbers behave as C++'s: an `int32` set from a `float` drops the fraction, and a `uint8` wraps. A C array is refused:
write `TArray`.
{% endtab %}
{% endtabs %}

Math is the match's own, bit for bit the same on every machine. Random numbers are the match's too: see
[Random numbers](random.md).

A simulated class can extend another (see [Simulated classes under other classes](inheritance.md)), and the match's
code can wait in the match's time, which stops while the match is paused (see
[Waiting in the match's time](waiting-and-timers.md)).

{% tabs %}
{% tab title="Godot" %}
- **Moving and turning**: `translate`, `rotate_y`, `look_at` and the others work as in Godot, with `Quaternion` math.
- **Waiting**: `await get_tree().create_timer(0.4).timeout`, `await get_tree().physics_frame`, or a function of yours
  that waits.
{% endtab %}
{% tab title="Three.js" %}
### Steering in Three.js

`Vec3.forward` points along +Z, `Vec3.up` along +Y and `Vec3.right` along +X. The Three.js adapter copies the position
and quaternion directly. `Quat.euler(x, y, z)` takes radians and rotates around Z, then X, then Y. A positive quarter
turn around Y, `Quat.euler(0, Math.PI / 2, 0)`, turns forward toward +X.

`Quat.lookRotation(direction)` points local +Z along a nonzero direction. If a glider mesh has its nose along -Z, turn
that mesh half a turn around Y inside the model, and leave the root's rotation to the adapter. To check the heading,
compare `this.rotation.rotate(Vec3.forward)` with the normalized flight direction before adding wind.

With +Y up, a camera looking along -Z shows +X on the right. A chase camera looking along +Z shows +X on the left, so
for that chase view, subtract from the Y angle to steer right.
{% endtab %}
{% endtabs %}

## Code over many objects

Sometimes one piece of logic needs two scripts of the same object, such as a guard and the part that makes it
stunnable. A static tick method that takes several simulated classes runs once for each object that has them all. Use
it in place of looking up another script of the same object.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Guard : SimulatedIdentity
{
    public float speed = 3;

    [Simulate, Before(Stages.Physics)]
    static void Recover(Guard guard, Stunnable stunnable)   // each object with both
    {
        stunnable.secondsLeft = Mathf.Max(0, stunnable.secondsLeft - Match.deltaTime);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
Here a `SimulatedComponent` child (`Stunnable`) adds data to the node above it, and a `SimulatedSystem`, which holds no
state of its own, runs over every node that has the parts its function asks for. Save it as `stun_system.gd`:

```gdscript
class_name StunSystem
extends SimulatedSystem


static func _ready() -> void:
	Simulated.on(Simulated.tick, recover).before(Stages.PHYSICS)


static func recover(guard: Guard, stunnable: Stunnable, delta: float) -> void:   # each node with both
	stunnable.seconds_left = maxf(0.0, stunnable.seconds_left - delta)
```
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Guard.cs" %}
```csharp
public partial class Guard : SimulatedIdentity
{
    public float Speed = 3f;

    [Simulate, Before(Stages.Physics)]
    static void Recover(Guard guard, Stunnable stunnable)   // each node with both
    {
        stunnable.SecondsLeft = Mathf.Max(stunnable.SecondsLeft - Match.DeltaTime, 0f);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="guard.ts" %}
```ts
import { before, defineEntity, Match, simulate, Simulated, Stages } from "@purrnet/cheetah";

export class Stunnable extends Simulated {
    secondsLeft = 0;
}

export class Guard extends Simulated {
    speed = 3;

    @simulate @before(Stages.Physics)
    static recover(guard: Guard, stunnable: Stunnable) {     // each entity with both
        stunnable.secondsLeft = Math.max(0, stunnable.secondsLeft - Match.deltaTime);
    }
}

export const StunnedGuard = defineEntity({ guard: Guard, stunnable: Stunnable });
```
{% endcode %}

`defineEntity` makes an entity of several classes: `StunnedGuard.spawn()` makes one with a `Guard` and a `Stunnable`.
{% endtab %}
{% tab title="Unreal" %}
In Unreal, the parts of one Actor are its simulated components. A component that derives from `USimulatedComponent` is
on the Actor's own entity: a member that holds one is always this Actor's, and reading it costs what the Actor's own
fields do. These come from Cheetah's own tests:

{% code title="Parts.h" %}
```cpp
// What any Actor may have, with its own code
UCLASS(meta = (BlueprintSpawnableComponent))
class UHealth : public USimulatedComponent
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Health") int32 Hp = 10;
	UPROPERTY() int32 Healed = 0;
	UPROPERTY() int32 Woken = 0;

	SIMULATE(Before = AKnight::March) void Regenerate();
	ON(EarlySpawned) void Wake();
	ON(Harm) void Hurt(const FHarm& Harm);
	ON(Harm, Local) UFUNCTION() void Flash(const FHarm& Harm);
	COMMAND(WithSender) void Cheat(FPlayerID Sender, int32 By);

	void Heal(int32 By);
	bool IsFull() const { return Hp >= 10; }
	virtual void BeginPlay() override { Super::BeginPlay(); Began = Woken; }
	int32 Flashes = 0, Began = 0; // This machine's
};

UCLASS()
class AKnight : public ASimulatedActor
{
	GENERATED_BODY()
public:
	AKnight();
	UPROPERTY(VisibleAnywhere) TObjectPtr<UArmor> Armor;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPack> Pack;
	UPROPERTY() TObjectPtr<AKnight> Foe;
	UPROPERTY() int32 Ticks = 0;

	SIMULATE() void March();
};
```
{% endcode %}

The Actor makes them in its constructor, `Armor = CreateDefaultSubobject<UArmor>(TEXT("Armor"));`, and reaches them
through the member: `Armor->Heal(3)`, `Foe->Armor->Hp = 6`. A component reaches its Actor with `GetOwner()` (or
`GetOwner<AKnight>()`, nullptr for another class), and another component of it with
`GetOwner()->FindComponentByClass<UPack>()`. `Match::FindAll<UHealth>()` finds every one in the match.

- An Actor has one component of a class, and of what it derives from: a second is refused.
- The member can't be assigned, and a component isn't spawned alone.
- A Blueprint whose parent is **Simulated Component** works the same way, added to an Actor with **Add**.
- Adding or removing a component while the match runs isn't available yet.
{% endtab %}
{% endtabs %}

## Data with no object

Some things exist in large numbers and need no object of their own in the scene, such as thousands of bullets. The
match can hold them as plain data, and a view draws them all at once.

{% tabs %}
{% tab title="Unity" %}
An entity needs no object. A struct of fields, a component, made with `Match.Spawn` has no GameObject, so a game of
thousands of bullets pays for none. Static tick methods run over the entities that have the components they take, and
plain code reads them each frame to draw them its own way.

```csharp
public struct Bullet : IComponent
{
    public Vector3 position;
    public Vector3 velocity;
}

public class Gun : SimulatedIdentity
{
    [Command, WithOwnership]
    public void Fire() => Match.Spawn(new Bullet { position = transform.localPosition, velocity = transform.forward * 20 });

    [Simulate]
    static void Fly(ref Bullet bullet) => bullet.position += bullet.velocity * Match.deltaTime;   // each bullet
}
```
{% endtab %}
{% tab title="Godot C#" %}
An entity needs no object. A struct of fields, a component, made with `Match.Spawn` has no node, so a game of thousands
of bullets pays for none. Static tick methods run over the entities that have the components they take, and plain code
reads them each frame to draw them its own way.

```csharp
public struct Bullet : IComponent
{
    public Vector3 Position;
    public Vector3 Velocity;
}

public partial class Gun : SimulatedIdentity
{
    [Command, WithOwnership]
    public void Fire() => Match.Spawn(new Bullet { Position = Position, Velocity = -Basis.Z * 20f });

    [Simulate]
    static void Fly(ref Bullet bullet) => bullet.Position += bullet.Velocity * Match.DeltaTime;   // each bullet
}
```
{% endtab %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: an entity with no Actor. Each simulated object in Unreal is an Actor. Plain C++ can read
one field across every entity of a class at once through the game instance's `UPurrMatch` (`CopyTo` and `Read`); these
have no Blueprint nodes.
{% endhint %}
{% endtab %}
{% endtabs %}

### Reading a batch in a view

One view can draw every bullet. Ask for the component each frame to get the same blended values a view would see.
Copy a field into your own buffer for an instanced mesh, or read the batch once to build your own instance data. Rows
can move when entities spawn or disappear, so use the returned count for this frame.

{% tabs %}
{% tab title="Unity" %}
For a position buffer, use `bullets.CopyTo(positions, b => b.position)`. For whole components, use
`bullets.CopyTo(buffer)`. Both accept arrays and spans, including `nativeArray.AsSpan()`. Give the destination room
for `bullets.Count` elements.

The following view converts each row directly into a matrix, then draws in groups small enough for Unity's default
instancing settings:

```csharp
public class BulletDrawer : MonoBehaviour
{
    public Mesh mesh;
    public Material material;
    Matrix4x4[] at = new Matrix4x4[512];

    void LateUpdate()
    {
        var bullets = Match.FindAll<Bullet>();
        if (at.Length < bullets.Count) System.Array.Resize(ref at, bullets.Count * 2);
        int count = bullets.CopyTo(at, b => Matrix4x4.Translate(b.position));
        for (int start = 0; start < count; start += 511)
            Graphics.RenderMeshInstanced(new RenderParams(material), mesh, 0, at, Mathf.Min(511, count - start), start);
    }
}
```

For several fields or a custom layout, read the rows inside one callback. A matching unmanaged struct reads directly
from the frame. Finish before returning, and request any other component batches before entering the callback.

```csharp
bullets.Read(rows =>
{
    int i = 0;
    foreach (ref readonly var b in rows)
        at[i++] = Matrix4x4.Translate(b.position);
});
```
{% endtab %}
{% tab title="Godot" %}
Use the component and field names from the game. The extension packs the field in native code and replaces the
contents of your packed array. For custom packing, `read` hands the callback a packed byte copy of the rows and the
distance in bytes between them. `Simulated.find_all(Enemy)` still finds nodes.

```gdscript
var positions := PackedVector3Array()

func _process(_delta: float) -> void:
    var bullets := Purr.find_all("Bullet")
    var count := bullets.copy_to(positions, "position")
    # Upload positions for count instances.
    bullets.read(func(bytes: PackedByteArray, stride: int) -> void:
        # A Vector3 at offset 0, for a Bullet whose first field is position.
        for i in count:
            var x := bytes.decode_float(i * stride)
            # Use x in your own layout.
    )
```
{% endtab %}
{% tab title="Godot C#" %}
For a sequential component with numeric or vector fields, `Match.FindAll<Bullet>()` copies just its rows across the
Godot boundary. Reuse that result within the frame. `Read` sees the same snapshot as `CopyTo`. Keep enough space for
`Count` elements in your destination.

```csharp
public partial class BulletView : Node
{
    Vector3[] positions = new Vector3[512];

    public int Fill()
    {
        var bullets = Match.FindAll<Bullet>();
        if (positions.Length < bullets.Count) System.Array.Resize(ref positions, bullets.Count * 2);
        return bullets.CopyTo(positions, b => b.Position);
    }
}
```
{% endtab %}
{% tab title="Three.js" %}
Use the component exported by your game. A three-component position needs three consecutive numbers per bullet.
`copyTo` returns the number of bullets. For custom packing, resolve fields once inside `read` and use them before the
callback returns. No model or JavaScript object is created for each bullet.

```ts
import type { Component, Simulation, Vector3 } from "@purrnet/cheetah";

let positions = new Float32Array(0);
export function update(sim: Simulation, Bullet: Component<{ position: Vector3 }>) {
    const bullets = sim.findAll(Bullet);
    if (positions.length < bullets.count * 3) positions = new Float32Array(bullets.count * 6);
    return bullets.copyTo(positions, "position");
}
```

For example, the second axis of each position gives you the heights:

```ts
bullets.read(rows => {
    const position = rows.field("position");
    for (let i = 0; i < rows.count; i++) heights[i] = position(i, 1);
});
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
### A game that is all data

A game can be all data: no simulated node in the main scene, its first scene named in code, and its systems static.
Plain nodes draw it from the frames `/root/Purr` shows:

```csharp
[assembly: Settings(startScene = typeof(MainScene), title = "MyArena", tickRate = 60, maxPlayers = 4)]

public struct MainScene : IScene { }

public struct PlayerState : IComponent
{
    public Vector3 Position;
    public int Health;
}

public struct PlayerRow : IRow
{
    public Entity entity;                               // a row's entity field is named `entity`
    public PlayerState Player;
    public Owner Owner;
}

public static class ArenaSystems
{
    [On<Events.PlayerJoined>]
    public static void OnJoined(Events.PlayerJoined e) =>
        Match.Spawn(new PlayerState { Health = 3 }, new Owner { player = e.Player });

    [On<Events.PlayerLeft>]
    public static void OnLeft(Events.PlayerLeft e, Query<PlayerRow> players)
    {
        foreach (var row in players)
            if (row.Owner.player == e.Player) row.entity.Destroy();
    }

    [Simulate]
    public static void Move(ref PlayerState p, in Owner owner, Devices devices)
    {
        if (devices.keyboard.d.pressed) p.Position += Vector3.Right * 8f * Match.DeltaTime;
        if (devices.keyboard.a.pressed) p.Position += Vector3.Left * 8f * Match.DeltaTime;
    }
}
```

`frame_shown` hands over each frame's entities, their components by name, and its events, whose `flags` say shown
(`& 1`, for effects at once) and verified by the server (`& 2`):

```csharp
public partial class ArenaView : Node3D
{
    public override void _Ready() =>
        GetNode("/root/Purr").Connect("frame_shown", Callable.From<GodotObject>(OnFrameShown));

    void OnFrameShown(GodotObject packet)
    {
        foreach (var item in packet.Get("entities").AsGodotArray())
        {
            var components = item.AsGodotDictionary()["components"].AsGodotDictionary();
            if (!components.ContainsKey("PlayerState")) continue;
            var player = components["PlayerState"].AsGodotDictionary();
            var at = player["Position"].AsVector3();
            // place this player's model at `at`
        }
    }
}
```
{% endtab %}
{% endtabs %}

## Good to know

A line the match can't run is refused before Play, at its line, with what to write instead.

{% tabs %}
{% tab title="Unity" %}
### What a simulated script can't be

Each of these is refused at its line, with what to write instead:

- **A constructor** (PCS0503): set starting values on the fields, or in `[On<Events.EarlySpawned>]`.
- **A generic class** (PCS0500): write a class for each type, and put what they share in a base class (see
  [Simulated classes under other classes](inheritance.md)).
- **Two script classes in one file** (PCS0526): Unity saves one script class per file, so move each to its own file,
  named after it.

### When C# reports an ambiguous name (CS0104)

Cheetah's names (`Match`, `Math`) can clash with .NET's. In a test, editor script or HUD, put aliases above the class
for the names you use. For example, to read a log with `System.IO` and regular expressions while finding players, use
these imports:

```csharp
using PurrNet.Cheetah;
using Directory = System.IO.Directory;
using File = System.IO.File;
using Path = System.IO.Path;
using Math = System.Math;
using Match = PurrNet.Cheetah.Match;
using Regex = System.Text.RegularExpressions.Regex;
```

The `Math` alias selects `System.Math` in this plain script when both `System` and `PurrNet.Cheetah` are imported.
Spell out `PurrNet.Cheetah.Math` if you mean the match's type.

`Match.FindAll<Player>()` finds the match's players. Use `var hit = Regex.Match(line, pattern);` for a regex result,
or spell its type `System.Text.RegularExpressions.Match`. The same approach works for
`using Button = UnityEngine.UI.Button;` and `using Scene = UnityEngine.SceneManagement.Scene;`.
{% endtab %}
{% tab title="Godot" %}
### Wiring a node in a text scene

Dragging a node into an exported node field in the Inspector writes two things to `.tscn`. If you write the scene by
hand, list the field name in the referring node's header as well as setting its path. For example, a bell with a field
named `tower` can refer to its sibling `Tower`:

```
[node name="Bell" type="Node3D" parent="." node_paths=PackedStringArray("tower")]
script = ExtResource("1")
tower = NodePath("../Tower")
```

Use the field's exact spelling in both places. If the exported property is `Tower`, capitalize both occurrences of
`tower`. Without the header entry, Godot can leave the field null even when the target exists. A field that stores a
`NodePath` value itself needs only the path.
{% endtab %}
{% tab title="Godot C#" %}
### Wiring a node in a text scene

Dragging a node into an exported node field in the Inspector writes two things to `.tscn`. If you write the scene by
hand, list the field name in the referring node's header as well as setting its path. For example, a bell with a field
named `tower` can refer to its sibling `Tower`:

```
[node name="Bell" type="Node3D" parent="." node_paths=PackedStringArray("tower")]
script = ExtResource("1")
tower = NodePath("../Tower")
```

Use the field's exact spelling in both places. If the exported property is `Tower`, capitalize both occurrences of
`tower`. Without the header entry, Godot can leave the field null even when the target exists. A field that stores a
`NodePath` value itself needs only the path.

### Reading the owner from GDScript

In a GDScript view or test, `player.get("IsOwner")` reads the C# boolean. `OwnerId` is a C# `PlayerID` struct that
Godot cannot pass as a Variant, so `player.get("OwnerId")` returns `null` even for an owned player. To expose the
number to GDScript, add these members to your C# player, and after the view runs, read `player.get("Seat")`. Godot
integers are signed, so the cast preserves all 64 bits.

```csharp
[Local] public long Seat;

[View]
void ShowSeat() => Seat = unchecked((long)OwnerId.Id);
```

In an `[On<T>, Local]` handler or a `View(() => ...)` lambda, read `OwnerId.Id` directly. An ordinary helper on the
simulated player can be checked as simulated code (PCS0586). In simulation, compare `PlayerID` values directly.

### Moving a simulated node from plain code

Setting a simulated node's `Position` from a plain Godot script changes only the displayed node, and the next view
update can overwrite it. Send a [command](commands.md) for a player's edit and change the position in the handler.

For a turn about the Y axis in a simulated method, use `Rotation += new Vector3(0f, TurnSpeed * Match.DeltaTime, 0f);`
with a speed in radians per second. The simulated method cannot call Godot's `RotateY()`.
{% endtab %}
{% tab title="Unreal" %}
### What simulated C++ can't do

The Output Log says each of these at its line of C++, with what to write instead:

- **`new`, `delete`, `reinterpret_cast` and `const_cast`**: put an Actor in the match with `Match::Spawn`, and take it
  out with `Destroy()`.
- **`GetWorld()` and `SpawnActor`**: spawn with `Match::Spawn<AClass>(Location)`, and read the time from
  `Match::DeltaTime()`, `Match::Time()` and `Match::Tick()`.
- **Timers** (`GetWorldTimerManager`): count ticks in a `UPROPERTY`, compare `Match::Tick()`, or wait with `co_await`
  (see [Waiting in the match's time](waiting-and-timers.md)).
- **Unreal's own random** (`FMath::RandRange`, `FMath::FRand`): write `Match::RandRange`, `Match::FRand` and the
  others, which every machine rolls the same (see [Random numbers](random.md)).
- **A `static`** in simulated code: make it a `UPROPERTY` of the class, or `constexpr` outside it.
- **A lambda**: make it a method.
- **`IsOwner()`** in simulated code: `SIMULATE(WithOwner)` runs a method for Actors a player owns, and `OwnerId` says
  whose it is.
{% endtab %}
{% endtabs %}

## Next

- [Spawning, owners and finding objects](spawning.md): make an object for each player and find the others.
- [Commands and ownership](commands.md): let a button or a menu change the match.
- [Events](events.md): let objects tell each other what happened.
- [What only this machine shows](views.md): animation, sound and UI beside the match.
