---
description: Write a script that is part of the match - its fields, and what runs every tick.
---

# Simulated scripts

A **simulated script** is part of the match. Use one for anything the players must agree on: health, movement, scores, doors. Keep using ordinary scripts for the HUD, the camera and sounds.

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
    void Move()
    {
        var forward = transform.localRotation * Vector3.forward;
        transform.localPosition += forward * speed * Match.deltaTime;
    }

    // Unity's own: every frame, only on this machine
    void Update() => flash = Mathf.Max(0, flash - Time.deltaTime);
}
```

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

Create one with [`Enemy.spawn({ ... })`](spawning.md), not with `new`.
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
Extend `SimulatedIdentity` instead of `MonoBehaviour`.

For physics, add a `PurrRigidbody` beside your script, or a `PurrRigidbody2D` in 2D. Your colliders work as they are. See [Physics](../world/physics/README.md).

Already have `MonoBehaviour` scripts? [Convert them](../unity/making-scripts-simulated.md).
{% endtab %}
{% tab title="Godot" %}
Extend the simulated version of the node you would normally use:

| Extend | Instead of | For |
|---|---|---|
| `SimulatedIdentity` | `Node3D` | Anything in 3D without physics |
| `SimulatedIdentity2D` | `Node2D` | Anything in 2D without physics, and 2D managers |
| `SimulatedRigidBody3D`, `SimulatedRigidBody2D` | `RigidBody3D`, `RigidBody2D` | A body that falls and collides |
| `SimulatedCharacterBody3D`, `SimulatedCharacterBody2D` | `CharacterBody3D`, `CharacterBody2D` | A character that walks and slides along walls (see [Physics](../world/physics/README.md)) |
| `SimulatedVehicleBody3D` | `VehicleBody3D` | A [car](../world/physics/cars.md) |
| `SimulatedAnimatableBody3D`, `SimulatedAnimatableBody2D` | `AnimatableBody3D`, `AnimatableBody2D` | A moving platform or door |
| `SimulatedArea3D`, `SimulatedArea2D` | `Area3D`, `Area2D` | A zone that notices who enters and leaves |
| `SimulatedComponent` | `Node` | A child node that adds data to its simulated parent |

Walls and floors need no script. Plain `StaticBody3D`, `StaticBody2D` and `TileMapLayer` nodes of your main scene are already part of the match.

Already have a game? [Convert its scripts](../godot/making-scripts-simulated.md).

Two more classes have no matching node: `SimulatedSystem` for [code over many nodes](many-objects.md#code-over-many-objects), and `SimulatedEvents` for [signals for the whole match](events.md).
{% endtab %}
{% tab title="Godot C#" %}
Extend the simulated version of the node you would normally use:

| Extend | Instead of | For |
|---|---|---|
| `SimulatedIdentity` | `Node3D` | Anything in 3D without physics |
| `SimulatedIdentity2D` | `Node2D` | Anything in 2D without physics, and 2D managers |
| `SimulatedRigidBody3D`, `SimulatedRigidBody2D` | `RigidBody3D`, `RigidBody2D` | A body that falls and collides |
| `SimulatedCharacterBody3D`, `SimulatedCharacterBody2D` | `CharacterBody3D`, `CharacterBody2D` | A character that walks and slides along walls (see [Physics](../world/physics/README.md)) |
| `SimulatedVehicleBody3D` | `VehicleBody3D` | A [car](../world/physics/cars.md) |
| `SimulatedAnimatableBody3D`, `SimulatedAnimatableBody2D` | `AnimatableBody3D`, `AnimatableBody2D` | A moving platform or door |
| `SimulatedArea3D`, `SimulatedArea2D` | `Area3D`, `Area2D` | A zone that notices who enters and leaves |
| `SimulatedComponent` | `Node` | A child node that adds data to its simulated parent |

Walls and floors need no script. Plain `StaticBody3D`, `StaticBody2D` and `TileMapLayer` nodes of your main scene are already part of the match.

Already have a game? [Convert its scripts](../godot-csharp/making-scripts-simulated.md).
{% endtab %}
{% tab title="Three.js" %}
Extend `Simulated`. To add a body or a collider, see [Physics](../world/physics/README.md).
{% endtab %}
{% tab title="Unreal" %}
| Derive from | For |
|---|---|
| `ASimulatedActor`, instead of `AActor` | An Actor in the match |
| `USimulatedComponent` | A component you can add to different Actors, such as health. An Actor can only have one of each class |

For physics, add a **Purr Body** component instead of using Simulate Physics. See [Physics in Unreal](../unreal/physics.md).
{% endtab %}
{% endtabs %}

## Shared and local fields

* **Shared fields** have the same value on every machine. Only simulated code can change them.
* **Local fields** exist only on this machine. Use them for things only this screen shows, such as a hit flash or a camera shake.

{% tabs %}
{% tab title="Unity" %}
Put `[Local]` on a field to make it local. Fields that hold a Unity object, such as an `Animator`, are always local.
{% endtab %}
{% tab title="Godot" %}
Start a field's name with `_` to make it local. All other fields are shared, and need a type.

Do the same for fields that hold an ordinary node, such as a camera or a label.
{% endtab %}
{% tab title="Godot C#" %}
Put `[Local]` on a field to make it local. Fields that hold an ordinary node, such as a `Label3D`, are always local.
{% endtab %}
{% tab title="Three.js" %}
Put `@local` on a field to make it local.
{% endtab %}
{% tab title="Unreal" %}
Put `UPROPERTY` on a field to share it. Fields that hold an Unreal object, such as a `UStaticMeshComponent`, stay local.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C# / Three.js" %}
`static` fields are shared too: there is one value for the whole match.
{% endtab %}
{% tab title="Godot" %}
`static var` fields are shared too: there is one value for the whole match.
{% endtab %}
{% tab title="Unreal" %}
You can't use `static` fields. To store a value for the whole match, use a `UPROPERTY` on one Actor.
{% endtab %}
{% endtabs %}

Ordinary scripts can read shared fields, but not change them. To change something from a button, send a [command](commands.md).

[What a field can hold](simulated-scripts/field-types.md) lists the types.

## Run code every tick

{% tabs %}
{% tab title="Unity" %}
Add `[Simulate]` to a method. You can name it anything.
{% endtab %}
{% tab title="Godot" %}
Write `#@simulate` on the line above a function. You can name it anything. Its `delta` parameter is the length of a tick.

Lines that start with `#@` are for Cheetah. Godot treats them as comments.
{% endtab %}
{% tab title="Godot C#" %}
Add `[Simulate]` to a method. You can name it anything.
{% endtab %}
{% tab title="Three.js" %}
Add `@simulate` to a method. You can name it anything.
{% endtab %}
{% tab title="Unreal" %}
Add `SIMULATE()` to a method. If it reads the owner's input, use `SIMULATE(WithOwner)`. In a Blueprint, start from **Simulated Tick** or **Simulated Tick (With Owner)**.
{% endtab %}
{% endtabs %}

It runs once per tick for each object. To read input, see [Player input](../world/input/README.md).

## Run code when an object spawns or is destroyed

{% tabs %}
{% tab title="Unity" %}
| Write | When it runs |
|---|---|
| `[On<Events.EarlySpawned>]` | When the object is created. Set up its own fields here |
| `[On<Events.Spawned>]` | When everything spawned with it is ready. You can use other objects here |
| `[On<Events.Destroyed>]` | When the object is destroyed |

`Awake`, `Start`, `Update` and `OnDestroy` still work, but they are local: they can read the match, not change it.
{% endtab %}
{% tab title="Godot" %}
| Write | When it runs |
|---|---|
| `#@on(early_spawned)` | When the object is created. Set up its own fields here |
| `#@on(spawned)` | When everything spawned with it is ready. You can use other nodes here |
| `#@on(destroyed)` | When the object is destroyed |

`_ready` and `_process` still work, but they are local: they can read the match, not change it.
{% endtab %}
{% tab title="Godot C#" %}
| Write | When it runs |
|---|---|
| `[On<Events.EarlySpawned>]` | When the object is created. Set up its own fields here |
| `[On<Events.Spawned>]` | When everything spawned with it is ready. You can use other nodes here |
| `[On<Events.Destroyed>]` | When the object is destroyed |

`_Ready`, `_Process` and `_PhysicsProcess` still work, but they are local: they can read the match, not change it.
{% endtab %}
{% tab title="Three.js" %}
| Write | When it runs |
|---|---|
| `@on(Events.EarlySpawned)` | When the object is created. Set up its own fields here |
| `@on(Events.Spawned)` | When everything spawned with it is ready. You can use other objects here |
| `@on(Events.Destroyed)` | When the object is destroyed |

For the start of the match itself, use a static method: `@on(Events.Started) static start() { ... }`.
{% endtab %}
{% tab title="Unreal" %}
| Write | When it runs |
|---|---|
| `ON(EarlySpawned)` | When the object is created. Set up its own fields here |
| `ON(Spawned)` | When everything spawned with it is ready. You can use other Actors here |
| `ON(Destroyed)` | When the object is destroyed |

In a Blueprint, use **On Spawned (Simulated)** and **On Destroyed (Simulated)**.

`BeginPlay`, `Tick` and `EndPlay` still work, but they are local: they can read the match, not change it. The constructor works as usual.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity / Godot C#" %}
* **Methods without an attribute** are part of the match when simulated code calls them. Otherwise they are ordinary C#.
{% endtab %}
{% tab title="Godot" %}
* **Functions without `#@simulate`** are part of the match when simulated code calls them. Their names can't start with `_`, because that makes a function local.
{% endtab %}
{% tab title="Three.js" %}
* **Methods without `@simulate`** are part of the match when simulated code calls them.
{% endtab %}
{% tab title="Unreal" %}
* **Methods without `SIMULATE()`** are part of the match when simulated code calls them. Otherwise they are ordinary C++.
{% endtab %}
{% endtabs %}

* **If you write something simulated code can't do,** you get an error on that line that tells you what to write instead.
* **A HUD sees smoothed numbers.** Decimal values are blended between two ticks, so movement looks smooth. Whole numbers and bools change instantly, so `grounded` can become true just before the character visibly lands.

## Next

* [What a field can hold](simulated-scripts/field-types.md): numbers, text, lists and other objects.
* [Choose what runs first](simulated-scripts/execution-order.md): set the order of your tick methods.
* [Player input](../world/input/README.md): read keys, buttons and sticks.
* [Spawning objects](spawning.md): create an object for each player.
