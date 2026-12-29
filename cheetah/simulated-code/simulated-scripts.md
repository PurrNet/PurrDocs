---
description: Write a script that is part of the match - its fields, and what runs every tick.
---

# Simulated scripts

A **simulated script** is part of the match: every machine runs it the same way and gets the same values. Use one for anything the players must agree on, such as health, movement, scores and doors.

For the HUD, the camera and sounds, keep writing ordinary scripts.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/RF0q_7ZyyyI" when="available" %}
{% endtab %}
{% endtabs %}

## An example

This enemy walks forward every *tick*, a fixed step of the match's time:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Enemy : SimulatedIdentity
{
    // The match's: the same on every machine
    public int hp = 3;
    public float speed = 2;

    // Only on this machine
    [Local] public float flash;

    // Every tick, on every machine
    [Simulate]
    void Move() => transform.localPosition += transform.localRotation * Vector3.forward * speed * Match.deltaTime;

    // Unity's own: every frame, only on this machine
    void Update() => flash = Mathf.Max(0, flash - Time.deltaTime);
}
```

Put it on a prefab or a scene object, as any script.
{% endtab %}
{% tab title="Godot" %}
{% code title="enemy.gd" %}
```gdscript
class_name Enemy
extends SimulatedIdentity

# The match's: the same on every machine
var hp := 3
@export var speed := 2.0

# Only on this machine, because its name starts with _
var _flash := 0.0


# Every tick, on every machine
#@simulate
func _move(delta: float) -> void:
	position += -basis.z * speed * delta


# Godot's own: every frame, only on this machine
func _process(delta: float) -> void:
	_flash = maxf(0.0, _flash - delta)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Enemy.cs" %}
```csharp
public partial class Enemy : SimulatedIdentity
{
    // The match's: the same on every machine
    public int Hp = 3;
    [Export] public float Speed = 2f;

    // Only on this machine
    [Local] public float Flash;

    // Every tick, on every machine
    [Simulate]
    void Move() => Position -= Basis.Z * Speed * Match.DeltaTime;

    // Godot's own: every frame, only on this machine
    public override void _Process(double delta) => Flash = Mathf.Max(Flash - (float)delta, 0f);
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="enemy.ts" %}
```ts
import { local, Match, simulate, Simulated, Vec3, view, type i32 } from "@purrnet/cheetah";

export class Enemy extends Simulated {
    // The match's: the same on every machine
    hp: i32 = 3;
    speed = 2;

    // Only on this machine
    @local flash = 0;

    // Every tick, on every machine
    @simulate move() {
        const step = this.speed * Match.deltaTime;
        this.position = this.position.add(this.rotation.rotate(Vec3.forward).scale(step));
    }

    // Every frame, only on this machine
    @view fade() {
        this.flash = Math.max(0, this.flash - 0.016);
    }
}
```
{% endcode %}

You make one with [`Enemy.spawn({ ... })`](spawning.md), not with `new`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Enemy.h" %}
```cpp
UCLASS()
class AEnemy : public ASimulatedActor
{
	GENERATED_BODY()

public:
	// The match's: the same on every machine
	UPROPERTY() int32 Hp = 3;
	UPROPERTY(EditAnywhere) float Speed = 200;

	// Only on this machine, because it has no UPROPERTY
	float Flash = 0;

	// Every tick, on every machine
	SIMULATE() void Move();

	// Unreal's own: every frame, only on this machine
	virtual void Tick(float DeltaSeconds) override;
};
```
{% endcode %}

{% code title="Enemy.cpp" %}
```cpp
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

Place it in a level, or [spawn it](spawning.md). A [Blueprint](../unreal/blueprints.md) of the class is simulated too.
{% endtab %}
{% endtabs %}

## Pick the class to extend

{% tabs %}
{% tab title="Unity" %}
Extend `SimulatedIdentity` where you would extend `MonoBehaviour`.

For physics, add a `PurrRigidbody` beside your script, or a `PurrRigidbody2D` in 2D. Your colliders work as they are. See [Physics](../world/physics/README.md).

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

Walls and floors need no script. Plain `StaticBody3D`, `StaticBody2D` and `TileMapLayer` nodes of your main scene are already part of the match.

Two more have no node of their own: `SimulatedSystem` for [code over many nodes](many-objects.md#code-over-many-objects), and `SimulatedEvents` for [signals the whole match hears](events.md).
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

Walls and floors need no script. Plain `StaticBody3D`, `StaticBody2D` and `TileMapLayer` nodes of your main scene are already part of the match.
{% endtab %}
{% tab title="Three.js" %}
Extend `Simulated`. A body or a collider is a part you give it. See [Physics](../world/physics/README.md).
{% endtab %}
{% tab title="Unreal" %}
| Derive from | For |
|---|---|
| `ASimulatedActor`, in place of `AActor` | An object of the match |
| `USimulatedComponent` | A part that several Actors have, such as health. An Actor has one of each class |

For physics, add a **Purr Body** component where you would use Simulate Physics. See [Physics in Unreal](../unreal/physics.md).
{% endtab %}
{% endtabs %}

## Shared and local fields

* **Shared fields** are the normal kind. Every machine has the same value, and only simulated code can change it.
* **Local fields** exist only on this machine. Use them for what you show, such as a fade.

{% tabs %}
{% tab title="Unity" %}
Put `[Local]` on a field to make it local. A field that holds one of Unity's own objects, such as an `Animator`, is always local.

A `static` field is shared too: one value for the whole match.
{% endtab %}
{% tab title="Godot" %}
Start a field's name with `_` to make it local. Every other field is shared, and needs a type.

An `@export` field of a simulated node or a physics body is shared. For any other node, such as a camera or a label, start the name with `_`.

A `static var` is shared too: one value for the whole match.
{% endtab %}
{% tab title="Godot C#" %}
Put `[Local]` on a field to make it local. A field that holds a node that isn't simulated, such as a `Label3D`, is always local.

A `static` field is shared too: one value for the whole match.
{% endtab %}
{% tab title="Three.js" %}
Put `@local` on a field to make it local.

A `static` field is shared too: one value for the whole match.
{% endtab %}
{% tab title="Unreal" %}
Put `UPROPERTY` on a field to share it. One that holds an Unreal object, such as a `UStaticMeshComponent`, stays local.

There are no `static` fields. Keep a value for the whole match in a `UPROPERTY` of one Actor.
{% endtab %}
{% endtabs %}

Ordinary scripts can read shared fields, but not change them. To change the match from a button, send a [command](commands.md).

[What a field can hold](simulated-scripts/field-types.md) lists the types.

{% hint style="warning" %}
**Reading a whole number or a bool next to a position.** The number changes at once, while the object is still drawn moving to its new place. On the frame where `grounded` turns true, the character can still be a little above the floor. If the two must agree, compare them in simulated code and keep the answer in a field.
{% endhint %}

## Run code every tick

{% tabs %}
{% tab title="Unity" %}
Mark a method with `[Simulate]`. You choose its name.
{% endtab %}
{% tab title="Godot" %}
Write `#@simulate` on the line above a function. You choose its name. It takes the tick's length, `delta`.

Lines that start with `#@` are Cheetah's marks. To Godot they are comments. They need Cheetah v0.57.0 or newer: an older version ignores them.

Older simulated scripts call `Simulated.on(tick, _move)` in `_ready` instead. That still works, with a warning. To change them all, open **Project > Tools > Cheetah: Update Scripts**. A plain script, such as a HUD, has no marks and [keeps the calls](events.md#from-a-hud-or-other-plain-code).
{% endtab %}
{% tab title="Godot C#" %}
Mark a method with `[Simulate]`. You choose its name.
{% endtab %}
{% tab title="Three.js" %}
Mark a method with `@simulate`. You choose its name.
{% endtab %}
{% tab title="Unreal" %}
Mark a method with `SIMULATE()`. Use `SIMULATE(WithOwner)` for one that reads the owning player's input. In a Blueprint, start at **Simulated Tick** or **Simulated Tick (With Owner)**.
{% endtab %}
{% endtabs %}

It runs once a tick for each object, on every machine.

**Input comes from the object's owner.** A tick method that reads a key reads the keys of the player who [owns](ownership.md) the object. If nobody owns it, it reads the host's. See [Player input](../world/input/README.md).

## Run code when it is made or destroyed

This follower copies its leader's speed once both exist:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Follower : SimulatedIdentity
{
    public Follower leader;
    public float speed = 2;

    [On<Events.Spawned>]
    void Ready()
    {
        if (leader != null) speed = leader.speed;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="follower.gd" %}
```gdscript
class_name Follower
extends SimulatedIdentity

@export var leader: Follower
@export var speed := 2.0


#@on(spawned)
func _on_spawned() -> void:
	if leader != null:
		speed = leader.speed
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Follower.cs" %}
```csharp
public partial class Follower : SimulatedIdentity
{
    [Export] public Follower Leader;
    [Export] public float Speed = 2f;

    [On<Events.Spawned>]
    void Ready()
    {
        if (Leader != null) Speed = Leader.Speed;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="follower.ts" %}
```ts
import { Events, on, Simulated } from "@purrnet/cheetah";

export class Follower extends Simulated {
    leader: Follower | null = null;
    speed = 2;

    @on(Events.Spawned) ready() {
        if (this.leader !== null) this.speed = this.leader.speed;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Follower.h" %}
```cpp
UCLASS()
class AFollower : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<AFollower> Leader;
	UPROPERTY(EditAnywhere) float Speed = 200;

	ON(Spawned) void Ready()
	{
		if (Leader) Speed = Leader->Speed;
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
| Mark | Runs |
|---|---|
| `[On<Events.EarlySpawned>]` | As it is made. Set up its own fields here |
| `[On<Events.Spawned>]` | When everything made with it is ready. Read other objects here |
| `[On<Events.Destroyed>]` | When it is gone |

Unity's own `Awake`, `Start`, `Update` and `OnDestroy` stay local. They can read the match, but not change it.
{% endtab %}
{% tab title="Godot" %}
| Mark | Runs |
|---|---|
| `#@on(early_spawned)` | As it is made. Set up its own fields here |
| `#@on(spawned)` | When everything made with it is ready. Read other nodes here |
| `#@on(destroyed)` | When it is gone |

Godot's own `_ready` and `_process` stay local. They can read the match, but not change it.
{% endtab %}
{% tab title="Godot C#" %}
| Mark | Runs |
|---|---|
| `[On<Events.EarlySpawned>]` | As it is made. Set up its own fields here |
| `[On<Events.Spawned>]` | When everything made with it is ready. Read other nodes here |
| `[On<Events.Destroyed>]` | When it is gone |

Godot's own `_Ready`, `_Process` and `_PhysicsProcess` stay local. They can read the match, but not change it.
{% endtab %}
{% tab title="Three.js" %}
| Mark | Runs |
|---|---|
| `@on(Events.EarlySpawned)` | As it is made. Set up its own fields here |
| `@on(Events.Spawned)` | When everything made with it is ready. Read other objects here |
| `@on(Events.Destroyed)` | When it is gone |

For the start of the match itself, use a static method: `@on(Events.Started) static start() { ... }`.
{% endtab %}
{% tab title="Unreal" %}
| Mark | Runs |
|---|---|
| `ON(EarlySpawned)` | As it is made. Set up its own fields here |
| `ON(Spawned)` | When everything made with it is ready. Read other Actors here |
| `ON(Destroyed)` | When it is gone |

In a Blueprint, use **On Spawned (Simulated)** and **On Destroyed (Simulated)**.

Unreal's own `BeginPlay`, `Tick` and `EndPlay` stay local. They can read the match, but not change it. The constructor works as usual.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **A method with no mark** is part of the match when simulated code calls it. Otherwise it is ordinary C#.
{% endtab %}
{% tab title="Godot" %}
* **A function you didn't connect** is part of the match when simulated code calls it. Its name can't start with `_`: those are local.
{% endtab %}
{% tab title="Godot C#" %}
* **A method with no mark** is part of the match when simulated code calls it. Otherwise it is ordinary C#.
{% endtab %}
{% tab title="Three.js" %}
* **A method with no mark** is part of the match when simulated code calls it.
{% endtab %}
{% tab title="Unreal" %}
* **A method with no mark** is part of the match when simulated code calls it. Otherwise it is ordinary C++. It can't be `static`.
{% endtab %}
{% endtabs %}

* **Math is exact.** It gives the same result on every machine. For random numbers, use [the match's own](random.md).
* **A HUD sees a decimal number blended** between two ticks, so movement looks smooth. A timer that jumps from 0.1 to 60 shows values in between for a frame. To show an exact value, use a whole number.
* **Wrote something the match can't run?** You get an error at that line, with what to write instead. See [Fix common errors](simulated-scripts/errors.md).

## Next

* [What a field can hold](simulated-scripts/field-types.md): numbers, text, lists and other objects.
* [Choose what runs first](simulated-scripts/execution-order.md): order your tick methods.
* [Player input](../world/input/README.md): read keys, buttons and sticks.
* [Spawning objects](spawning.md): make an object for each player.
