---
description: The common errors of simulated scripts, and how to fix them.
---

# Fix common errors

If you write something the match can't run, you get an error at that line before the game starts, with what to write instead. These are the common ones.

{% tabs %}
{% tab title="Unity" %}
- **An ordinary script changes a shared field** (PCS0506): make the change in a `[Command]`, or make the field `[Local]`.
- **An ordinary script calls a `[Simulate]`, `[On<T>]` or `[View]` method** (PCS0507): call a `[Command]` instead.
- **Simulated code reads `isOwner`** (PCS0587): it has a different answer on each machine. Compare `owner` with a player there. You can read `isOwner` in a `[View]`, an `[On<T>, Local]` handler or ordinary C#.
- **A constructor** (PCS0503): set starting values on the fields, or in `[On<Events.EarlySpawned>]`.
- **A generic class** (PCS0500): write a class for each type, and put what they share in a [base class](../inheritance.md).
- **Two script classes in one file** (PCS0526): Unity saves one script class per file. Move each to its own file, named after it.
- **A mark on one of Unity's own methods** (PCS0584): the error gives you the name to write, and your IDE can fix it for you:

```csharp
// Error: write [Simulate] void OnTick()
[Simulate] void Update() { }
// Error: write [On<Events.EarlySpawned>] void OnEarlySpawned()
[On<Events.EarlySpawned>] void Awake() { }
// Error: write [On<Events.Spawned>] void OnSpawned()
[On<Events.Spawned>] void Start() { }
```

## `Match` or `Math` is ambiguous (CS0104)

Cheetah's names can clash with .NET's in a plain script. Say which one you mean, above the class:

```csharp
using Match = PurrNet.Cheetah.Match;
using Math = System.Math;
```

The same works for `using Button = UnityEngine.UI.Button;`.
{% endtab %}
{% tab title="Godot" %}
- **Simulated code uses a field that starts with `_`** (PGD0074): that field is local. Rename it to share it.
- **A `_tick` or `_on_<signal>` function that isn't connected** (PGD0097): connect it with `Simulated.on`.
- **A helper whose name starts with `_`** (PGD0021): if it does simulation work, rename it and its calls. If it only shows something, move it to a view.
- **An untyped `Array` or `Dictionary`** (PGD0005, PGD0008): give it an element type.

## A constant array (PGD0031)

A `const` holds one value, such as a number, a `String`, a vector or a `Color`. Fill a typed field when the object spawns instead:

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

## A node field is empty in a scene you wrote by hand

An exported node needs two things in the `.tscn`: its path, and its name in the header of the node that refers to it. The spelling is the field's own:

```
[node name="Bell" type="Node3D" parent="." node_paths=PackedStringArray("tower")]
script = ExtResource("1")
tower = NodePath("../Tower")
```

Dragging the node in the Inspector writes both for you.
{% endtab %}
{% tab title="Godot C#" %}
- **Simulated code reads `IsOwner`** (PCS0587): it has a different answer on each machine. Compare `OwnerId` with a player there.
- **`[Simulate]` or `[On<T>]` on one of Godot's own methods** (PGC0001): give the method a name of its own.

## A node jumps back after you move it

A plain script that sets a simulated node's `Position` changes only what this machine shows. Send a [command](../commands.md), and change the position there.

## `RotateY()` isn't available

In a simulated method, add to the rotation instead, in radians: `Rotation += new Vector3(0f, TurnSpeed * Match.DeltaTime, 0f);`.

## GDScript reads `OwnerId` as null

Godot can't pass a `PlayerID` to GDScript. Copy its number to a local field, and read `player.get("Seat")`:

```csharp
[Local] public long Seat;

[View]
void ShowSeat() => Seat = unchecked((long)OwnerId.Id);
```

`player.get("IsOwner")` works as it is.

## A node field is empty in a scene you wrote by hand

An exported node needs two things in the `.tscn`: its path, and its name in the header of the node that refers to it. The spelling is the field's own:

```
[node name="Bell" type="Node3D" parent="." node_paths=PackedStringArray("tower")]
script = ExtResource("1")
tower = NodePath("../Tower")
```

Dragging the node in the Inspector writes both for you.
{% endtab %}
{% tab title="Three.js" %}
- **`new Enemy()`**: write `Enemy.spawn({ ... })`. See [Spawning](../spawning.md).
- **Simulated code uses the page or a sound** (PTS0003): put the line in a [View](../views.md).

## It faces or steers the wrong way

* **Forward is +Z**, up is +Y and right is +X. If your model's nose points along -Z, turn the mesh half a turn inside the model.
* **`Quat.euler(x, y, z)` takes radians.** A positive turn around Y turns forward toward +X.
* **To face a direction,** use `Quat.lookRotation(direction)`.
* **A chase camera that looks along +Z** shows +X on the left. Subtract from the Y angle to steer right.
{% endtab %}
{% tab title="Unreal" %}
- **Simulated code reads a field without `UPROPERTY`** (PUE0006): that field is local. Add `UPROPERTY` to share it.
- **`Tick`, `BeginPlay` or a local handler changes the match** (PUE0006): it wrote a shared field, moved the Actor, or called a `SIMULATE`, `ON` or `COMMAND` method. Send a [command](../commands.md) instead.
- **A local handler of `Spawned`, `EarlySpawned` or `Destroyed`**: override `BeginPlay` or `EndPlay` instead.
- **Simulated code reads `IsOwner()`**: it has a different answer on each machine. Use `SIMULATE(WithOwner)` to run a method for Actors a player owns, or compare `OwnerId` with a player.

## What simulated C++ can't do

- **`new`, `delete`, `reinterpret_cast` and `const_cast`**: put an Actor in the match with `Match::Spawn`, and take it
  out with `Destroy()`.
- **`GetWorld()` and `SpawnActor`**: spawn with `Match::Spawn<AClass>(Location)`, and read the time from
  `Match::DeltaTime()`, `Match::Time()` and `Match::Tick()`.
- **Timers** (`GetWorldTimerManager`): count ticks in a `UPROPERTY`, compare `Match::Tick()`, or wait with `co_await`
  (see [Waiting in the match's time](../waiting-and-timers.md)).
- **Unreal's own random** (`FMath::RandRange`, `FMath::FRand`): write `Match::RandRange`, `Match::FRand` and the
  others, which every machine rolls the same (see [Random numbers](../random.md)).
- **A `static`** in simulated code: make it a `UPROPERTY` of the class, or `constexpr` outside it.
- **A lambda**: make it a method.
- **`IsOwner()`** in simulated code: `SIMULATE(WithOwner)` runs a method for Actors a player owns, and `OwnerId` says
  whose it is.
{% endtab %}
{% endtabs %}

## Next

* [Simulated scripts](../simulated-scripts.md): shared and local fields.
* [What a field can hold](field-types.md): the types you can store.
