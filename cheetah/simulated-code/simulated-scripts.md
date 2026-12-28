---
description: Write a script that is part of the match - its fields, what runs every tick, and the types you can store.
---

# Simulated scripts

A **simulated script** is part of the match. Every machine runs it the same way, so its values are the same for every player. Use one for anything the players must agree on: health, movement, scores, doors.

For everything else (the HUD, the camera, sounds), keep writing ordinary scripts.

{% tabs %}
{% tab title="Unity" %}
A simulated class is a class that derives from `SimulatedIdentity`.

{% embed url="https://youtu.be/RF0q_7ZyyyI" when="available" %}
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

## An example

This enemy walks forward every tick. The comments say what each line is.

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

What to notice:

- `hp`, `speed` and `leader` are **shared**. Every machine has the same values.
- `rage` is static, so there is one value for the whole match.
- `flash` is **local**. It fades a hit flash on this screen, and no other machine needs it.
- The spawned handler runs once, when the enemy and everything made with it exist.
- The tick method moves the enemy, on every machine.
- The last method is your engine's own per-frame code. It runs only on this machine. It can read the match, but not change it.

## Pick the class to extend

{% tabs %}
{% tab title="Unity" %}
Extend `SimulatedIdentity` where you would extend `MonoBehaviour`. Put the script on a prefab or a scene object as usual.

**For physics**, add a `PurrRigidbody` beside your script (in 2D, a `PurrRigidbody2D`) where you would add Unity's `Rigidbody`. Your colliders work as they are. See [Physics](../world/physics/README.md) and [2D physics](../world/physics-2d/README.md).

Already have `MonoBehaviour` scripts? [Convert them](../unity/making-scripts-simulated.md).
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
already part of the match. A game is 3D or 2D, so its simulated bodies are all of one kind.

Two more have no node of their own:

- `SimulatedSystem`, in place of `RefCounted`, holds code that runs over many nodes (see
  [Code over many objects](many-objects.md#code-over-many-objects)).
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
already part of the match. A game is 3D or 2D, so its simulated bodies are all of one kind.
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
[Code over many objects](many-objects.md#code-over-many-objects)).

**For physics**, add a **Purr Body** component where you would use Simulate Physics. The Actor's collision works as it is: a Box, Sphere or Capsule Component, or a Static Mesh's simple collision. See [Physics in Unreal](../unreal/physics.md).
{% endtab %}
{% endtabs %}

## Shared and local fields

- **Shared fields** are the normal kind. They are the same on every machine, and only simulated code can change them.
- **Local fields** exist only on this machine. Use them for things you show, such as a flash or an animation timer.
- **Static fields** are shared too. There is one value for the whole match, and it resets when a new match starts.

Ordinary scripts can read shared fields, but not change them. To change the match from a button or a menu, send a [command](commands.md).

{% tabs %}
{% tab title="Unity" %}
Put `[Local]` on a field to make it local.

- A field that holds one of Unity's own objects (an `Animator`, a `Material`, an `AudioSource`, a `ParticleSystem`) is always local.
- A field that holds a simulated script, a `GameObject` or a `Transform` set in the Inspector is shared. It names that object on every machine.
- A static that only ordinary C# uses stays ordinary C#.
{% endtab %}
{% tab title="Godot" %}
Start a field's name with `_` to make it local: `var _flash`, `static var _cache`, `@onready var _visual`. Every other field is shared, and needs a type.

- A node you drag into a field in the Inspector (`@export var goal: Goal`, `@export var doors: Array[Door]`) is shared. It must be a simulated script's node or a physics body.
- For any other node, such as a camera or a label, start the field's name with `_`.
{% endtab %}
{% tab title="Godot C#" %}
Put `[Local]` on a field to make it local.

- A field that holds a Godot node that isn't simulated (an `AnimationPlayer`, a `Label3D`, a `Control`) is always local.
- A field that holds a simulated script (`[Export] public Door Other;`, `Door[]`) is shared. It names that node on every machine.
{% endtab %}
{% tab title="Three.js" %}
Put `@local` on a field to make it local. The page's own code (the DOM, your Three.js scene) is local too.
{% endtab %}
{% tab title="Unreal" %}
Put `UPROPERTY` on a field to share it. A field without one is local.

- A field that holds an Unreal object the match can't hold (a `UStaticMeshComponent`, a `UTextRenderComponent`) is always local, even with `UPROPERTY`.
- A pointer to a simulated Actor is shared. It names that Actor on every machine.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
**Reading a decimal number from a HUD.** Ordinary scripts see it blended between the last two ticks, so movement looks smooth. A timer that jumps from 0.1 back to 60 shows values in between for one frame. To show an exact value, use a whole number, such as seconds left.
{% endhint %}

{% hint style="warning" %}
**Reading a whole number or a bool next to a position.** The number changes at once, while the object is still drawn moving to its new place. On the frame where `grounded` turns true, the character can still be a little above the floor. If the two must agree, compare them in simulated code and keep the answer in a field.
{% endhint %}

## Run code every tick

{% tabs %}
{% tab title="Unity" %}
Mark a method with `[Simulate]`. You choose its name.
{% endtab %}
{% tab title="Godot" %}
Connect a function with `Simulated.on(tick, fn)` in `_ready`. The function takes the tick's length, `delta`.

Put these lines at the very top of `_ready()`, one after another, before anything else.
{% endtab %}
{% tab title="Godot C#" %}
Mark a method with `[Simulate]`. You choose its name.
{% endtab %}
{% tab title="Three.js" %}
Mark a method with `@simulate`. You choose its name.
{% endtab %}
{% tab title="Unreal" %}
Mark a method with `SIMULATE()`. Use `SIMULATE(WithOwner)` for one that reads the owning player's input.

In a Blueprint, start a graph at **Simulated Tick** or **Simulated Tick (With Owner)**.
{% endtab %}
{% endtabs %}

It runs once a tick for each object of the class, on every machine.

**Input comes from the object's owner.** When a tick method reads a key, it reads the keys of the player who owns that object, on every machine. If nobody owns it, it reads the host's keys. You choose the owner when you [spawn the object](spawning.md). See [Player input](../world/input/README.md).

Tick methods of a class run in the order you wrote them. To change that, see [Choose what runs first](#choose-what-runs-first).

## When an object is made or destroyed

- **Early spawned** runs as the object is made. Set up its own fields here.
- **Spawned** runs when everything made with it is ready too. Read other objects here.
- **Destroyed** runs when it is gone.

{% tabs %}
{% tab title="Unity" %}
| Moment | Mark |
|---|---|
| As it is made | `[On<Events.EarlySpawned>]` |
| Everything made with it is ready | `[On<Events.Spawned>]` |
| Destroyed | `[On<Events.Destroyed>]` |

Don't use Unity's `Awake`, `Start`, `Update` or `OnDestroy` for this. They stay local: they can read the match, but not change it.

A simulated script has no constructor. Set starting values on the fields, or in an `[On<Events.EarlySpawned>]` method.

Objects you turn off and on also get `Events.Enabled` and `Events.Disabled`. See [Turn objects on and off](../unity/turning-objects-off.md).
{% endtab %}
{% tab title="Godot" %}
| Moment | Connect |
|---|---|
| As it is made | `Simulated.on(early_spawned, fn)` |
| Everything made with it is ready | `Simulated.on(spawned, fn)` |
| Destroyed | `Simulated.on(destroyed, fn)` |

For example, a puzzle can work out its grid position in `early_spawned`. It counts the mirrors in an exported array in `spawned`, because the scene has connected them by then.

`_ready()` is only for connecting functions, and `_process` is local.
{% endtab %}
{% tab title="Godot C#" %}
| Moment | Mark |
|---|---|
| As it is made | `[On<Events.EarlySpawned>]` |
| Everything made with it is ready | `[On<Events.Spawned>]` |
| Destroyed | `[On<Events.Destroyed>]` |

Don't use Godot's `_Ready`, `_Process` or `_PhysicsProcess` for this. They stay local: they can read the match, but not change it.
{% endtab %}
{% tab title="Three.js" %}
| Moment | Mark |
|---|---|
| As it is made | `@on(Events.EarlySpawned)` |
| Everything made with it is ready | `@on(Events.Spawned)` |
| Destroyed | `@on(Events.Destroyed)` |

To run something when the match itself starts, before any player joins, use `@on(Events.Started)` on a static method: `@on(Events.Started) static start() { ... }`.
{% endtab %}
{% tab title="Unreal" %}
| Moment | Mark |
|---|---|
| As it is made | `ON(EarlySpawned)` |
| Everything made with it is ready | `ON(Spawned)` |
| Destroyed | `ON(Destroyed)` |

In a Blueprint, use **On Spawned (Simulated)** and **On Destroyed (Simulated)**.

Unreal's `BeginPlay`, `Tick` and `EndPlay` stay local: they can read the match, but not change it. `BeginPlay` runs once the Actor has its shared fields, and `EndPlay` as it goes.

The constructor works as usual. What it sets is what the Actor starts with in the match.
{% endtab %}
{% endtabs %}

## Helper methods

A method with no mark is a helper. When simulated code calls it, it runs as part of the match. It can also call methods of other simulated objects.

{% tabs %}
{% tab title="Unity" %}
A method that no simulated code calls is ordinary C#, and local.
{% endtab %}
{% tab title="Godot" %}
A helper's name doesn't start with `_`. Inside a connected function such as `_move`, you can call `advance(direction, delta)`. A function named `_advance` that you didn't connect is local.
{% endtab %}
{% tab title="Godot C#" %}
A method that no simulated code calls is ordinary C#, and local.
{% endtab %}
{% tab title="Unreal" %}
A method that no simulated code calls is ordinary C++, and local. A helper can be `const`, take values and return one, as in `bool IsOld() const { return Life < 10; }`. It can't be `static`.
{% endtab %}
{% endtabs %}

## The types a field may have

A shared field must be something every machine can store and compare exactly:

{% tabs %}
{% tab title="Unity" %}
- Numbers (`int`, `float`, ...), `bool`, `string` (see [Text and numbers](text.md)) and enums, `[Flags]` ones too.
- `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Color` and Unity's other values, with their usual methods, and
  `Mathf`'s functions.
- `PlayerID`, a player of the match (see [Ownership](ownership.md)). Add `using PurrNet;`, even in a standalone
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
- `PlayerID` (see [Ownership](ownership.md)), and another simulated node.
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
- `FPlayerID`, a player of the match (see [Ownership](ownership.md)).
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

Math gives exactly the same result on every machine. For random numbers, use [the match's own](random.md).

{% tabs %}
{% tab title="Godot" %}
- **Moving and turning**: `translate`, `rotate_y`, `look_at` and the others work as in Godot, with `Quaternion` math.
- **Waiting**: `await get_tree().create_timer(0.4).timeout`, `await get_tree().physics_frame`, or a function of yours
  that waits.
{% endtab %}
{% endtabs %}

## Details

You can skip this part until you need it.

### Choose what runs first

A tick method can run before or after another method, another class, every other tick method, or the physics step:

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

You rarely need to order a tick around physics or animation, because Cheetah already does this:

- A tick that changes a body or queries physics runs before the physics step.
- A tick that sets its animator runs before the animator step.
- A tick that only reads its animator runs after it.

Ordering ticks against each other keeps these defaults, unless your order puts a tick on the other side of a step.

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

A simulated method can change the shared fields of another simulated object it has a reference to. For example, a crane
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

### Members every simulated object has

[Ownership](ownership.md) explains the ones about owners.

{% tabs %}
{% tab title="Unity" %}
`owner`, `isOwner`, `entity`, `GiveOwnership(player)` and `RemoveOwnership()` (see [Ownership](ownership.md)).
{% endtab %}
{% tab title="Godot" %}
Your own fields and functions need other names than these (Godot refuses a second `alive`, say):

| Name | What it is |
|---|---|
| `owner_id` | The player who owns the node, or 0 for nobody ([Ownership](ownership.md)) |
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
| `OwnerId` | The player who owns the node, `default` for nobody ([Ownership](ownership.md)) |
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

### Rules and fixes

If you write something the match can't run, you get an error at that line before the game starts, with what to write instead. These are the common ones.

{% tabs %}
{% tab title="Unity" %}
- **An ordinary script changes a shared field** (PCS0506): make the change in a `[Command]`, or make the field `[Local]`.
- **An ordinary script calls a `[Simulate]`, `[On<T>]` or `[View]` method** (PCS0507): call a `[Command]` instead.
- **Simulated code reads `isOwner`** (PCS0587): it has a different answer on each machine. Compare `owner` with a player there. You can read `isOwner` in a `[View]`, an `[On<T>, Local]` handler or ordinary C#.
- **A constructor** (PCS0503): set starting values on the fields, or in `[On<Events.EarlySpawned>]`.
- **A generic class** (PCS0500): write a class for each type, and put what they share in a [base class](inheritance.md).
- **Two script classes in one file** (PCS0526): Unity saves one script class per file. Move each to its own file, named after it.
- **A mark on one of Unity's own methods** (PCS0584): the error gives you the name to write, and your IDE can fix it for you:

```csharp
[Simulate] void Update() { }                    // error: write [Simulate] void OnTick()
[On<Events.EarlySpawned>] void Awake() { }      // error: write [On<Events.EarlySpawned>] void OnEarlySpawned()
[On<Events.Spawned>] void Start() { }           // error: write [On<Events.Spawned>] void OnSpawned()
```

#### When C# reports an ambiguous name (CS0104)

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
- **Simulated code uses a field that starts with `_`** (PGD0074): that field is local. Rename it to share it.
- **A `_tick` or `_on_<signal>` function that isn't connected** (PGD0097): connect it with `Simulated.on`.
- **A helper whose name starts with `_`** (PGD0021): if it does simulation work, rename it and its calls. If it only shows something, move it to a view.
- **An untyped `Array` or `Dictionary`** (PGD0005, PGD0008): give it an element type.

#### Constants and grid cells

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

#### Wiring a node in a text scene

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
- **Simulated code reads `IsOwner`** (PCS0587): it has a different answer on each machine. Compare `OwnerId` with a player there.
- **`[Simulate]` or `[On<T>]` on one of Godot's own methods** (PGC0001): give the method a name of its own.

#### Wiring a node in a text scene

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

#### Reading the owner from GDScript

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

#### Moving a simulated node from plain code

Setting a simulated node's `Position` from a plain Godot script changes only the displayed node, and the next view
update can overwrite it. Send a [command](commands.md) for a player's edit and change the position in the handler.

For a turn about the Y axis in a simulated method, use `Rotation += new Vector3(0f, TurnSpeed * Match.DeltaTime, 0f);`
with a speed in radians per second. The simulated method cannot call Godot's `RotateY()`.
{% endtab %}
{% tab title="Three.js" %}
- **`new Enemy()`**: write `Enemy.spawn({ ... })`. See [Spawning](spawning.md).

#### Steering in Three.js

`Vec3.forward` points along +Z, `Vec3.up` along +Y and `Vec3.right` along +X. The Three.js adapter copies the position
and quaternion directly. `Quat.euler(x, y, z)` takes radians and rotates around Z, then X, then Y. A positive quarter
turn around Y, `Quat.euler(0, Math.PI / 2, 0)`, turns forward toward +X.

`Quat.lookRotation(direction)` points local +Z along a nonzero direction. If a glider mesh has its nose along -Z, turn
that mesh half a turn around Y inside the model, and leave the root's rotation to the adapter. To check the heading,
compare `this.rotation.rotate(Vec3.forward)` with the normalized flight direction before adding wind.

With +Y up, a camera looking along -Z shows +X on the right. A chase camera looking along +Z shows +X on the left, so
for that chase view, subtract from the Y angle to steer right.
{% endtab %}
{% tab title="Unreal" %}
- **Simulated code reads a field without `UPROPERTY`** (PUE0006): that field is local. Add `UPROPERTY` to share it.
- **`Tick`, `BeginPlay` or a local handler changes the match** (PUE0006): it wrote a shared field, moved the Actor, or called a `SIMULATE`, `ON` or `COMMAND` method. Send a [command](commands.md) instead.
- **A local handler of `Spawned`, `EarlySpawned` or `Destroyed`**: override `BeginPlay` or `EndPlay` instead.
- **Simulated code reads `IsOwner()`**: it has a different answer on each machine. Use `SIMULATE(WithOwner)` to run a method for Actors a player owns, or compare `OwnerId` with a player.

#### What simulated C++ can't do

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

- [Player input](../world/input/README.md): read keys, buttons and sticks.
- [Spawning and finding objects](spawning.md): make an object for each player.
- [Showing the match on screen](views.md): animation, sound and UI.
